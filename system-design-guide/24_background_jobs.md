<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Background Jobs --- Step-by-Step Deep Dive

A practical guide to moving slow work out of your API and running it
safely in the background, with one Postgres table and a small Node worker.

The SQL and the worker in Section 10 were run on Postgres 16 and Node,
with 12 passing tests. The tests called Postgres through `psql`, not the
`pg` package. Anything else that was not run (Express, BullMQ, pg-boss,
SQS, Docker, Kubernetes, other databases) is marked.

The key principle:

> **Save the job in the same transaction as the data, and expect every
> job to run more than once.**

``` mermaid
flowchart LR
    U["User"] --> A["API"]
    A -->|"user + job<br/>one transaction"| D[("Postgres")]
    A -->|"201 right away"| U
    D --> W1["Worker 1"]
    D --> W2["Worker 2"]
    W1 --> E["Email provider"]
    W2 --> P["PDF, reports"]
```

The 8 steps covered here:

``` text
1. Move slow work out of the API
2. Save the job in the database
3. One worker per job
4. Make it safe to run twice
5. Wait before you retry
6. Watch the failed ones
7. Rescue the stuck jobs
8. Stop after this job
```

------------------------------------------------------------------------

# 1. Should This Be a Job?

Ask one question: **does the user need the result to continue?**

| Work | Where | Why |
|---|---|---|
| Check the password | Request | The answer depends on it |
| Save the order | Request | The user must know it worked |
| Reserve the last seat | Request | "Maybe" is not an answer |
| Welcome email, SMS, push | Job | The user can continue without it |
| PDF, image resize, export | Job | Slow, and can be shown later |
| Sync to a CRM | Job | Another company's outage is not your user's problem |

A job costs something too. There is one more process to deploy, and errors
are no longer shown to anyone. If the work takes 20 ms and never leaves
your database, keep it in the request.

------------------------------------------------------------------------

# 2. Step 1 --- Move Slow Work Out of the API

## 2.1 The Wrong Way

``` js
app.post('/signup', async (req, res) => {
  await saveUser(req.body);
  await sendWelcomeEmail(req.body); // 30 seconds on a bad day
  res.sendStatus(201);
});
```

The user is already saved when the email call hangs. They click again and
see "email already taken", although they never got a success message.

## 2.2 The Right Way

``` js
app.post('/signup', async (req, res) => {
  await saveUserAndJob(req.body); // one transaction, see Step 2
  res.sendStatus(201);
});
// a separate worker process sends the email
```

(The Express code was not run.)

``` mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant D as Postgres
    participant W as Worker
    participant E as Email provider
    U->>A: POST /signup
    A->>D: save user and job
    A-->>U: 201
    W->>D: any job for me?
    D-->>W: job 7, welcome_email
    W->>E: send
    E-->>W: ok
    W->>D: job 7 is done
```

## 2.3 When the User Wants the Result Later

For an export or a report, return `202 Accepted` with an id:

``` text
POST /exports        -> 202 { "id": 7 }
GET  /exports/7      -> { "status": "running" }
GET  /exports/7      -> { "status": "done", "url": "..." }
```

Check that the export belongs to the logged-in user. Job ids are easy to
guess.

## 2.4 Run the Worker as Its Own Process

If the worker lives inside the API process, a heavy PDF blocks the event
loop and slows every request. As separate processes, each one can be
scaled and restarted alone. They can still share one codebase.

------------------------------------------------------------------------

# 3. Step 2 --- Save the Job in the Database

## 3.1 The Wrong Way

``` js
res.sendStatus(201);
sendWelcomeEmail(user); // no await
// a restart here loses the email
```

There is a second problem. If this promise rejects and nothing catches it,
Node ends the whole process by default.

## 3.2 The Right Way

``` sql
BEGIN;
INSERT INTO users (id) VALUES (42);
INSERT INTO jobs (type, payload)
VALUES ('welcome_email', '{"userId": 42}');
COMMIT;
```

Both rows are saved, or neither is. In the test, a `ROLLBACK` left no user
and no job.

With `pg`, run all of it on **one client** from `pool.connect()`.
`pool.query('BEGIN')` can send the next query to a different connection,
which is outside your transaction.

