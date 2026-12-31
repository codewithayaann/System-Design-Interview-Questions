<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Handling a Production Outage --- Step-by-Step Deep Dive

A practical guide to the first hour of an outage and the two days after it:
what to say, what to check, what to type, and how to stop the same outage
from coming back.

The git, jq, Node and Postgres 16 commands here were run on test data. The
`kubectl` commands were not run for this guide, so try them on your own
staging cluster before you need them.

The key principle:

> **Stop the damage first, find the cause second. Save the evidence in
> between, so you can still do the second part.**

``` mermaid
flowchart LR
    A["Errors start"] --> B["Tell the team"]
    B --> C["Check what changed"]
    C --> D["Save the evidence"]
    D --> E["Roll back or<br/>turn it off"]
    E --> F{"Errors stopped?"}
    F -->|Yes| G["Prove it with<br/>a real payment"]
    F -->|No| H["Find the route<br/>and the stuck query"]
    H --> G
    G --> I["Write what happened"]
```

The 8 steps covered here:

``` text
1. Tell the team early
2. Check what changed
3. Save the evidence
4. Roll back first
5. Find the failing route
6. Free the stuck query
7. Prove it is fixed
8. Write what happened
```

In a hurry? The one-page checklist is in section 10.

------------------------------------------------------------------------

# 1. The Example Outage

One story runs through the whole guide.

| Time | What happened |
|---|---|
| 13:55 | Version `v42` goes out. A config line changes a timeout from 5000 to 500 |
| 13:58 | Payments start failing, about 1 in 3 |
| 14:05 | First message in the team channel |
| 14:12 | Back on `v41`, errors stop |

The payment provider often needs more than half a second. With a 500 ms
limit, our side gives up on payments that would have worked.

The steps are in a sensible order, but they are not a strict queue. If you
already know that the last deploy broke it, save the logs and roll back in
the first five minutes.

------------------------------------------------------------------------

# 2. Step 1 --- Tell the Team Early

## 2.1 The Wrong Way

``` text
14:05 anyone else seeing errors?
14:20 looking
14:40 is it fixed?
```

Three developers debug the same thing alone, and support hears about it
from angry customers.

## 2.2 The Right Way

``` text
14:05 Checkout failing since 13:58
Impact: 1 in 3 payments fail
Lead: Riya. Fixing: Aman
Next update: 14:20
```

You do not need the cause to post this. You need what users can't do,
since when, and who is on it.

## 2.3 Who Does What

| Role | Does | Does not |
|---|---|---|
| Lead | Decides, keeps the timeline | Write code |
| Fixer | Hands on the system | Answer everyone's questions |
| Updates | Talks to support and customers | Guess the cause in public |

In a small team one person may be both lead and updates. Try to keep the
fixer separate, because typing commands on production while answering
messages is how the second outage starts.

If you are alone, post the message anyway. It gives you a timeline later.

``` mermaid
sequenceDiagram
    participant F as Fixer
    participant L as Lead
    participant S as Support
    L->>S: Checkout failing since 13:58, next update 14:20
    F->>L: v42 changed the payment timeout
    L->>F: Save the logs, then roll back
    F->>L: v41 is live
    L->>F: Make one real payment
    F->>L: Payment works, errors at zero
    L->>S: Fixed at 14:12, failed orders are being repaired
```

## 2.4 Keep the Promise About the Next Update

If you said 14:20, post at 14:20, even if it is "no news, still rolling
back, next update 14:35". Silence makes ten people ask.

------------------------------------------------------------------------

# 3. Step 2 --- Check What Changed

## 3.1 The Wrong Way

``` bash
grep -r 'payment' src/
# 900 results, no idea where to start
```

You read the payment code for an hour and it is fine, because the change
was in a config file.

## 3.2 The Right Way

First find when the errors began. Then list what went out just before.

``` bash
git log v41..v42 --oneline
#   9c1e2f0 Lower payment timeout

git diff v41 v42 config/
#   -  timeout: 5000
#   +  timeout: 500
```

`v41..v42` means "commits that are in v42 but not in v41". This only works
if you tag releases, or know which commit is running. If you don't, have
your app return its commit hash from an endpoint such as `/version`.

## 3.3 What Git Does Not Show

| Change | Where to look |
|---|---|
| Environment variable or secret | Your hosting dashboard, the deploy history |
| Feature flag | The flag tool's history |
| Migration | The migrations table in the database |
| A query someone ran by hand | Ask in the channel |
| More traffic | A sale, a bot, a cron job at that minute |
| Payment provider or cloud | Their status page |
| Expired certificate | See the command below |

