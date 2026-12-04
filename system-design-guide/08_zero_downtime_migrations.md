<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Zero-Downtime Database Migrations --- Step-by-Step Deep Dive

A practical guide to changing the schema of a live database without a
maintenance window, without failed requests, and without losing the
ability to roll back.

All SQL in this guide is Postgres syntax and was run on Postgres 16.
MySQL notes are added where the behaviour differs.

The key principle:

> **Every schema change must work with the old code AND the new code at
> the same time.**

During a rolling deploy, old pods and new pods serve traffic together
for minutes. Any migration that breaks one of them is downtime.

``` mermaid
flowchart LR
    subgraph Deploy["Rolling deploy (a few minutes)"]
        O1[Old pod v1]
        O2[Old pod v1]
        N1[New pod v2]
    end
    LB[Load balancer] --> O1
    LB --> O2
    LB --> N1
    O1 --> DB[(Same database)]
    O2 --> DB
    N1 --> DB
```

The 8 steps covered here:

``` text
1. Expand, then contract
2. Build indexes concurrently
3. Add columns the safe way
4. Backfill in batches
5. Set a lock timeout
6. Add constraints as NOT VALID
7. Migrate before deploy
8. Drop columns last
```

------------------------------------------------------------------------

# 1. Why Migrations Cause Downtime

Most migration outages come from three things:

-   **Incompatible schema:** old code queries a column that the
    migration renamed or dropped.
-   **Locks:** an `ALTER TABLE` takes a lock that blocks reads or
    writes for as long as it runs.
-   **Heavy work:** a table rewrite, a full-table scan, or a giant
    `UPDATE` that floods the WAL and leaves replicas behind.

A useful first question for every migration:

> **What lock does this statement take, and for how long?**

## 1.1 Postgres Lock Levels You Need to Know

| Statement | Lock | Blocks reads? | Blocks writes? |
|---|---|---|---|
| `SELECT` | ACCESS SHARE | No | No |
| `CREATE INDEX` | SHARE | No | **Yes** |
| `CREATE INDEX CONCURRENTLY` | SHARE UPDATE EXCLUSIVE | No | No |
| `ALTER TABLE ... ADD COLUMN` | ACCESS EXCLUSIVE | **Yes** | **Yes** |
| `ALTER TABLE ... VALIDATE CONSTRAINT` | SHARE UPDATE EXCLUSIVE | No | No |
| `DROP TABLE` / `DROP COLUMN` | ACCESS EXCLUSIVE | **Yes** | **Yes** |

ACCESS EXCLUSIVE is fine **if it is held for milliseconds**. The danger
is holding it for seconds or minutes.

------------------------------------------------------------------------

# 2. Step 1 --- Expand, Then Contract

Never rename, retype, or drop something in a single deploy. Split the
change into phases so every phase is compatible with the code running
next to it.

``` mermaid
flowchart LR
    A["EXPAND<br/>add new column<br/>(old one stays)"] --> B["MIGRATE<br/>write to both<br/>backfill old rows<br/>switch reads"]
    B --> C["CONTRACT<br/>stop writing old<br/>drop old column<br/>(next release)"]
```

## 2.1 The Wrong Way

``` sql
ALTER TABLE users RENAME COLUMN name TO full_name;
-- old pods still run: SELECT name FROM users
-- ERROR: column "name" does not exist
```

The moment this runs, every old pod starts throwing errors, and you
cannot roll back the code because v1 needs `name`.

## 2.2 The Right Way

``` sql
-- Deploy 1 (expand)
ALTER TABLE users ADD COLUMN full_name text;
```

``` js
// Deploy 2: app writes both columns, reads the new one with a fallback
await db.query(
  'UPDATE users SET name = $1, full_name = $1 WHERE id = $2',
  [fullName, id]
);
const user = row.full_name ?? row.name;
```

``` sql
-- Backfill old rows (in batches, see Step 4)
UPDATE users SET full_name = name
WHERE id IN (SELECT id FROM users WHERE full_name IS NULL LIMIT 5000);
```

