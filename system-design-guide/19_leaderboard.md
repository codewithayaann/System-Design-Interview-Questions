<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Building a Leaderboard --- Step-by-Step Deep Dive

A practical guide to a game or app leaderboard that stays fast at
millions of players, never loses points, ranks ties fairly, resets by
day and week, and survives a Redis restart.

Examples use Redis sorted sets (the same commands work on Valkey),
Node.js with node-redis v4+, and Postgres as the source of truth.

What was actually run for this guide (15 Dec 2026):

- Every Redis command on a throwaway Redis 8.4, including a 1 million
  member sorted set and a real two-worker race.
- Every SQL block on a throwaway Postgres 16 with 1 million rows.
- The Node code passed `node --check` and a stub run of the pure
  helpers. It was not run against a live Redis through node-redis.

The key principle:

> **Sort once, on write. Never sort on read.**

A page view should only read a range that is already in order. Redis
keeps a sorted set ordered on every write, so "top 10", "my rank" and
"players around me" are all O(log N) reads.

``` mermaid
flowchart LR
    G["Game server<br/>match ended"] --> DB[("Postgres<br/>wins table<br/>source of truth")]
    G --> Z["Redis sorted set<br/>lb, lb:2026-12-15"]
    U["Player opens board"] --> API["Leaderboard API"]
    API --> Z
    Z -->|"top 10, my rank,<br/>around me"| API
    DB -.->|"rebuild after<br/>restart or bug"| Z
```

The 8 steps covered here:

``` text
1. Don't sort every hit
2. Add points atomically
3. Show the top 10
4. Find my rank
5. Show who's around me
6. Break ties fairly
7. Reset by day + week
8. Keep the DB as truth
```

------------------------------------------------------------------------

# 1. Step 1 --- Don't Sort Every Hit

A leaderboard is read far more often than it is written. Every player
who opens the app reads it; only finished matches write to it. So the
cost belongs on the write, not the read.

## 1.1 The Wrong Way

``` sql
SELECT user_id, score
FROM scores
ORDER BY score DESC
LIMIT 10;   -- on every request
```

Run on Postgres 16 with 1 million rows and **no index on score**:

``` text
Parallel Seq Scan on scores (rows=333333 loops=3)
Sort Method: top-N heapsort
Execution Time: 14.6 ms
```

14.6 ms looks fine for one request. It reads all 1 million rows every
time, using 3 CPU cores. At 2,000 page views a second on match night
that is roughly 30 CPU-seconds of work every second, which is how the
database ends up at 100% CPU.

## 1.2 A Better Database Query

An index already in score order turns "top 10" into reading 10 index
entries:

``` sql
CREATE INDEX scores_score_idx ON scores (score DESC, user_id);
-- same query now:
-- Index Only Scan using scores_score_idx (rows=10)
-- Execution Time: 0.026 ms
```

So for top 10 alone, Postgres with the right index is fine. The trouble
starts with **rank** (Step 4) and **around me** (Step 5). "What is my
rank?" means counting every row above you, and a plain B-tree index
cannot do that in O(log N).

## 1.3 The Right Way: a Sorted Set

``` bash
ZADD lb 4200 user:42
ZADD lb 3900 user:7
ZADD lb 5000 user:9
ZRANGE lb 0 9 REV WITHSCORES
# user:9 5000, user:42 4200, user:7 3900
```

A Redis sorted set (ZSET) keeps members ordered by score. Inside, it is
a hash table (member to score) plus a skip list that also stores how
many elements each link skips. That count is what makes rank lookups
O(log N).

``` mermaid
flowchart TB
    subgraph ZSET["Sorted set lb"]
      H["Hash table<br/>member to score<br/>ZSCORE in O(1)"]
      S["Skip list ordered by score<br/>with span counts<br/>ZRANK, ZRANGE in O(log N)"]
    end
    W["ZINCRBY lb 50 user:42"] --> H
    W --> S
    R1["ZRANGE lb 0 9 REV"] --> S
    R2["ZREVRANK lb user:42"] --> S
```

Measured on Redis 8.4 with **1,000,000 members** (one laptop, local
socket, `redis-benchmark` with 20,000 requests each):

| Command | Throughput | p50 latency |
|---------|------------|-------------|
| `ZREVRANK big user:500000` | ~180,000/s | 0.21 ms |
| `ZRANGE big 499995 500005 REV WITHSCORES` | ~190,000/s | 0.21 ms |
| `ZINCRBY big 5 user:42` | ~185,000/s | 0.22 ms |

Memory for that set: `MEMORY USAGE` reported about **98 MB** for 1
million members with names like `user:123456`. Plan roughly 100 bytes
per member; shorter member names save memory.