``` bash
# not run for this guide
echo | openssl s_client -connect api.example.com:443 2>/dev/null \
  | openssl x509 -noout -enddate
```

## 3.4 Same Time Is a Clue, Not Proof

A deploy at 13:55 and errors at 13:58 is a strong hint. A deploy at 10:00
and errors at 13:58 is a weaker one, but do not drop it. A slow memory
leak, or a cache that expires after four hours, can show up long after the
deploy.

------------------------------------------------------------------------

# 4. Step 3 --- Save the Evidence

## 4.1 The Wrong Way

``` bash
kubectl delete pod api-7f9
# a new pod starts, and the old pod's logs are gone
```

It works again. The next night it goes down at the same time, and you have
nothing to look at.

## 4.2 The Right Way

``` bash
kubectl logs api-7f9 > api.log
kubectl logs api-7f9 --previous > old.log
psql -c "TABLE pg_stat_activity" > db.txt
```

`--previous` shows the run **before** the last container restart in the
same pod. If the pod crashed and came back, the crash is in that log. It
does not help after the pod itself is deleted.

If your logs already go to a log service, the app logs are safe. The
database state is not. `pg_stat_activity` only shows this moment, so save
it before you kill anything.

## 4.3 What to Save

| From | Save | Lost when |
|---|---|---|
| App | Logs of the bad minutes | The pod or container is deleted |
| Database | Running queries and locks | The queries end |
| Server | Memory, CPU, disk graphs | The graph tool drops old data |

Give this about two minutes. If every minute loses payments, save what you
can in one command and move on.

These files can hold phone numbers, emails and tokens. Do not paste them
in a public channel, and delete your copy after the write-up.

------------------------------------------------------------------------

# 5. Step 4 --- Roll Back First

## 5.1 The Wrong Way

``` bash
git commit -m 'fix timeout'
git commit -m 'fix timeout again'
git commit -m 'please work'
```

Review, tests and build take 35 minutes each time, and checkout is down
for all of it.

## 5.2 The Right Way

``` bash
kubectl rollout undo deploy/api
kubectl rollout status deploy/api   # waits until the pods are ready
```

`rollout undo` brings back the previous pod template: the image and the
settings written in the Deployment. If the bad value sits in a ConfigMap
or Secret that was edited in place, the undo does **not** bring the old
value back. You must restore it yourself and restart the pods.

If a tool such as Argo CD deploys from git, revert the commit in git.
Otherwise the tool may put the bad version back.

``` mermaid
flowchart TD
    A["Outage"] --> B{"Did something<br/>go out just before?"}
    B -->|No| C{"Is it only<br/>more traffic?"}
    C -->|Yes| D["Add servers, or<br/>limit the traffic"]
    C -->|No| E["Go to steps 5 and 6"]
    B -->|Yes| F{"Does the old code fit<br/>the current database?"}
    F -->|Yes| G["Roll back"]
    F -->|No| H{"Is there a<br/>feature flag?"}
    H -->|Yes| I["Turn the feature off"]
    H -->|No| J["Small fix forward,<br/>reviewed by a second person"]
```

## 5.3 Does the Old Code Fit the Database?

This is the check people skip. Rolling back the code does not roll back
the migration. These were run on Postgres 16:

| Migration in the new version | Old code after a rollback |
|---|---|
| Added a nullable column | Works |
| Added a `NOT NULL` column with no default | Old `INSERT` fails |
| Renamed a column | Old `SELECT` fails |

``` text
ERROR:  column "status" does not exist
ERROR:  null value in column "src" of relation "orders"
        violates not-null constraint
```

So add first, move the code over, and remove the old column in a later
release. The [zero-downtime migrations guide](08_zero_downtime_migrations.md)
covers this.

## 5.4 Be Careful With "Add Servers"

More servers help when the app is short of CPU. They hurt when the
database is the problem, because each new server opens more connections to
a database that is already struggling.

------------------------------------------------------------------------

# 6. Step 5 --- Find the Failing Route

## 6.1 The Wrong Way

``` bash
tail -f api.log | grep -i error
# it moves too fast to read
```

You see a scary error and spend 30 minutes on it. It has been there since
last month.

## 6.2 The Right Way

Log one JSON object per request, then count.

``` json
{"time":"2026-12-29T14:11:02Z","path":"/checkout","status":500,"version":"v42","host":"api-2"}
```