## 3.3 Why Not Push to Redis Directly?

``` mermaid
flowchart TD
    A["Save user in Postgres"] --> B{"Crash here?"}
    B -->|"no"| C["Push job to Redis"]
    B -->|"yes"| X["User exists,<br/>job never does"]
    C --> D["Fine"]
```

Two systems cannot share a normal transaction. Pushing to Redis first only
turns the problem around: a worker may look for a user that is not
committed yet, or never will be.

If you need a separate queue, write the job to a table in the same
transaction and let a small process copy it to the queue. That is the
**outbox pattern**.

## 3.4 What to Put in the Payload

| Store | Avoid | Why |
|---|---|---|
| `{"userId": 42}` | The whole user object | It may be old by the time the job runs |
| A file key | The file itself | Large rows slow the table down |
| An amount fixed at that moment | "Look up the price later" | Here you **want** the old value |
| Nothing secret | Passwords, tokens | Payloads end up in logs and admin pages |

Old jobs also outlive a deploy. If you rename a payload field, the new
worker must still read the old shape until the old jobs are gone.

------------------------------------------------------------------------

# 4. Step 3 --- One Worker Per Job

## 4.1 The Wrong Way

``` sql
SELECT id FROM jobs WHERE status = 'waiting' LIMIT 1;
-- then a second query sets it to 'running'
```

Two workers can both read job 7 before either one updates it. It works
well with one worker and breaks on the day you add another. The test did
exactly this, and both workers got the same id.

## 4.2 The Right Way

``` sql
UPDATE jobs SET status = 'running', locked_at = now(), attempts = attempts + 1
WHERE id = (SELECT id FROM jobs
            WHERE status = 'waiting' AND run_at <= now()
            ORDER BY run_at, id
            LIMIT 1 FOR UPDATE SKIP LOCKED)
RETURNING *;
```

| Part | What it does |
|---|---|
| `FOR UPDATE` | Locks the chosen row until this statement commits |
| `SKIP LOCKED` | Ignores rows locked by someone else, so nobody waits |
| `run_at <= now()` | Leaves delayed jobs and retries alone |
| `RETURNING *` | Gives the worker the job in the same round trip |

``` mermaid
sequenceDiagram
    participant A as Worker A
    participant D as Postgres
    participant B as Worker B
    A->>D: claim a job
    D->>D: lock job 7
    B->>D: claim a job
    D->>D: job 7 is locked, skip it
    D-->>B: job 8
    D-->>A: job 7
```

Tested with 8 workers and 60 jobs. All 60 ran, each exactly once.

## 4.3 Index Only the Waiting Rows

``` sql
CREATE INDEX jobs_waiting ON jobs (run_at, id) WHERE status = 'waiting';
```

Finished jobs are not in this index, so it stays small. With 200,000 done
jobs and 1,000 waiting ones, `EXPLAIN` showed an index scan on
`jobs_waiting` and no sort.

## 4.4 Taking Several Jobs at Once

For many tiny jobs, claim 10 per query:

``` sql
WITH next AS MATERIALIZED (
  SELECT id FROM jobs
  WHERE status = 'waiting' AND run_at <= now()
  ORDER BY run_at, id
  LIMIT 10 FOR UPDATE SKIP LOCKED
)
UPDATE jobs SET status = 'running', locked_at = now(), attempts = attempts + 1
FROM next WHERE jobs.id = next.id
RETURNING jobs.*;
```

Use the CTE and not `WHERE id IN (SELECT ... LIMIT 10 ...)`. With `IN`, the
planner may run the subquery more than once and take more than 10 rows.

The time limit from Step 7 now has to cover the whole batch, because the
tenth job waits for the nine before it.

## 4.5 Other Databases

Not run here.

| Database | How |
|---|---|
| MySQL 8.0+ | Has `FOR UPDATE SKIP LOCKED`, but no `UPDATE ... RETURNING`. Use `SELECT` then `UPDATE` in one transaction |
| MariaDB 10.6+ | Has `SKIP LOCKED`, same two-step approach |
| SQL Server | `WITH (UPDLOCK, READPAST, ROWLOCK)` and `OUTPUT` |
| Oracle | `FOR UPDATE SKIP LOCKED` |
| SQLite | One writer at a time, so a single `UPDATE ... RETURNING` is enough |