Small sets (up to `zset-max-listpack-entries`, 128 by default) are
stored as a compact listpack and switch to the skip list automatically
when they grow. You never manage that yourself.

## 1.4 Options Compared

| Store | Top N | My rank | Around me | Good for |
|-------|-------|---------|-----------|----------|
| Redis / Valkey ZSET | O(log N + 10) | O(log N) | O(log N + 11) | Live boards, millions of players |
| Postgres + index on score | Fast with index | `COUNT(*)` scans everything above you | Needs rank first | Small boards, nightly results, the source of truth |
| Postgres window function `RANK()` | Computes rank for every row | Same | Same | Reports, end of season, not per request |
| Precomputed table refreshed every N minutes | Fast | Fast but stale | Fast but stale | Boards where minutes of lag are fine |

------------------------------------------------------------------------

# 2. Step 2 --- Add Points Atomically

Two matches end in the same second for the same player. Both requests
run "read the score, add 50, write it back". Both read 100. Both write
150. One win is gone.

## 2.1 The Wrong Way

``` js
const s = await r.zScore('lb', id);          // both requests read 100
await r.zAdd('lb', { score: s + 50, value: id }); // both write 150
```

``` mermaid
sequenceDiagram
    participant A as Request A
    participant R as Redis
    participant B as Request B
    A->>R: ZSCORE lb p
    R-->>A: 100
    B->>R: ZSCORE lb p
    R-->>B: 100
    A->>R: ZADD lb 150 p
    B->>R: ZADD lb 150 p
    Note over R: score is 150, should be 200
```

Measured on Redis 8.4: two workers in parallel, each doing 300
"read then write +1" loops, ended at **300 instead of 600**. Half of the
points were lost. With `ZINCRBY` the same test ended at exactly 600.

## 2.2 The Right Way: ZINCRBY

``` js
const newScore = await r.zIncrBy('lb', 50, id); // atomic, returns the new score
```

``` bash
ZINCRBY lb 50 a    # 50
ZINCRBY lb 50 a    # 100
```

Redis runs commands one at a time, so `ZINCRBY` reads and writes in one
step and nothing can run in between. It also creates the member if it
does not exist and returns the new score, so you do not need a second
call to show it.

## 2.3 Other Write Rules

Not every board adds points. Some keep a best time or a first score.

| Rule | Command | Tested behaviour (Redis 8.4) |
|------|---------|------------------------------|
| Add points | `ZINCRBY lb 50 user` | Returns the new total |
| Keep the best score | `ZADD lb GT 120 user` | 100 then GT 80 stayed 100; GT 120 became 120 |
| Keep the lowest time | `ZADD lb LT 52.3 user` | Same idea for "fastest lap" boards |
| First score only | `ZADD lb NX 10 user` | NX 10 then NX 99 stayed 10 |
| Know if it changed | `ZADD lb GT CH 120 user` | Without `CH`, ZADD returns only how many members were **added**, so an update returns 0 |

Edge cases:

- `GT` and `LT` still **add** a new member. `ZADD best GT 5 b` on a
  missing `b` returned 1 and stored 5.
- Scores are doubles. `ZINCRBY f 0.1 x` then `0.2` gave
  `0.30000000000000004`. Use whole numbers (points, milliseconds) and
  never fractions of points.
- `ZINCRBY` on a key that holds a string fails with `WRONGTYPE`. Keep a
  clear key naming scheme (`lb:*` is always a sorted set).

## 2.4 Retries Without Double Points

`ZINCRBY` is atomic but not idempotent. If the game server times out and
retries, the player gets 100 instead of 50. Fix that at the source of
truth with an event id (Step 8): insert the win with a unique
`event_id`, and only call `ZINCRBY` if the insert actually inserted a
row.

------------------------------------------------------------------------

# 3. Step 3 --- Show the Top 10

## 3.1 The Wrong Way

``` js
const ids = await r.zRange('lb', 0, 9, { REV: true });
for (const id of ids) {
  await r.zScore('lb', id); // one network round trip per player
}
```

That is 11 round trips per page view. At 0.5 ms each inside a data
centre it is 5.5 ms of pure waiting, and much worse across regions.

## 3.2 The Right Way: One Range Read

``` bash
ZRANGE lb 0 9 REV WITHSCORES
```

``` js
const rows = await r.zRangeWithScores('lb', 0, 9, { REV: true });
// [{ value: 'user:9', score: 5000 }, ...] highest first
```

`ZRANGE ... REV` replaced `ZREVRANGE` in Redis 6.2. The old command
still works but is marked deprecated.

Then fetch display names in **one** call, not ten. Either keep a hash
per user and pipeline the reads, or keep one hash of names:

``` js
const ids = rows.map((x) => x.value);
const names = await r.hmGet('user:names', ids); // one round trip
```

## 3.3 Cache the Top 10 Briefly