``` bash
jq -r 'select(.status >= 500) | .path' \
  api.log | sort | uniq -c | sort -rn
#  410 /checkout
#    3 /login
```

A 401 or 404 is not counted, since those are usually the client's side. If
a release suddenly returns 401 to everyone, count the 4xx too.

## 6.3 When the Log Is Not Clean

One line like `Server listening on 3000` stops `jq` with a parse error.
This version skips the lines that are not JSON:

``` bash
jq -rR 'fromjson? | select(.status >= 500) | .path' api.log \
  | sort | uniq -c | sort -rn
```

If paths contain ids, `/orders/17` and `/orders/18` are counted apart.
Replace the number first:

``` bash
jq -rR 'fromjson? | select(.status >= 500)
  | .path | gsub("/[0-9]+"; "/:id")' api.log | sort | uniq -c | sort -rn
#    2 /orders/:id
#    2 /checkout
```

## 6.4 Count by Something Else

| Count by | If one value stands out |
|---|---|
| `.path` | One feature is broken |
| `.host` | One machine is bad. Take it out |
| `.version` | The new deploy did it |
| User or tenant | One customer's data, or one heavy user |

## 6.5 Count or Percentage?

A busy route can have the most errors and still be healthy. Compare with
its total:

``` bash
grep '^{' api.log | jq -rs '
  group_by(.path)[]
  | {path: .[0].path, total: length,
     bad: (map(select(.status >= 500)) | length)}
  | "\(.path)  \(.bad)/\(.total)  \(100 * .bad / .total | floor)%"'
```

`-s` loads the whole file into memory, so cut a very big log down to the
bad minutes first.

------------------------------------------------------------------------

# 7. Step 6 --- Free the Stuck Query

## 7.1 What It Looks Like

Someone updates a row by hand and forgets `COMMIT`. Every checkout that
needs that row waits. Each waiting request holds a connection, the pool
runs out, and then pages that never touch that row fail as well.

``` mermaid
sequenceDiagram
    participant H as Someone in psql
    participant DB as Postgres
    participant A as Checkout requests
    H->>DB: BEGIN, UPDATE orders row 1
    Note over H: goes for lunch, no COMMIT
    A->>DB: UPDATE orders row 1
    Note over A,DB: waits, holding a connection
    A->>DB: more requests, more waiting
    Note over A: pool is empty, other pages fail
```

## 7.2 The Wrong Way

``` sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity;
```

This ends every session it is allowed to, good ones and your own included.
You also never learn who held the lock.

## 7.3 The Right Way

See who is waiting, and for whom:

``` sql
SELECT pid, pg_blocking_pids(pid) AS blocked_by,
       now() - query_start AS waiting, left(query, 60) AS query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';
```

``` text
  pid  | blocked_by |     waiting     | query
-------+------------+-----------------+-----------------------------
 74394 | {74388}    | 00:00:02.030589 | BEGIN; UPDATE orders SET ...
 74399 | {74394}    | 00:00:01.020764 | UPDATE orders SET status=...
```

Waits can form a chain. Here 74399 waits for 74394, which itself waits for
74388. Ending 74394 would kill a good request and fix nothing. This query
finds the session at the start of the chain:

``` sql
SELECT a.pid, a.usename, a.state,
       now() - a.xact_start AS open_for,
       left(a.query, 60) AS last_query
FROM pg_stat_activity a
WHERE cardinality(pg_blocking_pids(a.pid)) = 0
  AND a.pid IN (
    SELECT unnest(pg_blocking_pids(pid)) FROM pg_stat_activity
  );
```

``` text
  pid  | usename  |        state        |    open_for     | last_query
-------+----------+---------------------+-----------------+---------------------
 74388 | postgres | idle in transaction | 00:00:03.079003 | UPDATE orders SET ...
```

After ending 74388, both waiting updates finished on their own.

## 7.4 Cancel or Terminate?

| | `pg_cancel_backend` | `pg_terminate_backend` |
|---|---|---|
| Does | Stops the running query | Closes the whole session |
| On a running query | Works | Works |
| On `idle in transaction` | **Does nothing useful** | Works |
| Open transaction | Fails, needs a rollback | Rolled back |

An idle session has no query to cancel. In the test, cancel returned and
the other query stayed blocked. Terminate freed it, and the forgotten
change was rolled back.

``` mermaid
flowchart TD
    A["Found the first blocker"] --> B{"Its state?"}
    B -->|active| C["pg_cancel_backend"]
    B -->|idle in transaction| D["pg_terminate_backend"]
    C --> E{"Lock gone?"}
    E -->|Yes| F["Watch the waiting<br/>queries finish"]
    E -->|No| D
    D --> F
```