## 4.6 Polling

A worker that asks once per second is fine for most apps. If a second is
too long, send `NOTIFY` when you add a job and `LISTEN` in the worker.
Keep the polling as a backup, because a notification is lost if nobody is
connected at that moment. Many transaction-mode poolers do not support
`LISTEN`.

------------------------------------------------------------------------

# 5. Step 4 --- Make It Safe to Run Twice

## 5.1 The Wrong Way

``` sql
UPDATE wallets SET balance = balance + 50 WHERE user_id = 42;
```

The worker adds the money and crashes before it marks the job done. The
job runs again, and the user gets 100.

No queue can fully prevent this. The work and the "done" mark are two
steps, and a crash can always land between them.

## 5.2 The Right Way

`credits.job_id` is `UNIQUE`, and both writes are one statement:

``` sql
WITH paid AS (
  INSERT INTO credits (job_id, amount) VALUES (7, 50)
  ON CONFLICT (job_id) DO NOTHING
  RETURNING amount
)
UPDATE wallets SET balance = balance + paid.amount
FROM paid WHERE user_id = 42;
```

On the second run the insert returns nothing, so the update changes
nothing. Run twice in the test, the balance was 50.

The slide version uses a plain `INSERT` in a transaction. That is also
safe, but the second run raises a duplicate key error, and your worker must
treat that error as "already done". Otherwise it retries a job that
already worked.

## 5.3 Which Jobs Are Already Safe?

| Job | Safe to repeat? | What to do |
|---|---|---|
| Set `status = 'shipped'` | Yes | Nothing |
| Write a file to a fixed key | Yes | Nothing |
| `balance = balance + 50` | No | Unique job id, as above |
| Charge a card | No | Send an idempotency key to the provider |
| Send an email | No | Provider's idempotency key if it has one, else accept a rare duplicate |

## 5.4 Calls to Other Companies

``` mermaid
sequenceDiagram
    participant W as Worker
    participant P as Payment API
    W->>P: charge 500, key job-7
    P->>P: charge the card
    P--xW: the reply is lost
    Note over W: timeout, so retry later
    W->>P: charge 500, key job-7
    P-->>W: already done, same result
```

Use the **job id** as the key, not a random value made inside the handler.
A random value is new on every try, so it protects nothing. Also check how
long the provider remembers the key, since your last retry must fall
inside that time.

## 5.5 Don't Add the Same Job Twice

This is a different problem: two servers both run the nightly cron.

``` sql
INSERT INTO jobs (type, dedupe_key)
VALUES ('daily_report', 'daily_report:2026-12-28')
ON CONFLICT (dedupe_key) DO NOTHING;
```

The second insert does nothing. The protection ends when you delete the
row, so keep done jobs longer than the period you want to protect.

------------------------------------------------------------------------

# 6. Step 5 --- Wait Before You Retry

## 6.1 The Wrong Way

``` js
while (true) {
  try { return await run(job); }
  catch { /* try again now */ }
}
```

The provider is already in trouble, and now it gets thousands of calls a
minute from you. One bad job also blocks the worker forever.

## 6.2 The Right Way

``` sql
UPDATE jobs SET last_error = 'smtp timeout', locked_at = NULL,
  status = CASE WHEN attempts < 5 THEN 'waiting' ELSE 'failed' END,
  run_at = now() + interval '30 s' * 2 ^ attempts
WHERE id = 7;
```

| Failed try | Next status | Wait |
|---|---|---|
| 1 | waiting | 1 minute |
| 2 | waiting | 2 minutes |
| 3 | waiting | 4 minutes |
| 4 | waiting | 8 minutes |
| 5 | failed | none |

That covers an outage of about 15 minutes. If your provider can be down
for hours, allow more tries and put a maximum on the wait.

Count the attempt when the job is **claimed**, not when it fails. A job
that kills the worker never reaches the error code. If it isn't counted at
claim time, it will crash your workers forever.

## 6.3 Retry or Not?