On match night, thousands of people ask for the exact same top 10 every
second. A 1-second cache in the API (or a CDN with `max-age=1`) turns
thousands of Redis reads into one per second per server, and nobody
notices a 1-second delay on a global board.

Do **not** cache "my rank" or "around me" the same way; they are
different for every player.

``` mermaid
flowchart LR
    P["10,000 players<br/>open the board"] --> API["API server"]
    API --> C{"Top 10 cached<br/>under 1 s ago?"}
    C -->|"yes"| P2["Return cached rows"]
    C -->|"no"| Z["ZRANGE lb 0 9<br/>REV WITHSCORES"]
    Z --> N["HMGET user:names"]
    N --> SAVE["Cache for 1 s"] --> P2
```

## 3.4 Keep Only the Top N (Optional)

If a board only ever shows the top 1,000 (an arcade high-score table),
trim after each write so the set does not grow forever:

``` bash
ZREMRANGEBYRANK lb 0 -1001   # removes everything below the top 1000
```

Tested with a 3-member set and `ZREMRANGEBYRANK w 0 -3`: the lowest
member was removed and the top 2 stayed. Do not trim a board where
every player needs their own rank.

------------------------------------------------------------------------

# 4. Step 4 --- Find My Rank

## 4.1 The Wrong Way

``` sql
SELECT COUNT(*) + 1 FROM scores WHERE score > $1;
```

Run on Postgres 16, 1 million rows, **with** the score index, for a
player in the middle (score 500,000): the planner chose a parallel
sequential scan, read about 500,000 rows and took 15 ms. It gets slower
the lower you are and the more players you have, and it runs on every
profile view.

## 4.2 The Right Way: ZREVRANK

``` js
const r0 = await r.zRevRank('lb', id);
const rank = r0 === null ? null : r0 + 1; // ZREVRANK is 0-based
```

Tested on Redis 8.4:

| Call | Result |
|------|--------|
| `ZREVRANK lb user:9` for the top player | `0` |
| `ZREVRANK lb user:x` for a missing member | `nil` (null in JS) |
| `ZREVRANK lb a WITHSCORE` (Redis 7.2+) | `0` and `100`: rank and score in one call |

Three bugs this prevents:

1. **"You are #0"**: someone forgot the + 1.
2. **"You are #1" for a new player**: `null + 1` is `1` in JavaScript.
   Check for `null` first and show "Not ranked yet".
3. **Wrong direction**: `ZRANK` counts from the lowest score. For
   "highest score wins" boards you want `ZREVRANK`. For "fastest time
   wins" boards (lower is better) you want `ZRANK`.

## 4.3 Percentiles Instead of Huge Numbers

"You are #48,213" means little. "Top 5%" means more. Both are cheap:

``` js
const [r0, total] = await Promise.all([r.zRevRank('lb', id), r.zCard('lb')]);
const topPercent = r0 === null ? null : Math.ceil(((r0 + 1) / total) * 100);
```

To count players above a score without knowing a member, use `ZCOUNT`:
`ZCOUNT lb (80 +inf` counts scores strictly greater than 80 (the `(`
means "exclusive").

------------------------------------------------------------------------

# 5. Step 5 --- Show Who's Around Me

Most players never see the top 10. A player at rank 48,000 who only
sees the top 10 has nobody they can realistically beat. Showing the 5
players above and below gives them a rival.

## 5.1 The Wrong Way

``` bash
ZRANGE lb 0 9 REV WITHSCORES
# rank 48,000 never sees themselves
```

## 5.2 The Right Way: a Window Around My Rank

``` js
const me = await r.zRevRank('lb', id);
if (me === null) return [];                 // not ranked yet
const from = Math.max(0, me - 5);           // clamp at the top
const rows = await r.zRangeWithScores('lb', from, me + 5, { REV: true });
```

``` mermaid
flowchart TB
    A["ZREVRANK lb me<br/>returns 47999 (0-based)"] --> B["from = max(0, 47999 - 5)<br/>to = 47999 + 5"]
    B --> C["ZRANGE lb 47994 48004<br/>REV WITHSCORES"]
    C --> D["11 rows<br/>5 above, me, 5 below"]
    D --> E["Highlight my row<br/>show points to pass the next player"]
```

## 5.3 Edge Cases (all tested on Redis 8.4)

| Case | What happens | Handle it |
|------|--------------|-----------|
| I am rank 2 (0-based 1) | `from` clamps to 0; window returns 7 rows | Fine; optionally show more below |
| I am last | `me + 5` is past the end; Redis just returns fewer rows (6) | Fine, no error |
| Negative start without clamping | `ZRANGE` reads a negative index as "from the end". Tested: `ZRANGE s -2 1 REV` on a 4-member set returned nothing | Always clamp with `Math.max(0, ...)` |
| Not ranked | `ZREVRANK` returns null | Return an empty list and a "play a match to get ranked" message |
| Score changes between the two calls | The window may be off by one or two places | Acceptable for display; use a Lua script if it must be exact |