``` sql
-- Deploy 3 (contract), one release later
ALTER TABLE users DROP COLUMN name;
```

## 2.3 The Full Timeline

``` mermaid
sequenceDiagram
    participant Dev as Release
    participant DB as Database
    participant App as App code
    Dev->>DB: v1 migration: ADD COLUMN full_name
    Note over App: v1 code still reads/writes name only
    Dev->>App: v2 deploy: write both, read full_name ?? name
    Dev->>DB: Backfill full_name in batches
    Dev->>App: v3 deploy: read and write full_name only
    Note over DB,App: wait at least one release
    Dev->>DB: v4 migration: DROP COLUMN name
```

At every arrow, the version before and the version after can both run.
That is what makes rollback possible.

## 2.4 Where This Pattern Applies

| Change | Expand | Contract |
|---|---|---|
| Rename column | Add new column, dual write | Drop old column |
| Change type (int to bigint) | Add bigint column, dual write | Drop int column |
| Split table | Create new table, dual write | Drop old columns |
| Rename table | Create new table or a view | Drop old table |

------------------------------------------------------------------------

# 3. Step 2 --- Build Indexes Concurrently

A plain `CREATE INDEX` takes a SHARE lock. Reads keep working, but
**every INSERT, UPDATE and DELETE waits** until the build finishes. On a
50M-row table that can be minutes of failed writes.

## 3.1 The Wrong Way

``` sql
CREATE INDEX idx_orders_user ON orders (user_id);
-- writes to orders wait until this finishes
```

## 3.2 The Right Way

``` sql
CREATE INDEX CONCURRENTLY idx_orders_user ON orders (user_id);
-- reads and writes keep going
```

Rules for `CONCURRENTLY`:

-   It **cannot run inside a transaction block**. Postgres returns
    `CREATE INDEX CONCURRENTLY cannot run inside a transaction block`.
    Most migration tools wrap each file in a transaction, so turn that
    off for this file (Knex: `exports.config = { transaction: false }`).
-   It takes longer than a normal build, because it scans the table
    twice and waits for running transactions.
-   If it fails, it leaves an **INVALID index** behind. That index is
    still updated on every write but never used for reads.

## 3.3 Check for Invalid Indexes

``` sql
SELECT c.relname AS index_name
FROM pg_index i
JOIN pg_class c ON c.oid = i.indexrelid
WHERE NOT i.indisvalid;
```

If one shows up:

``` sql
DROP INDEX CONCURRENTLY idx_orders_user;
CREATE INDEX CONCURRENTLY idx_orders_user ON orders (user_id);
```

## 3.4 By Database

| Database | Online index build |
|---|---|
| Postgres | `CREATE INDEX CONCURRENTLY` |
| MySQL (InnoDB) | `ALTER TABLE ... ADD INDEX ..., ALGORITHM=INPLACE, LOCK=NONE` |
| Very large MySQL tables | gh-ost or pt-online-schema-change |

------------------------------------------------------------------------

# 4. Step 3 --- Add Columns the Safe Way

Adding a column is usually instant, but not always.

``` mermaid
flowchart TD
    A[ADD COLUMN] --> B{Has a default?}
    B -- No --> I[Instant: metadata only]
    B -- Yes --> C{Default is constant?<br/>e.g. 0, 'active', now at add time}
    C -- Yes, PG 11+ --> I
    C -- "No, volatile<br/>e.g. gen_random_uuid()" --> R[Full table rewrite<br/>under ACCESS EXCLUSIVE]
    style R fill:#7f1d1d,color:#fff
    style I fill:#14532d,color:#fff
```

## 4.1 The Wrong Way

``` sql
ALTER TABLE orders
  ADD COLUMN ref uuid NOT NULL DEFAULT gen_random_uuid();
-- every row gets its own value, so the whole table is rewritten
-- reads and writes are blocked for the entire rewrite
```

## 4.2 The Right Way

``` sql
-- 1. Instant, metadata only
ALTER TABLE orders ADD COLUMN ref uuid;

-- 2. App starts filling ref for new rows

-- 3. Backfill old rows in batches (Step 4)

-- 4. Enforce NOT NULL without a long lock (Step 6)
```