| Error | Retry? |
|---|---|
| Timeout, connection reset | Yes, and it may already have worked (Step 4) |
| 500, 502, 503, 504 | Yes |
| 429 | Yes, and follow `Retry-After` if it is sent |
| 400, 422, bad email address | No, the input will not change |
| 401, 403 | No, alert someone, the key is probably wrong |
| A bug in your code | Retries won't fix it, but the job is there after the fix |

In the worker, throw `PermanentError` for the "No" rows. The job goes
straight to `failed` after one try.

## 6.4 Add Some Randomness

If 5,000 jobs fail in the same second, they all come back in the same
second. Spread them out:

``` sql
run_at = now() + interval '30 s' * 2 ^ attempts * (0.5 + random())
```

This gives between 50% and 150% of the normal wait. The worker in
Section 10 leaves it out to stay simple.

------------------------------------------------------------------------

# 7. Step 6 --- Watch the Failed Ones

## 7.1 The Wrong Way

``` js
try { await run(job); }
catch (e) { console.log(e); }
await markDone(job.id); // a failed job now says "done"
```

## 7.2 The Right Way

Keep the failed row, save the error on it, and check every minute:

``` sql
SELECT status, count(*), now() - min(run_at) AS oldest
FROM jobs
WHERE status IN ('waiting', 'failed')
GROUP BY status;
```

``` text
 status  | count |     oldest
---------+-------+-----------------
 failed  |     1 | 00:00:00.00008
 waiting |  1000 | 00:01:00.034374
```

| Signal | Alert when | Usually means |
|---|---|---|
| Failed count | Above zero, or above your normal level | A bug, or a provider problem |
| Oldest waiting job | Older than users will accept | Too few workers, or none at all |
| Waiting count | Growing for a long time | Jobs arrive faster than they finish |

**The age of the oldest job is the best single alert.** A count of 1,000
can be normal. A job that has waited an hour is not. It also catches a
dead worker, which produces no errors at all.

A negative `oldest` for waiting jobs means that every one of them is
scheduled for later.

## 7.3 Find the Pattern, Then Run Them Again

``` sql
SELECT type, last_error, count(*)
FROM jobs WHERE status = 'failed'
GROUP BY type, last_error ORDER BY count(*) DESC;

-- after the fix is deployed
UPDATE jobs SET status = 'waiting', attempts = 0, run_at = now()
WHERE status = 'failed' AND type = 'welcome_email';
```

Before you run 5,000 old jobs again, ask whether they still make sense. A
login code from last Tuesday should not be sent today.

## 7.4 Clean Up Done Jobs

``` sql
DELETE FROM jobs WHERE id IN (
  SELECT id FROM jobs
  WHERE status = 'done' AND run_at < now() - interval '7 days'
  LIMIT 5000
);
```

Repeat until it deletes nothing. Small batches keep locks short and give
autovacuum a chance to keep up.

------------------------------------------------------------------------

# 8. Step 7 --- Rescue the Stuck Jobs

## 8.1 The Wrong Way

``` text
 id | status  | locked_at
  7 | running | yesterday 18:04
-- the worker died at 18:05
```

The worker ran out of memory, so no error code ran. The row says
`running`, and no other worker will touch it.

## 8.2 The Right Way

Run this every minute:

``` sql
UPDATE jobs SET locked_at = NULL, last_error = 'worker stopped',
  status = CASE WHEN attempts < 5 THEN 'waiting' ELSE 'failed' END
WHERE status = 'running'
  AND locked_at < now() - interval '10 minutes';
```

The `attempts` check matters. Without it, a job that crashes the worker
every time would be rescued forever.

``` mermaid
stateDiagram-v2
    [*] --> waiting
    waiting --> running: claimed
    running --> done: worked
    running --> waiting: error, tries left
    running --> waiting: rescued
    running --> failed: no tries left
    failed --> waiting: run again by hand
    done --> [*]
```

## 8.3 The Slow Worker Problem

A worker can be slow and not dead. Job 7 takes 11 minutes, is rescued at
10, and worker B starts it. Then worker A finishes and marks **B's** run as
done. If B fails after that, nobody sees it.

The fix is to say which attempt you are finishing:

``` sql
UPDATE jobs SET status = 'done', locked_at = NULL
WHERE id = 7 AND attempts = 1 AND status = 'running';
```

The rescued job is on attempt 2, so A's update changes no rows. This was
tested for both "done" and "failed".