Look at `last_query` before you end anything. If it is a migration or a
big data fix, tell its owner, because all its uncommitted work is lost.

## 7.5 Stop It Next Time

``` sql
ALTER ROLE app_user SET lock_timeout = '3s';
ALTER ROLE app_user SET idle_in_transaction_session_timeout = '60s';
```

These apply to **new** sessions of that role, so restart the app or its
pool afterwards.

| Setting | What the test showed |
|---|---|
| `lock_timeout` | The waiting query failed with `canceling statement due to lock timeout` |
| `idle_in_transaction_session_timeout` | The forgotten session was closed and its change rolled back |

Set the idle timeout for the people who log in by hand too. They are the
ones who forget. For looking at production, give them a user that can only
read:

``` sql
CREATE ROLE prod_read LOGIN;
GRANT pg_read_all_data TO prod_read;   -- Postgres 14 and newer
```

With this role an `UPDATE` gave `permission denied for table orders`.

## 7.6 In MySQL

Not run for this guide. In MySQL 8, `SELECT * FROM sys.innodb_lock_waits`
shows who blocks whom. `KILL QUERY <id>` stops a statement and `KILL <id>`
closes the connection, so a forgotten transaction needs the second one.

------------------------------------------------------------------------

# 8. Step 7 --- Prove It Is Fixed

## 8.1 The Wrong Way

``` bash
curl localhost:3000/health
# { "ok": true }, and checkout still returns 500
```

A simple health check says the process is running. It says nothing about
payments. In the test, `/health` gave 200 while `/checkout` gave 500 on
the same server.

## 8.2 The Right Way

Do the real action, then watch the errors end.

``` bash
jq -r 'select(.status >= 500)
  | .time[11:16]' api.log | uniq -c
#   96 14:11
#    2 14:12
# nothing after 14:12
```

`uniq -c` only joins lines that are next to each other. If your log is
merged from many servers, add `sort` before it.

No errors can also mean no traffic. Check that successful checkouts came
back as well.

## 8.3 A Small Script for the Real Action

``` js
// smoke.mjs: one real action, not /health
const base = process.argv[2];
const res = await fetch(`${base}/checkout`, {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify({ sku: 'test-item', qty: 1 }),
  signal: AbortSignal.timeout(5000),
});
if (!res.ok) {
  console.error(`checkout failed: ${res.status}`);
  process.exit(1);
}
console.log('checkout ok');
```

Run it after every deploy, not only after an outage. Use a test product
and a test account, so it does not disturb real stock or reports.

## 8.4 Repair the Orders That Got Stuck

When errors stop, the damaged data stays. A timeout is the tricky case:
our side gave up, but the provider may have taken the money.

``` sql
SELECT o.id, o.status, p.status AS payment
FROM orders o
JOIN payments p ON p.order_id = o.id
WHERE p.status = 'captured'
  AND o.status <> 'paid'
  AND p.created_at >= '2026-12-29 13:58+05:30'
  AND p.created_at <  '2026-12-29 14:13+05:30';
```

This finds only what your own `payments` table knows. If the timeout hit
before you saved the row, the payment exists only on the provider's side,
so compare with their report for the same minutes.

Do not retry failed payments in a loop without an idempotency key. You can
charge people twice.

## 8.5 When Can You Close It?

- One real payment works.
- 5xx on that route are back to normal for 30 minutes.
- Stuck orders are repaired, or listed with an owner.
- Support knows it is over.

------------------------------------------------------------------------

# 9. Step 8 --- Write What Happened

## 9.1 The Wrong Way

``` text
Cause: human error
Action: be more careful
```

People hide the next mistake, and nothing in the system changes.

## 9.2 The Right Way

``` text
13:55 v42 out, timeout 5000 to 500
13:58 payments start failing
14:12 back on v41, errors stop
Fix: CI fails if timeout is under 2000
Owner: Aman, by 8 Jan
```

Write it within two days, while people still remember the times.

## 9.3 Three Questions

| Question | If the answer is bad |
|---|---|
| Why did we find it late? | Add an alert on failed payments |
| Why did it take long to fix? | Make rollback one command, and practise it |
| Why was it possible at all? | Add a check in CI |

## 9.4 Turn the Fix Into a Check

"Be careful with timeouts" is forgotten by March. This is not:

``` js
// check-config.js: run in CI, fails the build when a value is unsafe
import { readFileSync } from 'node:fs';

const MIN_PAYMENT_TIMEOUT_MS = 2000;
const config = JSON.parse(readFileSync(process.argv[2], 'utf8'));
const timeout = config.payment?.timeout;

if (!Number.isInteger(timeout) || timeout < MIN_PAYMENT_TIMEOUT_MS) {
  console.error(`payment.timeout is ${JSON.stringify(timeout)}, ` +
    `it must be a number of at least ${MIN_PAYMENT_TIMEOUT_MS}`);
  process.exit(1);
}
console.log('config ok');
```

It passes for `5000` and fails for `500`. It also fails for the text
`"5000"`. The example outage used a YAML file, so there you would parse
YAML instead of JSON.

``` mermaid
flowchart LR
    A["Outage"] --> B["Write-up"]
    B --> C["One fix, one owner,<br/>one date"]
    C --> D["Check in CI<br/>or an alert"]
    D --> E["Same mistake<br/>is stopped early"]
```

------------------------------------------------------------------------

# 10. The Checklist

Copy this into your team's wiki.

**Tell the team (first 5 minutes)**

- [ ] What users can't do, and since when
- [ ] Lead and fixer named
- [ ] Time of the next update

**Check what changed**

- [ ] Minute when the errors began
- [ ] `git log v41..v42 --oneline`
- [ ] `git diff v41 v42 config/`
- [ ] Flags, env variables, migrations, cron jobs, manual queries
- [ ] Provider status page, expired certificates

**Save the evidence**

- [ ] App logs, and `--previous` if it crashed
- [ ] `pg_stat_activity`
- [ ] Screenshots of the graphs

**Stop the damage**

- [ ] Old code fits the current database
- [ ] Rolled back, or feature turned off

**If it is still broken**

- [ ] 5xx counted by route, host and version
- [ ] First blocker found, only that one ended

**Prove it**

- [ ] One real payment works
- [ ] Errors ended, successful requests are back
- [ ] Stuck orders repaired
- [ ] Support told

**Within 2 days**

- [ ] Timeline written, no blame
- [ ] Each fix has one owner and one date

------------------------------------------------------------------------

# 11. Interview Questions

**Q1. Production is down after a deploy. What do you do first?** I tell
the team what is broken and since when, save the logs, and roll back. I
look for the bug after users are fine. Before the rollback I check that
the old code still works with the current database schema.

**Q2. When would you not roll back?** When a migration removed or renamed
something that the old code needs, or when nothing was deployed and the
cause is outside. Then I turn the feature off with a flag, or make a small
reviewed fix.

**Q3. `/health` is green but users see errors. Why?** The health check
probably only proves that the process answers. I test the real action, and
I alert on the error rate of important routes like checkout.

**Q4. Many queries are waiting on a lock. How do you find the cause?** I
use `pg_blocking_pids` with `pg_stat_activity` and follow the chain to the
session that blocks others but waits for nobody. If it is running a query
I cancel it. If it is idle in transaction I terminate it.

**Q5. Why does `pg_cancel_backend` not help with an idle transaction?** It
cancels the current query, and an idle session has none. The transaction
stays open and keeps its locks until it commits, rolls back, or the
session ends.

**Q6. What makes a good outage write-up?** Real times, the cause, why
nothing caught it, and a few fixes with one owner and one date each. It
should change the system and not tell people to be careful.

------------------------------------------------------------------------

# 12. Quick Reference

``` text
What changed?
  git log v41..v42 --oneline
  git diff v41 v42 config/

Save it
  kubectl logs <pod> > api.log
  kubectl logs <pod> --previous > old.log
  psql -c "TABLE pg_stat_activity" > db.txt

Go back
  kubectl rollout undo deploy/api
  kubectl rollout status deploy/api

Count the errors
  jq -r 'select(.status >= 500) | .path' api.log | sort | uniq -c | sort -rn

Who blocks whom?
  SELECT pid, pg_blocking_pids(pid), query
  FROM pg_stat_activity WHERE wait_event_type = 'Lock';

End the blocker
  running               pg_cancel_backend(pid)
  idle in transaction   pg_terminate_backend(pid)

Traps
  Undo does not restore an edited ConfigMap or Secret
  Rolling back code does not roll back a migration
  No errors can mean no traffic
  A timed-out payment may still have taken the money
```

> **Tell people, save the logs, go back to the version that worked. Then
> find the cause and make sure CI catches it next time.**