## 4.3 What Is Instant and What Is Not

| Change | Cost in Postgres |
|---|---|
| Add nullable column | Instant |
| Add column with constant default (PG 11+) | Instant |
| Add column with volatile default | **Table rewrite** |
| Change column type (most cases) | **Table rewrite** |
| Increase `varchar(n)` limit or `varchar` to `text` | Instant |
| `SET NOT NULL` on an existing column | **Full scan under ACCESS EXCLUSIVE** |

MySQL 8.0 can add most columns with `ALGORITHM=INSTANT`.

------------------------------------------------------------------------

# 5. Step 4 --- Backfill in Batches

Never fill a new column with one giant `UPDATE`.

## 5.1 The Wrong Way

``` sql
UPDATE users SET full_name = name;
-- 50M rows in one transaction
```

What this does:

-   Locks every updated row until the transaction commits.
-   Writes a huge amount of WAL, so replicas fall behind.
-   Leaves 50M dead row versions for vacuum.
-   If it fails at 90%, all of it rolls back.

## 5.2 The Right Way

``` sql
UPDATE users SET full_name = name
WHERE id IN (
  SELECT id FROM users
  WHERE full_name IS NULL
  LIMIT 5000
);
-- repeat until it updates 0 rows
```

A simple runner in Node:

``` js
async function backfill(db) {
  for (;;) {
    const { rowCount } = await db.query(`
      UPDATE users SET full_name = name
      WHERE id IN (
        SELECT id FROM users
        WHERE full_name IS NULL
        LIMIT 5000
      )`);
    if (rowCount === 0) break;
    await new Promise(r => setTimeout(r, 200)); // let replicas catch up
  }
}
```

``` mermaid
flowchart LR
    S[Start] --> U[UPDATE 5,000 rows<br/>WHERE new_col IS NULL]
    U --> C[COMMIT]
    C --> P[Pause ~200 ms]
    P --> Q{rowCount = 0?}
    Q -- No --> U
    Q -- Yes --> D[Done]
```

## 5.3 Batch Rules

-   **Size:** 1,000 to 10,000 rows per batch. Tune it so each batch
    takes well under a second.
-   **Pause:** give replicas and vacuum time to keep up. Watch
    replication lag while it runs.
-   **Restartable:** the `WHERE ... IS NULL` filter means you can kill
    and restart the job at any point.
-   **Out of the deploy:** run it as a background job, not inside the
    migration file.

In my Postgres 16 test, the batch loop finished with **0 rows left
null**, and the job could be stopped and resumed without double work.

------------------------------------------------------------------------

# 6. Step 5 --- Set a Lock Timeout

Even an instant `ALTER TABLE` needs an ACCESS EXCLUSIVE lock for a
moment. If a long-running query already holds a lock on the table, the
`ALTER` waits. While it waits, **every new query on that table queues
behind it**, including simple `SELECT`s.

``` mermaid
sequenceDiagram
    participant R as 10-min report (SELECT)
    participant M as ALTER TABLE
    participant Q as New app queries
    R->>R: holds ACCESS SHARE
    M->>M: wants ACCESS EXCLUSIVE, waits
    Q->>Q: wait behind the ALTER
    Note over Q: Site looks down,<br/>even for reads
```

## 6.1 The Wrong Way

``` sql
ALTER TABLE orders ADD COLUMN note text;
-- stuck behind a 10-minute report
-- every request on orders queues behind it
```

## 6.2 The Right Way

``` sql
SET lock_timeout = '3s';
ALTER TABLE orders ADD COLUMN note text;
-- if the lock is not free within 3 s:
-- ERROR: canceling statement due to lock timeout
```

Then retry with a small backoff. In my Postgres 16 test, the `ALTER`
was cancelled after exactly 3 seconds while another session held the
table, and nothing else was blocked for longer than that.

## 6.3 Timeouts to Know