It protects the **row**, not the outside world. Both workers may still have
sent the email, which is why Step 4 comes first.

## 8.4 Picking the Limit

| Limit | Result |
|---|---|
| Shorter than the slowest job | Healthy jobs run twice |
| Much longer | The user waits after every crash |
| About 2x the slowest job | A good start |

If job times vary a lot, let the worker update `locked_at` every 30 seconds
while it works. Then the limit can be about 2 minutes for every job type.

Give every outside call a timeout below the limit. A `fetch` without your
own timeout can hold a job for minutes.

------------------------------------------------------------------------

# 9. Step 8 --- Stop After This Job

## 9.1 The Wrong Way

``` js
while (true) {
  await runNextJob();
}
// SIGTERM ends the process in the middle of a job
```

Every deploy cuts a job in half. In the test, the row stayed on `running`
after the signal, waiting for the rescue.

## 9.2 The Right Way

``` js
let stopping = false;
process.on('SIGTERM', () => { stopping = true; });

while (!stopping) await runNextJob();
```

With the handler, the same test finished the job, marked it `done`, and
then stopped.

``` mermaid
sequenceDiagram
    participant P as Platform
    participant W as Worker
    participant D as Postgres
    P->>W: SIGTERM
    W->>W: stop taking new jobs
    W->>W: finish the current job
    W->>D: job 7 is done
    W->>P: exit
    Note over P,W: too slow? SIGKILL, and the rescue takes over
```

Close the database pool after the loop. An open pool can keep the process
alive until the platform kills it.

## 9.3 Time Before the Kill

Defaults from the platforms, not run here.

| Platform | Default | Setting |
|---|---|---|
| `docker stop` | 10 seconds | `docker stop --time 60` |
| Docker Compose | 10 seconds | `stop_grace_period` |
| Kubernetes | 30 seconds | `terminationGracePeriodSeconds` |
| ECS | 30 seconds | `stopTimeout` |

**The signal may never arrive.** With `CMD npm start` or a shell-form
`CMD`, another process can be PID 1 and may not pass SIGTERM on. Use
`CMD ["node", "worker.js"]`.

If a job takes 40 minutes, don't raise the limit to 40 minutes. Split it
into smaller jobs, for example one per 1,000 rows. A crash then costs you
one small part.

------------------------------------------------------------------------

# 10. The Full Code

Compared with the slides, this version adds the attempt check from 8.3,
`PermanentError` and `dedupe_key`.

## 10.1 setup.sql

``` sql
CREATE TABLE jobs (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  type       text        NOT NULL,
  payload    jsonb       NOT NULL DEFAULT '{}',
  status     text        NOT NULL DEFAULT 'waiting'
             CHECK (status IN ('waiting', 'running', 'done', 'failed')),
  attempts   int         NOT NULL DEFAULT 0,
  run_at     timestamptz NOT NULL DEFAULT now(),
  locked_at  timestamptz,
  last_error text,
  dedupe_key text UNIQUE  -- optional, NULL means no check
);
CREATE INDEX jobs_waiting ON jobs (run_at, id) WHERE status = 'waiting';
CREATE INDEX jobs_running ON jobs (locked_at) WHERE status = 'running';

-- Take one job. Two workers never get the same row.
CREATE FUNCTION claim_job() RETURNS SETOF jobs LANGUAGE sql AS $$
  UPDATE jobs SET status = 'running', locked_at = now(), attempts = attempts + 1
  WHERE id = (SELECT id FROM jobs
              WHERE status = 'waiting' AND run_at <= now()
              ORDER BY run_at, id
              LIMIT 1 FOR UPDATE SKIP LOCKED)
  RETURNING *;
$$;

-- "attempt" proves that this worker still owns the job.
CREATE FUNCTION finish_job(job bigint, attempt int) RETURNS SETOF jobs LANGUAGE sql AS $$
  UPDATE jobs SET status = 'done', locked_at = NULL
  WHERE id = job AND attempts = attempt AND status = 'running'
  RETURNING *;
$$;

-- Wait 1, 2, 4, 8 minutes. After try 5, or if a retry can't help, mark it failed.
CREATE FUNCTION fail_job(job bigint, attempt int, err text, can_retry boolean)
RETURNS SETOF jobs LANGUAGE sql AS $$
  UPDATE jobs SET last_error = err, locked_at = NULL,
    status = CASE WHEN can_retry AND attempts < 5 THEN 'waiting' ELSE 'failed' END,
    run_at = now() + interval '30 s' * 2 ^ attempts
  WHERE id = job AND attempts = attempt AND status = 'running'
  RETURNING *;
$$;

-- Run every minute. Keep the limit above your slowest job.
CREATE FUNCTION rescue_jobs() RETURNS SETOF jobs LANGUAGE sql AS $$
  UPDATE jobs SET locked_at = NULL, last_error = 'worker stopped',
    status = CASE WHEN attempts < 5 THEN 'waiting' ELSE 'failed' END
  WHERE status = 'running' AND locked_at < now() - interval '10 minutes'
  RETURNING *;
$$;
```