## 5.4 Friends Board

Keep each player's friends in a set and intersect it with the board.
`WEIGHTS 1 0` keeps the board's score and ignores the set's (sets count
as score 1 in sorted set operations):

``` bash
SADD friends:42 a c
ZINTER 2 lb friends:42 WEIGHTS 1 0 WITHSCORES      # Redis 6.2+, no temp key
ZINTERSTORE fr:42 2 lb friends:42 WEIGHTS 1 0      # older Redis, then EXPIRE fr:42 60
```

Tested: with `a` at 70, `b` at 30, `c` at 5 and friends `{a, c}`, the
result was `a 70, c 5`.

The cost grows with the size of the smaller input (the friends set), so it is great
for a few hundred friends and wrong for "everyone in my country" (use a
separate board key per country instead).

------------------------------------------------------------------------

# 6. Step 6 --- Break Ties Fairly

## 6.1 The Wrong Way

``` bash
ZADD lb 900 user:aman 900 user:zara 900 user:bob
ZRANGE lb 0 -1 REV
# zara, bob, aman
```

When scores are equal, Redis orders members by their name, byte by byte.
With `REV` that order is reversed too. Tested on Redis 8.4: ascending
order was `aman, bob, zara`; `REV` gave `zara, bob, aman`. So with
`REV`, the name furthest down the alphabet wins the tie, whoever got there
first.

## 6.2 The Right Way: Pack the Time Into the Score

Make the score itself carry the tie-break. Points go in the high part,
"how early" goes in the low part:

``` js
const M = 1e10; // bigger than any unix time in seconds (until year 2286)
const pack = (pts, nowSec) => pts * M + (M - nowSec); // earlier = bigger
const unpackPoints = (s) => Math.floor(s / M);
const unpackTime = (s) => M - (s % M);
```

Tested on Redis 8.4: aman reached 900 five minutes before zara. With
packed scores, `ZRANGE ... REV` returned **aman first**, and decoding
gave back 900 points and the exact unix time.

``` mermaid
flowchart LR
    P["points = 900"] --> X["900 x 10^10"]
    T["reached at 1765700000"] --> Y["10^10 - 1765700000<br/>earlier time = bigger number"]
    X --> S["score = 9008234300000"]
    Y --> S
    S --> D1["floor(score / 10^10)<br/>= 900 points"]
    S --> D2["10^10 - (score mod 10^10)<br/>= 1765700000"]
```

## 6.3 The Precision Limit

Redis scores are 64-bit doubles. Integers are exact only up to 2^53
(9,007,199,254,740,992). Tested: `ZADD p 9007199254740993 x` came back
as `9007199254740992`, one off.

With `M = 1e10`, the largest safe points value is
`floor((2^53 - 1e10) / 1e10) = 900,718`. If your game can go above
that:

| Option | Max points | Tie precision |
|--------|------------|---------------|
| `M = 1e10`, time in seconds | 900,718 | 1 second |
| `M = 1e9`, seconds since your launch date (fits 31 years) | 9,007,190 | 1 second |
| `M = 1e6`, minutes since launch (fits 1.9 years) | 9,007,199,253 | 1 minute |
| Separate tie-break key, compare in the app | Unlimited | Any |

## 6.4 Adding Points to a Packed Score

`ZINCRBY lb 50 user` on a packed score adds 50 to the **time** part and
breaks everything. You have to decode, add, re-pack with the new time,
and write, all atomically. That is exactly what a Lua script is for:
Redis runs the whole script with nothing else in between.

``` lua
-- KEYS[1] board, ARGV[1] member, ARGV[2] points to add, ARGV[3] now (unix seconds)
local M = 10000000000
local old = tonumber(redis.call('ZSCORE', KEYS[1], ARGV[1]) or '0')
local pts = math.floor(old / M) + tonumber(ARGV[2])
local score = pts * M + (M - tonumber(ARGV[3]))
redis.call('ZADD', KEYS[1], score, ARGV[1])
return pts
```

Tested with `redis-cli --eval`: aman +900 then zara +900 put aman first;
zara +10 then moved zara ahead with 910 points. Two workers each running
the script 200 times in parallel ended at exactly **400 points**, so no
lost updates.

Note the time stored is "when they reached the current score", which is
the usual rule: whoever reached a score first ranks higher.

## 6.5 Other Tie-Break Rules