| Setting | What it limits |
|---|---|
| `lock_timeout` | How long a statement waits to get a lock |
| `statement_timeout` | How long a statement may run in total |
| `idle_in_transaction_session_timeout` | How long a session can sit in an open transaction |

Good defaults for migrations: `lock_timeout` of 2--5 s, plus retries.

------------------------------------------------------------------------

# 7. Step 6 --- Add Constraints as NOT VALID

Adding a foreign key or `CHECK` normally scans every existing row while
holding a lock. Postgres lets you split that into two steps.

## 7.1 The Wrong Way

``` sql
ALTER TABLE orders
  ADD CONSTRAINT fk_user
  FOREIGN KEY (user_id) REFERENCES users (id);
-- scans every row of orders while writes wait
```

## 7.2 The Right Way

``` sql
-- Instant: new and updated rows are checked from now on
ALTER TABLE orders
  ADD CONSTRAINT fk_user
  FOREIGN KEY (user_id) REFERENCES users (id) NOT VALID;

-- Later: checks old rows with a lighter lock, writes keep running
ALTER TABLE orders VALIDATE CONSTRAINT fk_user;
```

``` mermaid
flowchart LR
    A["ADD CONSTRAINT ... NOT VALID<br/>instant"] --> B["New rows checked<br/>immediately"]
    B --> C["VALIDATE CONSTRAINT<br/>SHARE UPDATE EXCLUSIVE<br/>reads + writes continue"]
    C --> D[Constraint fully valid]
```

## 7.3 Safe NOT NULL (Postgres 12+)

`SET NOT NULL` scans the whole table under ACCESS EXCLUSIVE. Skip the
scan by proving it first with a `CHECK`:

``` sql
ALTER TABLE orders
  ADD CONSTRAINT ref_not_null CHECK (ref IS NOT NULL) NOT VALID;

ALTER TABLE orders VALIDATE CONSTRAINT ref_not_null;

-- Postgres sees the valid CHECK and skips the scan
ALTER TABLE orders ALTER COLUMN ref SET NOT NULL;

ALTER TABLE orders DROP CONSTRAINT ref_not_null;
```

## 7.4 Unique Constraints

Build the index first, then attach it:

``` sql
CREATE UNIQUE INDEX CONCURRENTLY uq_users_email ON users (email);
ALTER TABLE users
  ADD CONSTRAINT uq_users_email UNIQUE USING INDEX uq_users_email;
```

------------------------------------------------------------------------

# 8. Step 7 --- Migrate Before Deploy

Do not run migrations when the app starts.

## 8.1 The Wrong Way

``` js
// server.js
await runMigrations();
app.listen(3000);
// 10 pods start = 10 processes racing on the same ALTER
```

Problems:

-   Pods race each other for the same locks.
-   A slow migration delays every pod's health check, so the deploy
    fails.
-   A half-applied migration leaves pods running against an unknown
    schema.

## 8.2 The Right Way

``` mermaid
flowchart LR
    A[CI: build image] --> B["Migration job<br/>(runs once)"]
    B -->|success| C[Rolling deploy of new code]
    B -->|failure| X[Stop. Old code keeps running]
    C --> D["Next release:<br/>contract / cleanup"]
```

``` yaml
# pipeline (example)
steps:
  - run: npm run build
  - run: npx knex migrate:latest   # one job, one process
  - run: kubectl rollout restart deployment/api
```

Rules:

-   The migration must be **backward compatible** with the code that is
    currently live, because it runs before the new code ships.
-   If the migration fails, the deploy stops and the old code is still
    fine.
-   Cleanup (contract) migrations ship in a **later** release.

## 8.3 Tools

| Stack | Migration tool |
|---|---|
| Node | Knex, Prisma Migrate, node-pg-migrate |
| Java | Flyway, Liquibase |
| Go | golang-migrate, goose |
| Postgres-specific | pgroll, Sqitch |
| MySQL online changes | gh-ost, pt-online-schema-change |

------------------------------------------------------------------------

# 9. Step 8 --- Drop Columns Last

Dropping is the only step you cannot undo. Rollback only works while the
old column still exists.

## 9.1 The Wrong Way