## 10.2 worker.js

``` js
// worker.js
// query(sql, params) returns an array of rows. With the pg package:
//   const query = async (sql, params) => (await pool.query(sql, params)).rows
const sleep = ms => new Promise(resolve => setTimeout(resolve, ms));

// Throw this when trying again can't help, for example a bad email address.
class PermanentError extends Error {}

async function runNextJob(query, handlers) {
  const [job] = await query('SELECT * FROM claim_job()', []);
  if (!job) return false;

  try {
    const handler = handlers[job.type];
    if (!handler) throw new Error(`no handler for ${job.type}`);
    await handler(job.payload, job);
  } catch (err) {
    const canRetry = !(err instanceof PermanentError);
    await query('SELECT * FROM fail_job($1, $2, $3, $4)',
      [job.id, job.attempts, String(err?.message ?? err), canRetry]);
    return true;
  }

  const [done] = await query('SELECT * FROM finish_job($1, $2)', [job.id, job.attempts]);
  if (!done) console.warn(`job ${job.id} was rescued while it was still running`);
  return true;
}

async function startWorker(query, handlers, idleMs = 1000) {
  let stopping = false;
  for (const signal of ['SIGTERM', 'SIGINT']) {
    process.on(signal, () => { stopping = true; });
  }
  while (!stopping) {
    try {
      if (!(await runNextJob(query, handlers))) await sleep(idleMs);
    } catch (err) { // the database is unreachable, so wait and try again
      console.error('worker error:', err.message);
      await sleep(idleMs);
    }
  }
}

module.exports = { runNextJob, startWorker, PermanentError };
```

`finish_job` is outside the `try` on purpose. If the handler worked and the
database drops right after, the job stays on `running` and the rescue
repeats it. Inside the `try`, a job that worked would be recorded as a
handler error.

## 10.3 main.js

This file uses the `pg` package and was not run.

``` js
// main.js
const { Pool } = require('pg');
const { startWorker, PermanentError } = require('./worker');

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
pool.on('error', err => console.error('idle connection:', err.message));
const query = async (sql, params) => (await pool.query(sql, params)).rows;

const handlers = {
  async welcome_email({ userId }, job) {
    const [user] = await query('SELECT email FROM users WHERE id = $1', [userId]);
    if (!user) throw new PermanentError(`user ${userId} does not exist`);
    await sendEmail(user.email, { idempotencyKey: `job-${job.id}` }); // your provider
  },
};

const rescue = setInterval(() => {
  query('SELECT * FROM rescue_jobs()', [])
    .catch(err => console.error('rescue failed:', err.message));
}, 60_000);

startWorker(query, handlers).then(async () => {
  clearInterval(rescue);
  await pool.end();
});
```

The rescue can run in every worker. If two run at the same moment, the
second one finds nothing left to change.

------------------------------------------------------------------------

# 11. Table or Queue Tool?

| | Postgres table | pg-boss | BullMQ | SQS |
|---|---|---|---|---|
| Runs on | Your database | Your database | Redis | AWS |
| Same transaction as your data | Yes | Yes, if you pass it your connection | No, use an outbox | No, use an outbox |
| Retries, delays, schedules | You write them | Built in | Built in | Retries and short delays |
| Dashboard | SQL | SQL or an add-on | Add-ons | CloudWatch |
| Good fit | Few job types, small team | Node on Postgres | Many jobs, Redis already there | Already on AWS |