| Rule | Low part of the score |
|------|-----------------------|
| Earliest to reach the score | `M - unixSeconds` |
| Fewest attempts | `M - attempts` |
| Shortest time taken | `M - durationMs` (pick M bigger than max duration) |
| Show ties as equal ("joint 3rd") | Do not pack; compute shared rank in the app with `ZCOUNT lb (score +inf` + 1 |

For reports in Postgres, the window functions give the same choices.
Tested on Postgres 16 with aman and zara on 900 and bob on 800:

``` sql
SELECT name, score,
       RANK()       OVER w AS rank,         -- aman 1, zara 1, bob 3
       DENSE_RANK() OVER w AS dense,        -- aman 1, zara 1, bob 2
       ROW_NUMBER() OVER (ORDER BY score DESC, reached_at) AS row_by_time -- aman 1, zara 2, bob 3
FROM t
WINDOW w AS (ORDER BY score DESC);
```

------------------------------------------------------------------------

# 7. Step 7 --- Reset by Day + Week

## 7.1 The Wrong Way

``` js
cron('0 0 * * 1', () => r.del('lb:weekly'));
// winners gone, no history
```

Problems:

- The winners are deleted before anyone pays the prize or checks for
  cheating.
- Writes that land just before and after midnight race the delete.
- If the cron job fails, the "weekly" board quietly becomes a two-week
  board.

## 7.2 The Right Way: One Key per Period

``` js
const day = (d = new Date()) => d.toISOString().slice(0, 10); // UTC date
const k = `lb:${day()}`;
await r.zIncrBy(k, 50, id);
await r.expire(k, 60 * 60 * 24 * 35); // keep 35 days, then Redis deletes it
```

Nothing is ever reset. Tomorrow, writes simply go to a new key. Old keys
stay readable for prizes and support tickets, then expire.

The week is the union of its 7 day keys:

``` bash
ZUNIONSTORE lb:week:2026-W51 7 lb:2026-12-14 lb:2026-12-15 lb:2026-12-16 lb:2026-12-17 lb:2026-12-18 lb:2026-12-19 lb:2026-12-20
```

Tested on Redis 8.4 with two day keys (a: 50 and 70, b: 10 and 30,
c: 5 only on day 2):

| Aggregate | Result |
|-----------|--------|
| `SUM` (default) | a 120, b 40, c 5 |
| `MAX` | a 70, b 30, c 5 (best single day) |
| Union that includes a missing key | Works; the missing key counts as empty |

``` mermaid
flowchart LR
    W["Win at 11:00 IST<br/>15 Dec"] --> D["ZINCRBY lb:2026-12-15"]
    W --> A["ZINCRBY lb:all"]
    D --> E["EXPIRE 35 days"]
    D1["lb:2026-12-14"] --> U["ZUNIONSTORE<br/>lb:week:2026-W51"]
    D --> U
    D7["... lb:2026-12-20"] --> U
    U --> C["Cache 60 s<br/>or rebuild every minute"]
```

## 7.3 Edge Cases

| Case | Fix |
|------|-----|
| **Time zone.** `toISOString()` is UTC, so an India board "resets" at 05:30 IST | Compute the day in the board's time zone, e.g. `new Intl.DateTimeFormat('en-CA', { timeZone: 'Asia/Kolkata' }).format(d)` gives `2026-12-15` |
| **Which week?** ISO weeks start Monday, US weeks Sunday | Pick one rule, write it in the code, show the end time in the UI |
| **Union cost.** `ZUNIONSTORE` is O(N) + O(M log M) on the total members | Do not run it on every page view for big boards; rebuild `lb:week` every minute, or also `ZINCRBY` a week key on each win |
| **Writing to week and day keys** | Use `MULTI` or a pipeline so both increments are sent together |
| **Cluster mode.** Multi-key commands need all keys in one hash slot | Use hash tags: `lb:{game1}:2026-12-15` so all keys of one game share a slot |
| **Season end** | Freeze the final board: `ZRANGESTORE lb:season:12:final lb 0 999 REV` copies the top 1000 into a new key, then store winners in Postgres |

------------------------------------------------------------------------

# 8. Step 8 --- Keep the DB as Truth

Redis is an index for fast reads. If it is the only place the scores
live, one restart without persistence, one bad deploy, or one wrong
`FLUSHALL` loses the season.

## 8.1 The Wrong Way

``` js
await r.zIncrBy('lb', 50, id);
// restart = season gone, no audit trail
```

## 8.2 The Right Way: Event Log First, Then Redis

``` sql
CREATE TABLE wins (
  event_id uuid PRIMARY KEY,           -- from the game server, same on retry
  user_id  bigint NOT NULL,
  pts      int NOT NULL CHECK (pts > 0),
  won_at   timestamptz NOT NULL DEFAULT now()
);

INSERT INTO wins (event_id, user_id, pts)
VALUES ($1, $2, $3)
ON CONFLICT (event_id) DO NOTHING
RETURNING 1;    -- no row returned means it was a retry
```