``` sql
-- same release that stopped using the column
ALTER TABLE users DROP COLUMN name;
-- roll back to the previous release: it still reads "name" -> errors
```

## 9.2 The Right Way

``` sql
-- release N+1 or later, after checks
SET lock_timeout = '3s';
ALTER TABLE users DROP COLUMN name;
```

Checklist before you drop:

-   [ ] No code reads or writes the column (search the repo, including
    jobs, scripts and reports).
-   [ ] ORMs are not selecting it implicitly (`SELECT *`, model fields).
-   [ ] Query logs show no reads for a few days.
-   [ ] A backup or snapshot of the table exists.
-   [ ] The previous release no longer needs it for rollback.

In Postgres, `DROP COLUMN` is fast (it only marks the column as
dropped), so the risk is not the lock. The risk is the old code.

------------------------------------------------------------------------

# 10. Full Worked Example --- Rename `name` to `full_name`

``` mermaid
gantt
    title Rename users.name to users.full_name with zero downtime
    dateFormat X
    axisFormat %s
    section Database
    ADD COLUMN full_name           :a1, 0, 1
    Backfill in batches            :a3, 2, 4
    DROP COLUMN name               :a5, 7, 8
    section App
    v2 write both, read fallback   :a2, 1, 7
    v3 read/write full_name only   :a4, 4, 8
```

| Release | Database | App | Rollback safe? |
|---|---|---|---|
| R1 | `ADD COLUMN full_name text` | v1 unchanged | Yes |
| R2 | --- | Write both, read `full_name ?? name` | Yes |
| R2 job | Batched backfill | --- | Yes |
| R3 | --- | Read and write `full_name` only | Yes, to R2 |
| R4 | `DROP COLUMN name` | --- | To R3 only |

------------------------------------------------------------------------

# 11. Pre-Migration Checklist

-   [ ] Does this change work with the code that is live right now?
-   [ ] What lock does each statement take, and for how long?
-   [ ] Does anything rewrite or scan the whole table?
-   [ ] `lock_timeout` set, with retries?
-   [ ] Indexes built `CONCURRENTLY`, outside a transaction?
-   [ ] Constraints added `NOT VALID`, then validated?
-   [ ] Backfill is batched, restartable, and outside the migration?
-   [ ] Migration runs once, before the deploy, not on boot?
-   [ ] Drops scheduled for a later release?
-   [ ] Tested on a copy of production-size data?

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. How do you rename a column on a live table with no downtime?**
Expand and contract: add the new column, dual write, backfill in
batches, switch reads, then drop the old column in a later release.

**Q2. Why can a simple `ALTER TABLE ADD COLUMN` take the site down?**
It needs an ACCESS EXCLUSIVE lock. If a long query holds the table, the
ALTER waits, and every new query queues behind it. Use `lock_timeout`.

**Q3. What is the difference between `CREATE INDEX` and
`CREATE INDEX CONCURRENTLY`?** The plain version blocks writes until it
finishes. The concurrent version allows reads and writes, takes longer,
cannot run in a transaction, and can leave an INVALID index on failure.

**Q4. How do you add a NOT NULL column to a 100M-row table?** Add it
nullable, fill new rows in the app, backfill in batches, add a
`CHECK (col IS NOT NULL) NOT VALID`, validate it, then `SET NOT NULL`
(Postgres 12+ skips the scan).

**Q5. Why should migrations not run on app startup?** Multiple pods
race on the same locks, slow migrations break health checks, and a
failure leaves pods on an unknown schema. Run one migration job before
the rolling deploy.

**Q6. When is it safe to drop a column?** After no deployed version,
including the rollback target, reads or writes it, and after a backup.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Expand, then contract        never rename in one deploy
Index concurrently           no write lock
Add columns safely           nullable first
Backfill in batches          5,000 rows at a time
Set a lock timeout           fail fast, retry
Constraints NOT VALID        validate later
Migrate before deploy        one job, then code
Drop columns last            after a release
```

> **A migration is safe when the old code, the new code, and the
> rollback all still work at every step.**