Not run here, so check the current docs of each tool.

Start with the table, or with pg-boss if you don't want to maintain the
code. Move when you measure a problem: the job table makes your main
database slow, or many different services must read the same events.

**A tool does not remove Step 4.** BullMQ and standard SQS queues can also
deliver a job more than once.

------------------------------------------------------------------------

# 12. Background Jobs Checklist

- [ ] The request does only what the user has to wait for
- [ ] The job is saved in the same transaction as the data
- [ ] The payload holds ids, and no secrets
- [ ] The worker is a separate process
- [ ] Jobs are claimed with `FOR UPDATE SKIP LOCKED`
- [ ] Claiming was tested with several workers at once
- [ ] There is a partial index on waiting jobs
- [ ] Every handler can run twice without harm
- [ ] The job id is sent to outside APIs as the idempotency key
- [ ] Attempts are counted when the job is claimed
- [ ] The wait doubles, and there is a last try
- [ ] Bad input goes straight to failed
- [ ] Failed jobs are kept with their error
- [ ] There is an alert on the oldest waiting job
- [ ] Stuck jobs are rescued, and the limit is above the slowest job
- [ ] Finishing a job checks the attempt number
- [ ] Every outside call has a timeout
- [ ] SIGTERM finishes the current job, and the platform allows the time
- [ ] Old done jobs are deleted in small batches

------------------------------------------------------------------------

# 13. Interview Questions

**Q1. How do you stop two workers from taking the same job?** Claim it in
one statement: an `UPDATE` whose subquery uses `FOR UPDATE SKIP LOCKED`.
The first worker locks the row, and the second skips it and takes the next
one. A `SELECT` followed by a separate `UPDATE` leaves a gap in which both
can read the same row.

**Q2. Can you guarantee that a job runs exactly once?** Not in general. The
work and the "done" mark are separate steps, and a crash can come between
them. You run the job at least once and make the effect happen once, with a
unique key in your database or an idempotency key at the provider.

**Q3. Why not push to Redis right after saving the user?** The process can
crash between the two, and then the user exists without a job. Save the job
in the same database transaction. If you need Redis, copy it from an outbox
table.

**Q4. A worker dies in the middle of a job. What happens?** The row stays on
`running`. A check every minute finds rows locked longer than the limit and
puts them back. The limit has to be longer than the slowest job, and the
attempt number stops a slow worker from finishing someone else's run.

**Q5. The queue has 100,000 waiting jobs. What do you do?** First see
whether jobs are finishing at all. If not, look at the failed ones and at
the provider. If they are, compare the arrival rate with the finish rate
and add workers, as long as the database and the provider can take it.
Then move urgent types, such as login codes, to their own workers so that
a big export cannot block them.

**Q6. When would you move from a Postgres table to Kafka or SQS?** When you
measure that the table is hurting the main database, or when many separate
services need the same events. "It is the standard tool" is not a reason
on its own, because you also get a second system to run and lose the shared
transaction.

------------------------------------------------------------------------

# 14. Quick Reference

``` text
Job or request?      does the user need the result to continue?
Add a job            same transaction as the data
Payload              ids, no secrets, readable by the next version
Claim                UPDATE ... (SELECT ... FOR UPDATE SKIP LOCKED) RETURNING *
Claim many           CTE AS MATERIALIZED with LIMIT 10
Index                (run_at, id) WHERE status = 'waiting'
Run twice safely     UNIQUE job_id + ON CONFLICT DO NOTHING
Outside APIs         job id as the idempotency key
Retry wait           30 s * 2 ^ attempts   = 1, 2, 4, 8 minutes
No retry             400, 422, bad input -> PermanentError
Best alert           age of the oldest waiting job
Stuck jobs           running and locked_at older than 2x the slowest job
Finish               WHERE id = ? AND attempts = ? AND status = 'running'
Deploy               SIGTERM -> finish this job -> close pool -> exit
Kill timers          Docker 10 s, Kubernetes 30 s
Clean up             delete done jobs in batches of 5000
```

> **Save it with the data, claim it with a lock, make it safe to repeat,
> and watch the oldest one.**