Tested on Postgres 16: inserting the same `event_id` twice stored one
row, and a retry inside a `WITH ... RETURNING` reported `0` rows
inserted. Only call `ZINCRBY` when a row came back. That makes retries
safe (Step 2.4).

``` mermaid
sequenceDiagram
    participant G as Game server
    participant API as Score API
    participant P as Postgres
    participant R as Redis
    G->>API: match won, event_id, +50
    API->>P: INSERT ... ON CONFLICT DO NOTHING RETURNING 1
    alt new event
        P-->>API: 1 row
        API->>R: ZINCRBY lb 50 user, ZINCRBY lb:2026-12-15 50 user
    else retry
        P-->>API: 0 rows
        Note over API: skip Redis, points already counted
    end
    API-->>G: 200 OK
```

What if Postgres commits and the Redis call fails? Then Redis is behind
by one win. Pick one:

- Retry the Redis call a few times, then log it for the rebuild job.
- Or let a worker read new rows from `wins` (an outbox, or a
  `won_at > last_seen` poll) and apply them to Redis. Slightly more lag,
  no gaps.
- Either way, a nightly rebuild (below) fixes any drift.

## 8.3 Rebuild From the Database

``` sql
SELECT user_id, SUM(pts) AS total FROM wins GROUP BY user_id;
-- tested: user 42 -> 120 (50 + 70), user 7 -> 30

SELECT (won_at AT TIME ZONE 'Asia/Kolkata')::date AS day, user_id, SUM(pts)
FROM wins GROUP BY 1, 2;
-- tested: 2026-12-14 / 42 / 50, 2026-12-15 / 7 / 30, 2026-12-15 / 42 / 70
```

Load the totals into a **new** key, then swap it in:

``` bash
ZADD lb:new 120 a 30 b      # pipelined in batches of ~1000 members
RENAME lb:new lb            # atomic: readers see old board, then new board
```

`RENAME` replaces `lb` in one step, so readers never see an empty or
half-loaded board. Tested: after the swap `lb` held exactly the rebuilt
scores. Two gotchas, both tested:

- `RENAME` on a key that does not exist fails with `ERR no such key`.
  If the rebuild found zero rows, skip the rename.
- Wins that arrive **during** the rebuild go to `lb`, not `lb:new`, and
  are lost at the swap. Either pause writes for the swap, or after the
  swap replay wins with `won_at` later than the moment the rebuild query
  started.

On a very large old key, use `UNLINK` instead of `DEL` for clean-up so
the memory is freed in the background.

## 8.4 Redis Persistence

The DB is the truth, but you still do not want a full rebuild after
every restart.

| Setting | What you lose on a crash | Notes |
|---------|-------------------------|-------|
| No persistence | Everything | Only if a fast rebuild is fine |
| RDB snapshots (`save 300 10`) | Up to the last snapshot | Small files, fast restart |
| AOF `appendfsync everysec` | About 1 second | The usual choice for leaderboards |
| AOF `always` | Almost nothing | Much slower writes |

Plus a replica for failover. Persistence settings were not tested for
this guide; the test Redis ran with persistence off.

------------------------------------------------------------------------

# 9. Common Leaderboard Bugs and Their Fix

| Bug | Symptom | Fix |
|-----|---------|-----|
| Read, add, write back | Points vanish under load (300 of 600 lost in our test) | `ZINCRBY`, or a Lua script for packed scores |
| `ZINCRBY` on a packed score | Points added to the time part | Lua decode, add, re-pack |
| Forgot rank is 0-based | "You are #0" | `rank + 1` |
| `null + 1` for an unranked player | New player shown as #1 | Check for null first |
| Negative window start | Shows players from the bottom of the board | `Math.max(0, me - 5)` |
| Ties by member name | Prize goes to the wrong player | Pack time into the score |
| Scores above 2^53 | Off-by-one scores | Smaller M or a separate tie-break |
| Fractional points | `0.30000000000000004` | Integers only |
| `DEL` at midnight | Winners lost, writes race the delete | One key per period + `EXPIRE` |
| UTC day keys | Board resets at 05:30 IST | Day key in the board's time zone |
| Retried score event | Double points | `event_id` + `ON CONFLICT DO NOTHING` |
| Redis only | Season lost on restart | Postgres event log + rebuild + `RENAME` |

------------------------------------------------------------------------

# 10. The Full Leaderboard Code

Node.js with node-redis v4+ and `pg`. This file passed `node --check`
and a stub run of the pure helpers (`pack`, `unpackPoints`,
`unpackTime`, `dayKey`, `windowRange`) on Node 24. The Redis commands
inside were each run on Redis 8.4 with `redis-cli`; the module itself
was not run against a live Redis.

``` js
// leaderboard.js
const M = 1e10; // > unix seconds; keeps points exact up to 900,718
const TTL_DAY_KEYS = 60 * 60 * 24 * 35;
const TZ = 'Asia/Kolkata';

const pack = (pts, nowSec) => pts * M + (M - nowSec);
const unpackPoints = (s) => Math.floor(s / M);
const unpackTime = (s) => M - (s % M);

// '2026-12-15' in the board's own time zone, not UTC
const dayKey = (d = new Date()) =>
  `lb:${new Intl.DateTimeFormat('en-CA', { timeZone: TZ }).format(d)}`;

const windowRange = (me, size = 5) => [Math.max(0, me - size), me + size];

// Lua: decode, add, re-pack, write. Runs atomically inside Redis.
const ADD_PACKED = `
local M = 10000000000
local old = tonumber(redis.call('ZSCORE', KEYS[1], ARGV[1]) or '0')
local pts = math.floor(old / M) + tonumber(ARGV[2])
redis.call('ZADD', KEYS[1], pts * M + (M - tonumber(ARGV[3])), ARGV[1])
return pts`;

// 1 + 2 + 8: event log first, then Redis, retries are safe
async function addWin(r, db, { eventId, userId, pts }) {
  const { rowCount } = await db.query(
    `INSERT INTO wins (event_id, user_id, pts) VALUES ($1, $2, $3)
     ON CONFLICT (event_id) DO NOTHING`,
    [eventId, userId, pts]
  );
  if (rowCount === 0) return null; // retry: already counted

  const id = String(userId);
  const now = Math.floor(Date.now() / 1000);
  const day = dayKey();
  const [total] = await r
    .multi()
    .eval(ADD_PACKED, { keys: ['lb'], arguments: [id, String(pts), String(now)] })
    .zIncrBy(day, pts, id)
    .expire(day, TTL_DAY_KEYS)
    .exec();
  return total;
}

// 3: top 10 with names in two round trips
async function top10(r) {
  const rows = await r.zRangeWithScores('lb', 0, 9, { REV: true });
  if (rows.length === 0) return [];
  const names = await r.hmGet('user:names', rows.map((x) => x.value));
  return rows.map((x, i) => ({
    rank: i + 1,
    id: x.value,
    name: names[i] ?? 'Player',
    points: unpackPoints(x.score),
  }));
}

// 4: 1-based rank or null
async function myRank(r, id) {
  const r0 = await r.zRevRank('lb', String(id));
  return r0 === null ? null : r0 + 1;
}

// 5: me plus 5 above and 5 below
async function aroundMe(r, id) {
  const me = await r.zRevRank('lb', String(id));
  if (me === null) return [];
  const [from, to] = windowRange(me);
  const rows = await r.zRangeWithScores('lb', from, to, { REV: true });
  return rows.map((x, i) => ({
    rank: from + i + 1,
    id: x.value,
    points: unpackPoints(x.score),
    isMe: x.value === String(id),
  }));
}

// 7: weekly board from 7 day keys (days = array of Date)
async function weekly(r, days, weekKey) {
  await r.zUnionStore(weekKey, days.map((d) => dayKey(d)));
  await r.expire(weekKey, 60);
  return r.zRangeWithScores(weekKey, 0, 9, { REV: true });
}

// 8: rebuild from Postgres and swap in atomically
async function rebuild(r, db) {
  const { rows } = await db.query(
    `SELECT user_id, SUM(pts)::bigint AS pts, EXTRACT(EPOCH FROM MAX(won_at))::bigint AS t
     FROM wins GROUP BY user_id`
  );
  await r.del('lb:new');
  for (let i = 0; i < rows.length; i += 1000) {
    const batch = rows.slice(i, i + 1000).map((x) => ({
      score: pack(Number(x.pts), Number(x.t)),
      value: String(x.user_id),
    }));
    await r.zAdd('lb:new', batch);
  }
  if (rows.length > 0) await r.rename('lb:new', 'lb');
}

module.exports = {
  pack, unpackPoints, unpackTime, dayKey, windowRange,
  addWin, top10, myRank, aroundMe, weekly, rebuild,
};
```

Notes on the code:

- In the rebuild, the tie-break time is the time of the player's
  **latest** win, which matches the Lua script ("when they reached the
  current score").
- `SUM(pts)::bigint` is cast because `pg` returns `numeric` and
  `bigint` columns as strings; `Number()` is safe here because totals
  stay far below 2^53.
- `MULTI` in node-redis sends the commands together and Redis runs them
  as one block.

------------------------------------------------------------------------

# 11. Leaderboard Checklist

- [ ] Page views never run `ORDER BY` or `COUNT(*)` over all players
- [ ] Scores live in a sorted set; Postgres holds every score event
- [ ] Points are added with `ZINCRBY` or a Lua script, never read-then-write
- [ ] Every score event has an `event_id`; retries do not double points
- [ ] Top 10 is one `ZRANGE ... REV WITHSCORES` plus one name lookup
- [ ] Top 10 is cached for about 1 second under heavy load
- [ ] Rank is `ZREVRANK + 1`, with null shown as "Not ranked yet"
- [ ] "Around me" window clamps its start at 0
- [ ] Ties are broken by an explicit rule, not by member name
- [ ] Packed scores stay under 2^53 for the highest possible points
- [ ] Only whole-number scores
- [ ] Day keys use the board's time zone and have an `EXPIRE`
- [ ] Weekly board is a union of day keys, rebuilt on a schedule
- [ ] No `DEL` cron jobs on live boards
- [ ] Rebuild loads `lb:new` then `RENAME`s it in; skips rename on zero rows
- [ ] Redis has AOF (`everysec`) and a replica
- [ ] Final season results are copied to Postgres before keys expire

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. Design a real-time leaderboard for 10 million players.** Keep an
event log of every score in a durable database (Postgres, or Kafka plus
a database). Update a Redis sorted set on each event with `ZINCRBY`.
Read top N with `ZRANGE ... REV WITHSCORES`, rank with `ZREVRANK`, and
"around me" with a range around that rank, all O(log N). Cache the top N
for a second. Budget roughly 100 bytes per member (about 1 GB for 10
million), keep a replica, and rebuild from the database if Redis is
lost.

**Q2. Why not just use `ORDER BY` with an index?** An index makes top N
fast, but "what is my rank" needs a count of everyone above you, which a
B-tree cannot do in O(log N). In our test on 1 million rows that count
read about half the table (15 ms) for a mid-ranked player, on every
profile view. A sorted set's skip list stores span counts, so rank is
O(log N).

**Q3. Two players have the same score. Who ranks higher?** By default
Redis orders equal scores by member name, which is arbitrary. Decide the
rule (first to reach it, fewest attempts) and encode it in the score:
`points * M + (M - time)`. Mention the 2^53 limit on doubles, and that
adding points then needs a Lua script so the decode, add and re-pack are
atomic.

**Q4. How do you do daily and weekly leaderboards?** One key per day
(`lb:2026-12-15`) with an `EXPIRE`, written alongside the all-time key.
The week is `ZUNIONSTORE` of its 7 day keys, rebuilt every minute or
maintained with its own `ZINCRBY`. Nothing is deleted at midnight, so
past winners stay available. Use the board's time zone for the day key
and hash tags in Redis Cluster.

**Q5. How do you scale past one Redis node?** First, a single node
handles a lot (we measured about 180,000 rank lookups a second on a
laptop) and replicas can serve reads. Past that, split by natural keys:
per game, per region, per season. A single global board sharded by user
needs scatter-gather: each shard returns its own top N and you merge
them; global rank becomes the sum of "count above my score" across
shards using `ZCOUNT`. Many products show exact rank for the top
players and a percentile or approximate rank for everyone else.

**Q6. Redis lost its data. What happens?** Nothing is lost because the
database holds every score event. Rebuild by summing points per user,
load into a new key in batches, and `RENAME` it over the live key so
readers never see a half-built board. Replay events that arrived during
the rebuild. Turn on AOF so this is rare.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Store        ZSET per board: lb, lb:2026-12-15, lb:week:2026-W51
Add points   ZINCRBY lb 50 user            (atomic, returns new score)
Best score   ZADD lb GT CH 120 user        (LT for fastest time, NX first only)
Top 10       ZRANGE lb 0 9 REV WITHSCORES  + HMGET user:names ...
My rank      ZREVRANK lb user  -> +1, null = not ranked   (WITHSCORE on 7.2+)
Around me    from = max(0, rank-5); ZRANGE lb from rank+5 REV WITHSCORES
Count above  ZCOUNT lb (score +inf
Friends      ZINTER 2 lb friends:42 WEIGHTS 1 0 WITHSCORES
Ties         score = pts*1e10 + (1e10 - unixSec); max 900,718 pts
Packed add   Lua: decode, add, re-pack, ZADD
Periods      key per day + EXPIRE 35d; week = ZUNIONSTORE of 7 days
Trim         ZREMRANGEBYRANK lb 0 -1001   (keep top 1000)
Freeze       ZRANGESTORE lb:final lb 0 999 REV
Truth        wins(event_id PK) ON CONFLICT DO NOTHING, then Redis
Rebuild      SUM per user -> ZADD lb:new -> RENAME lb:new lb
Persistence  AOF everysec + replica
```

> **Sort on write, read a range, and keep the real scores in the
> database.**
