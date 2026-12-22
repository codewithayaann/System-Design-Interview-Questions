<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Audit Logs --- Step-by-Step Deep Dive

A practical guide to building an audit log that can answer "who changed
this, from what, to what, and when?" months later, and that nobody can
quietly rewrite.

The Postgres SQL in this guide was run on a local Postgres 16. The Node
code was tested with a stubbed database client. Anything that was not
run (MySQL, SQL Server, S3) is marked.

The key principle:

> **If the change was saved, its audit row was saved. If the audit row
> could not be saved, the change did not happen.**

Everything else (hashing, partitions, permissions) protects that row
after it is written.

``` mermaid
flowchart LR
    U["User or job"] --> A["API<br/>actor from session"]
    A --> T["One transaction"]
    T --> R[("refunds<br/>new amount")]
    T --> L[("audit_logs<br/>who, old, new, when")]
    L --> V["Nightly verify"]
    L --> S["Old months to<br/>cheap storage"]
    V --> X["Last hash saved<br/>outside the database"]
```

The 8 steps covered here:

``` text
1. Log every change
2. Take the actor from auth
3. Save old and new values
4. Same transaction
5. Make it append-only
6. Chain the hashes
7. No secrets in logs
8. Keep it searchable
```

------------------------------------------------------------------------

# 1. Audit Logs Are Not Application Logs

A refund went from Rs 500 to Rs 5,000. The app log says
`PATCH /refunds/81 200`. That does not tell the bank who did it or what
the old amount was.

| | Application log | Audit log |
|---|---|---|
| Question it answers | Why did the request fail? | Who changed this record? |
| Reader | Developers | Support, finance, security, auditors |
| Can you lose a line? | Usually fine | No |
| Can you sample it? | Yes | No |
| Kept for | Days or weeks | Months or years |
| Where | Log platform | Database table, then archive |
| Editable? | Does not matter much | Never |

Keep them separate, and put the same `request_id` in both. That lets you
go from an audit row to the full request trace.

------------------------------------------------------------------------

# 2. Step 1 --- Log Every Change

## 2.1 The Wrong Way

``` sql
UPDATE refunds SET amount = 5000 WHERE id = 81;
-- who? when? from what?
```

An `updated_at` and `updated_by` column is not enough either. They only
keep the **last** change, so the second edit erases the first.

## 2.2 The Right Way

One row per change, in one table:

| Column | Example | Why |
|---|---|---|
| `at` | `2026-12-22 09:00+00` | `timestamptz`, so there is no timezone guessing |
| `actor` | `user:12` | Who really did it |
| `acting_as` | `user:900` | Set when support impersonates a customer |
| `action` | `refund.update` | A fixed list of names you can filter on |
| `entity`, `entity_id` | `refunds`, `81` | Which record |
| `old_val`, `new_val` | `{"amount": 500}` | What changed |
| `reason` | `bank dispute 4417` | Why, when a human must explain |
| `ip`, `request_id` | `10.0.0.1`, `req-1` | Link to the request |

The full `CREATE TABLE` is in Section 10.

If some of your ids are UUIDs, make `entity_id` a `text` column. Do not
add a foreign key from `audit_logs` to the business table: the history
has to survive after the record is deleted.

## 2.3 What to Log

| Log it | Skip it |
|---|---|
| Money, price, limit and status changes | Page views of public data |
| Role, permission and login changes | Cache writes, counters |
| Deletes and bulk exports | `last_seen_at` updates |
| **Reads** of sensitive data (medical, KYC, salary) | Reads of ordinary data |
| Admin and support actions | Health checks |
| Failed attempts at sensitive actions | |

A database trigger cannot see a `SELECT`, so reads must be logged in the
app. A **failed** attempt must be written in its own transaction, because
the main one rolls back and would take the row with it.

------------------------------------------------------------------------

# 3. Step 2 --- Take the Actor From Auth

## 3.1 The Wrong Way

``` js
audit({ actor: req.body.actorId, action: 'refund.update' });
```

Anyone who can send a request can choose who gets blamed.

## 3.2 The Right Way

``` js
// Actor comes from the verified session, never from req.body
function auditContext(req) {
  if (!req.user?.id) throw new Error('audit: no authenticated actor');
  return {
    actor: `user:${req.user.id}`,
    actingAs: req.user.actingAs ? `user:${req.user.actingAs}` : null,
    ip: req.ip,
    requestId: req.id,
  };
}
```

No actor means an error, not a row that says `unknown`.

``` mermaid
flowchart TD
    A["Change is about to run"] --> B{"Who started it?"}
    B -->|"Logged-in user"| C["actor = user:12"]
    B -->|"Cron or queue job"| D["actor = service:billing"]
    B -->|"Support as a customer"| E["actor = user:7<br/>acting_as = user:900"]
    B -->|"Engineer in psql"| F["actor = db:asha<br/>reason is required"]
    B -->|"Cannot tell"| G["Reject the change"]
```

## 3.3 Edge Cases

-   **Queue jobs:** a job started by a user should carry that user's id
    in its payload. Log `service:billing` as the actor and keep the
    user's id or `request_id` with it, so the trail does not stop at the
    queue.
-   **Impersonation:** always store both people. If you only store the
    customer, support staff become invisible.
-   **`req.ip` behind a proxy:** in Express it is the load balancer's IP
    until you configure `trust proxy`. Do not set it to blindly trust
    every `X-Forwarded-For`, because clients can send that header.
-   **Shared accounts:** if five people use `admin@`, the log can only
    say `admin@`. Fix the accounts first.

------------------------------------------------------------------------

# 4. Step 3 --- Save Old and New Values

## 4.1 The Wrong Way

``` sql
INSERT INTO audit_logs (action) VALUES ('order updated');
-- updated from what?
```

## 4.2 The Right Way

Store only the fields that changed:

``` js
function diff(entity, before, after) {
  const fields = SAFE[entity];   // allow-list, see Step 7
  if (!fields) throw new Error(`no audit allow-list for ${entity}`);
  const oldVal = {};
  const newVal = {};
  for (const k of fields) {
    if (!isDeepStrictEqual(before?.[k], after?.[k])) {
      if (before) oldVal[k] = before[k];
      if (after) newVal[k] = after[k];
    }
  }
  return { oldVal, newVal };
}
```

| Operation | `old_val` | `new_val` |
|---|---|---|
| Create | empty | all allowed fields |
| Update | changed fields, before | changed fields, after |
| Delete | all allowed fields | empty |

## 4.3 Read the Old Value Under a Lock

If you read the row, then update it later, another request can change it
in between. Your log would then claim an old value that was already gone.

``` sql
BEGIN;
SELECT * FROM refunds WHERE id = 81 FOR UPDATE;  -- lock, then read
UPDATE refunds SET amount = 5000 WHERE id = 81 RETURNING *;
-- insert the audit row
COMMIT;
```

Postgres 18 can also return both versions from one statement with
`RETURNING old.*, new.*` (not run here).

## 4.4 Undo Is a New Change

To fix a wrong value, read `old_val`, apply it as a normal update, and
let that write its own audit row. The history then shows the mistake
**and** the correction.

------------------------------------------------------------------------

# 5. Step 4 --- Same Transaction

## 5.1 The Wrong Way

``` js
await db.query(updateSql);
// crash here = money moved, no record
logger.audit(entry);
```

## 5.2 The Right Way

``` js
async function withTransaction(pool, fn) {
  const client = await pool.connect();
  let broken;
  try {
    await client.query('BEGIN');
    const result = await fn(client);
    await client.query('COMMIT');
    return result;
  } catch (err) {
    try { await client.query('ROLLBACK'); } catch (e) { broken = e; }
    throw err;
  } finally {
    client.release(broken); // a broken connection is thrown away
  }
}
```

**The pool trap:** with node-postgres, `pool.query('BEGIN')` followed by
`pool.query(updateSql)` can run on two different connections, so there is
no transaction at all. Take one client and use it for every statement.

``` mermaid
sequenceDiagram
    participant API
    participant DB as Postgres
    API->>DB: BEGIN
    API->>DB: SELECT refund 81 FOR UPDATE
    API->>DB: UPDATE amount to 5000
    API->>DB: INSERT audit row
    alt audit insert works
        API->>DB: COMMIT
        Note over DB: both rows saved
    else audit insert fails
        API->>DB: ROLLBACK
        Note over DB: refund is still 500
    end
```

In the test, an audit insert with a NULL actor failed and the refund
update in the same transaction was rolled back with it.

## 5.3 App Code or Database Trigger?

| | App code | Trigger |
|---|---|---|
| Catches manual SQL in psql | No | Yes |
| Knows the user and the reason | Yes | Only if the app passes it in |
| Can log reads | Yes | No |
| Can be forgotten in a new endpoint | Yes | No |
| Business names (`refund.approve`) | Yes | Only insert, update, delete |

A good default: triggers on the few tables that hold money and
permissions, app code for business actions and reads. For one table pick
**one** of them, or every change is logged twice.

## 5.4 A Reusable Trigger

It takes the allow-list as arguments, stores only changed fields, and
refuses to run without an actor.

``` sql
CREATE FUNCTION audit_row_change() RETURNS trigger
LANGUAGE plpgsql AS $$
DECLARE
  who  text  := nullif(current_setting('app.actor', true), '');
  o    jsonb := CASE WHEN TG_OP <> 'INSERT' THEN to_jsonb(OLD) END;
  n    jsonb := CASE WHEN TG_OP <> 'DELETE' THEN to_jsonb(NEW) END;
  oldv jsonb;
  newv jsonb;
BEGIN
  IF who IS NULL THEN
    RAISE EXCEPTION 'app.actor is not set';
  END IF;

  -- TG_ARGV is the allow-list; keep only keys whose value changed
  SELECT jsonb_object_agg(k, o -> k) FILTER (WHERE o IS NOT NULL),
         jsonb_object_agg(k, n -> k) FILTER (WHERE n IS NOT NULL)
    INTO oldv, newv
    FROM unnest(TG_ARGV) AS k
   WHERE (o -> k) IS DISTINCT FROM (n -> k);

  IF oldv IS NULL AND newv IS NULL THEN RETURN NULL; END IF;

  INSERT INTO audit_logs (actor, action, entity, entity_id,
                          old_val, new_val, request_id)
  VALUES (who, TG_TABLE_NAME || '.' || lower(TG_OP), TG_TABLE_NAME,
          (coalesce(n, o) ->> 'id')::bigint, oldv, newv,
          nullif(current_setting('app.request_id', true), ''));
  RETURN NULL;
END $$;

CREATE TRIGGER refunds_audit
  AFTER INSERT OR UPDATE OR DELETE ON refunds
  FOR EACH ROW EXECUTE FUNCTION audit_row_change('amount', 'status');
```

The app passes the actor for this transaction only:

``` sql
BEGIN;
SELECT set_config('app.actor', 'user:12', true),
       set_config('app.request_id', 'req-2', true);
UPDATE refunds SET amount = 700 WHERE id = 81;
COMMIT;
```

The third argument `true` makes the setting end with the transaction. With
a pooled connection a session-level `SET` would leak user 12's name into
the next person's request.

After the transaction the setting reads back as an empty string, not
NULL. That is why the trigger uses `nullif(..., '')`.

## 5.5 When the Logs Live in Another System

A transaction cannot cover Postgres and Kafka or Elasticsearch together.
Write the audit row to Postgres in the transaction, then ship it with a
worker (the outbox pattern). Delivery is at least once, so the consumer
should ignore an audit id it has already stored.

------------------------------------------------------------------------

# 6. Step 5 --- Make It Append-Only

## 6.1 The Wrong Way

``` sql
GRANT ALL ON audit_logs TO app;
DELETE FROM audit_logs WHERE id = 912;  -- works
```

## 6.2 The Right Way

``` sql
REVOKE ALL ON audit_logs, audit_chain_head FROM PUBLIC, app;
GRANT SELECT ON audit_logs TO app;
GRANT INSERT (actor, acting_as, action, entity, entity_id,
              old_val, new_val, reason, ip, request_id)
  ON audit_logs TO app;
```

The `INSERT` grant lists columns on purpose. `at`, `seq` and `hash` are
missing, so the app cannot backdate a row or invent a hash.

What happened when each was tried:

| Attempt | Result |
|---|---|
| App: `UPDATE`, `DELETE`, `TRUNCATE` | `permission denied for table audit_logs` |
| App: `INSERT` with its own `at` | `permission denied for table audit_logs` |
| App: `ALTER TABLE ... DISABLE TRIGGER` | `must be owner of table audit_logs` |
| Superuser: `UPDATE`, `DELETE`, `TRUNCATE` | `audit_logs is append-only` (trigger) |
| Superuser: `TRUNCATE audit_logs_2026_12` | **Works.** The parent's truncate trigger does not fire |

## 6.3 Rules That People Miss

-   **The app must not own the table.** An owner can grant itself
    anything and disable triggers. Create tables with a separate
    migration role.
-   **Row triggers do not fire on `TRUNCATE`.** It needs its own
    statement-level trigger, and with partitions, one on each partition.
-   **Triggers do not stop a superuser.** They can disable the trigger or
    set `session_replication_role = replica`. The trigger catches
    accidents. Step 6 catches intent.
-   **Append-only does not mean true.** A hacked app can still insert a
    false row. It just cannot remove the real ones.

## 6.4 Other Databases (not run for this guide)

| Database | How |
|---|---|
| MySQL | Grant only `INSERT, SELECT`. Block edits with `SIGNAL SQLSTATE '45000'` in triggers. `TRUNCATE` skips delete triggers and needs the `DROP` privilege, so do not grant it |
| SQL Server 2022 | Append-only ledger tables, with built-in verification |
| MongoDB | A custom role with only `insert` and `find`. Multi-document transactions need a replica set |
| S3 archive | Object Lock in compliance mode |

------------------------------------------------------------------------

# 7. Step 6 --- Chain the Hashes

Permissions cannot stop the person who owns the database. A hash chain
does not stop them either, but it makes the edit **visible**.

``` mermaid
flowchart LR
    G["GENESIS"] --> A["Row 1<br/>hash = sha256 of<br/>GENESIS + row 1"]
    A --> B["Row 2<br/>hash = sha256 of<br/>hash 1 + row 2"]
    B --> C["Row 3<br/>hash = sha256 of<br/>hash 2 + row 3"]
    C --> D["Anchor<br/>last hash saved<br/>outside the database"]
```

## 7.1 The Wrong Way

``` sql
-- two requests run this at the same time
SELECT hash FROM audit_logs ORDER BY id DESC LIMIT 1;
-- both get the same previous hash, and the chain forks
```

Ordering by `id` is also wrong. Identity values are handed out before
commit, so commit order can differ from id order, and rollbacks leave
gaps.

## 7.2 The Right Way

Keep one "head" row. Each writer updates it, which locks it until commit,
so the next writer waits and sees the right previous hash.

``` sql
CREATE FUNCTION audit_chain() RETURNS trigger
LANGUAGE plpgsql SECURITY DEFINER
SET search_path = public, pg_temp AS $$
BEGIN
  UPDATE audit_chain_head SET seq = seq + 1
    RETURNING seq, hash INTO NEW.seq, NEW.prev_hash;
  NEW.hash := audit_row_hash(NEW);
  UPDATE audit_chain_head SET hash = NEW.hash;
  RETURN NEW;
END $$;
```

`seq` has no gaps, because a rollback also undoes the head update. So a
missing number means a missing row.

Details that matter in `audit_row_hash` (full code in Section 10):

-   **List the columns by name.** If you hash the whole row, adding a
    column next year breaks every old hash.
-   **Fix the timezone.** The function sets `timezone = 'UTC'`.
    Otherwise the same row hashes differently in another session.
-   **`jsonb` normalises key order**, so the same data gives the same
    text. In plain JavaScript, `JSON.stringify` keeps insertion order, so
    sort the keys yourself.
-   `sha256()` is built into Postgres 11+. No extension is needed.

## 7.3 Verify Every Night

``` sql
WITH c AS (
  SELECT a.seq, a.prev_hash, a.hash,
         audit_row_hash(a)              AS expected,
         lag(a.hash) OVER (ORDER BY seq) AS prior_hash,
         lag(a.seq)  OVER (ORDER BY seq) AS prior_seq
  FROM audit_logs a
)
SELECT seq,
       hash <> expected            AS row_edited,
       prev_hash <> prior_hash     AS link_broken,
       seq <> prior_seq + 1        AS rows_missing
FROM c
WHERE hash <> expected
   OR prev_hash <> prior_hash
   OR seq <> prior_seq + 1
ORDER BY seq;
```

No rows means the chain is intact. Results on about 2,000 rows written
by 8 clients at once:

| Tampering | What the check showed |
|---|---|
| None | 0 rows |
| Edit row 912 | 912: `row_edited` |
| Edit row 912 and recompute its hash | 913: `link_broken` |
| Delete row 912 | 913: `link_broken` and `rows_missing` |
| Delete the **last** 4 rows | **0 rows. Not detected** |

The last line is the weak spot. Nothing comes after the final row, so
nothing breaks. Comparing with `audit_chain_head` shows it (2004 against
2000), but a superuser can edit that too, or recompute the whole chain.

**So copy the latest `seq` and `hash` somewhere the DBA cannot write**: an
S3 bucket with Object Lock in another account, or a signed email to the
auditor. On the next check, that `seq` must still have that hash.

## 7.4 The Cost

The head row lets only one audited transaction commit at a time.

| Test (8 clients, laptop, local socket) | Transactions per second |
|---|---|
| Without the chain | about 51,000 |
| With the chain | about 12,000 |

Real transactions hold the lock longer, including the network trip to
`COMMIT`, so expect much less. To keep it healthy:

-   Write the audit row **last** in the transaction.
-   Never call an external API while the transaction is open.
-   Need more? Keep one chain per tenant, or insert rows unhashed and let
    one worker chain them every minute. The trade-off is a short window
    where an edit is not visible.

Many products do not need a chain. Steps 1 to 5 come first. Add this when
you must prove the log was not changed.

------------------------------------------------------------------------

# 8. Step 7 --- No Secrets in Logs

An append-only table is the worst place for a password hash, because you
have made it hard to delete.

## 8.1 The Wrong Way

``` js
audit({ action: 'user.update', new_val: user });
// password_hash, otp, reset_token...
```

## 8.2 The Right Way

``` js
const SAFE = {
  refunds: ['amount', 'status'],
  users: ['name', 'email', 'role'],
};
```

Use an allow-list, not a block-list. With a block-list, the
`totp_secret` column someone adds next year is logged on day one. With an
allow-list it is ignored until somebody decides it is safe.

| Data | What to store |
|---|---|
| Password, OTP, API key, JWT | Nothing. Log the action `user.password_changed` |
| Card number | Last 4 digits only |
| Bank account | Last 4 digits only |
| Email, phone | Only if you need it to investigate |
| Free-text notes | Be careful, people paste anything into them |

A change to a field outside the list is dropped silently. The trigger in
Section 5.4 logs nothing when only `card_token` changes. If the fact that
it changed matters, log an action without the value.

## 8.3 Append-Only and the Right to Be Forgotten

A user can ask you to delete personal data that sits in a log you cannot
edit. Plan for it at design time:

-   Log `user:12`, not the name and email. Delete the profile and the log
    holds only an id.
-   If you must log personal values, encrypt them with a key per user and
    delete the key when asked.
-   Laws often allow keeping some records for legal reasons. Ask your
    legal team, not your ORM.

Limit who can read the log too, and log those reads.

------------------------------------------------------------------------

# 9. Step 8 --- Keep It Searchable

## 9.1 The Wrong Way

``` sql
SELECT * FROM audit_logs WHERE entity_id = 81;
-- full scan, slower every month
```

## 9.2 The Right Way

``` sql
CREATE INDEX audit_entity_idx ON audit_logs (entity, entity_id, at DESC);
CREATE INDEX audit_actor_idx  ON audit_logs (actor, at DESC);

SELECT at, actor, action, old_val, new_val
FROM audit_logs
WHERE entity = 'refunds' AND entity_id = 81
ORDER BY at DESC
LIMIT 50;
```

On 300,000 rows (unpartitioned test table, 15 matches):

| | Plan | Time |
|---|---|---|
| No index | Seq Scan, then sort | 11.6 ms |
| `(entity, entity_id, at DESC)` | Index Scan, no sort | 0.06 ms |

The gap grows with the table, because the scan reads every row and the
index does not. Every index also slows inserts, so skip a GIN index on
`old_val` and `new_val` until you have a query that needs it.

## 9.3 Partition by Month

Deleting 30 million old rows is slow and leaves dead rows for vacuum.
Removing a partition is nearly instant.

``` sql
-- cannot run inside a transaction block (Postgres 14+)
ALTER TABLE audit_logs DETACH PARTITION audit_logs_2026_12 CONCURRENTLY;
-- export it to S3 or Parquet, check the row count, then drop it
```

``` mermaid
flowchart LR
    A["This month<br/>hot, all writes"] --> B["Recent months<br/>in Postgres, indexed"]
    B --> C["Detach partition"]
    C --> D["Export and<br/>check the count"]
    D --> E["S3 with Object Lock<br/>Parquet files"]
    E --> F["Delete when the<br/>retention time ends"]
```

Partition gotchas:

-   **No partition for next month means every audited change fails**, with
    `no partition of relation "audit_logs" found for row`. The audit is in
    the same transaction, so refunds stop too. Create partitions months
    ahead (pg_partman or a cron job) and alert when the next is missing.
-   The primary key must include the partition column, so it is
    `(id, at)`.
-   A query without a time filter checks the index of **every**
    partition. Add `at >= ...` when you can.
-   Before you drop an old month, save its last `seq` and `hash`. The
    first row you keep has to link to it.

## 9.4 How Long to Keep It

It depends on your industry and country. As one example, PCI DSS asks for
12 months of audit history with the latest 3 months ready to search. Write
your number down and automate it. "Forever" costs money and is a privacy
risk.

------------------------------------------------------------------------

# 10. The Full Setup

These are the files that were run for this guide.

## 10.1 Postgres

Run it as the migration role, not as `app`. Change the partition dates to
your own months.

``` sql
-- 1. Roles: the app must NOT own the table
CREATE ROLE app LOGIN;

-- 2. Audit table, one partition per month
CREATE TABLE audit_logs (
  id          bigint GENERATED ALWAYS AS IDENTITY,
  at          timestamptz NOT NULL DEFAULT now(),
  actor       text NOT NULL,
  acting_as   text,
  action      text NOT NULL,
  entity      text NOT NULL,
  entity_id   bigint NOT NULL,
  old_val     jsonb,
  new_val     jsonb,
  reason      text,
  ip          inet,
  request_id  text,
  seq         bigint NOT NULL,
  prev_hash   text NOT NULL,
  hash        text NOT NULL,
  PRIMARY KEY (id, at)
) PARTITION BY RANGE (at);

CREATE TABLE audit_logs_2026_12 PARTITION OF audit_logs
  FOR VALUES FROM ('2026-12-01 00:00+00') TO ('2027-01-01 00:00+00');
CREATE TABLE audit_logs_2027_01 PARTITION OF audit_logs
  FOR VALUES FROM ('2027-01-01 00:00+00') TO ('2027-02-01 00:00+00');

CREATE INDEX audit_entity_idx ON audit_logs (entity, entity_id, at DESC);
CREATE INDEX audit_actor_idx  ON audit_logs (actor, at DESC);

-- 3. Hash chain: one head row, locked by each writer until commit
CREATE TABLE audit_chain_head (
  only_row boolean PRIMARY KEY DEFAULT true CHECK (only_row),
  seq      bigint NOT NULL,
  hash     text   NOT NULL
);
INSERT INTO audit_chain_head (seq, hash) VALUES (0, 'GENESIS');

CREATE FUNCTION audit_row_hash(r audit_logs) RETURNS text
LANGUAGE sql STABLE
SET timezone = 'UTC' SET datestyle = 'ISO' AS $$
  SELECT encode(sha256(convert_to(
    r.prev_hash || jsonb_build_object(
      'seq', r.seq, 'at', r.at, 'actor', r.actor,
      'acting_as', r.acting_as, 'action', r.action,
      'entity', r.entity, 'entity_id', r.entity_id,
      'old_val', r.old_val, 'new_val', r.new_val,
      'reason', r.reason, 'ip', r.ip,
      'request_id', r.request_id)::text, 'UTF8')), 'hex')
$$;

CREATE FUNCTION audit_chain() RETURNS trigger
LANGUAGE plpgsql SECURITY DEFINER
SET search_path = public, pg_temp AS $$
BEGIN
  UPDATE audit_chain_head SET seq = seq + 1
    RETURNING seq, hash INTO NEW.seq, NEW.prev_hash;
  NEW.hash := audit_row_hash(NEW);
  UPDATE audit_chain_head SET hash = NEW.hash;
  RETURN NEW;
END $$;
CREATE TRIGGER audit_chain BEFORE INSERT ON audit_logs
  FOR EACH ROW EXECUTE FUNCTION audit_chain();

-- 4. Append-only
CREATE FUNCTION audit_no_edit() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN RAISE EXCEPTION 'audit_logs is append-only'; END $$;
CREATE TRIGGER audit_no_edit BEFORE UPDATE OR DELETE ON audit_logs
  FOR EACH ROW EXECUTE FUNCTION audit_no_edit();
CREATE TRIGGER audit_no_truncate BEFORE TRUNCATE ON audit_logs
  FOR EACH STATEMENT EXECUTE FUNCTION audit_no_edit();

REVOKE ALL ON audit_logs, audit_chain_head FROM PUBLIC, app;
GRANT SELECT ON audit_logs TO app;
GRANT INSERT (actor, acting_as, action, entity, entity_id,
              old_val, new_val, reason, ip, request_id)
  ON audit_logs TO app;
```

Bulk loading old history? Do not push a million rows through the chain
trigger in one transaction. It updates the head row twice per row and
slows down badly. Load in small batches.

## 10.2 Node

Tested with `node --test` and a stubbed client: the statements run in
order on one connection, the actor comes from the session, and a failed
audit insert ends in `ROLLBACK`.

``` js
const { isDeepStrictEqual } = require('node:util');

const SAFE = {
  refunds: ['amount', 'status'],
  users: ['name', 'email', 'role'],
};

// Only allow-listed keys, and only the ones that changed
function diff(entity, before, after) {
  const fields = SAFE[entity];
  if (!fields) throw new Error(`no audit allow-list for ${entity}`);
  const oldVal = {};
  const newVal = {};
  for (const k of fields) {
    if (!isDeepStrictEqual(before?.[k], after?.[k])) {
      if (before) oldVal[k] = before[k];
      if (after) newVal[k] = after[k];
    }
  }
  return { oldVal, newVal };
}

// Actor comes from the verified session, never from req.body
function auditContext(req) {
  if (!req.user?.id) throw new Error('audit: no authenticated actor');
  return {
    actor: `user:${req.user.id}`,
    actingAs: req.user.actingAs ? `user:${req.user.actingAs}` : null,
    ip: req.ip,
    requestId: req.id,
  };
}

async function writeAudit(client, ctx, { action, entity, entityId, before, after, reason }) {
  const { oldVal, newVal } = diff(entity, before, after);
  await client.query(
    `INSERT INTO audit_logs
       (actor, acting_as, action, entity, entity_id,
        old_val, new_val, reason, ip, request_id)
     VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10)`,
    [ctx.actor, ctx.actingAs, action, entity, entityId,
     JSON.stringify(oldVal), JSON.stringify(newVal),
     reason ?? null, ctx.ip, ctx.requestId]
  );
}

async function withTransaction(pool, fn) {
  const client = await pool.connect();
  let broken;
  try {
    await client.query('BEGIN');
    const result = await fn(client);
    await client.query('COMMIT');
    return result;
  } catch (err) {
    try { await client.query('ROLLBACK'); } catch (e) { broken = e; }
    throw err;
  } finally {
    client.release(broken); // a broken connection is thrown away
  }
}

async function updateRefund(pool, req, refundId, amount, reason) {
  const ctx = auditContext(req);
  return withTransaction(pool, async (client) => {
    const { rows: [before] } = await client.query(
      'SELECT * FROM refunds WHERE id = $1 FOR UPDATE', [refundId]);
    if (!before) throw new Error('refund not found');
    const { rows: [after] } = await client.query(
      'UPDATE refunds SET amount = $1 WHERE id = $2 RETURNING *', [amount, refundId]);
    await writeAudit(client, ctx, {
      action: 'refund.update', entity: 'refunds', entityId: refundId,
      before, after, reason,
    });
    return after;
  });
}

module.exports = { diff, auditContext, writeAudit, withTransaction, updateRefund };
```

------------------------------------------------------------------------

# 11. Audit Log Checklist

- [ ] Every money, permission, delete and export action is logged
- [ ] Reads of sensitive data are logged
- [ ] Time is `timestamptz`, set by the database
- [ ] Actor comes from the session, and a missing actor is an error
- [ ] Jobs log a service name, impersonation logs both users
- [ ] `request_id` links the audit row to the app logs
- [ ] Old and new values are stored, changed fields only
- [ ] Old value is read with `FOR UPDATE`
- [ ] Change and audit row commit in one transaction, on one connection
- [ ] App role has `INSERT` and `SELECT` only, and does not own the table
- [ ] `UPDATE`, `DELETE` and `TRUNCATE` are blocked by triggers
- [ ] Hash chain verified nightly (if you need tamper evidence)
- [ ] Latest hash copied outside the database
- [ ] Allow-list per table, no passwords, tokens or full card numbers
- [ ] Index on `(entity, entity_id, at DESC)`
- [ ] Next month's partition exists, with an alert if it does not
- [ ] Retention period written down and automated
- [ ] Someone has tested "who changed record X?" end to end

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. Why not just use application logs as the audit log?** App logs can
be sampled, dropped and rotated, and they are not in the same transaction
as the change. An audit log must have a row for every committed change,
with old and new values, and must be protected from edits.

**Q2. Should an audit failure block the user's action?** For money and
permissions, yes. Put both in one transaction, so there is never a change
without a record. For low-risk events such as profile views, you can write
through a queue and accept a small delay. Say which one you chose and why.

**Q3. Triggers or application code?** Triggers catch every write,
including manual SQL, but do not know the user unless the app passes it
with a transaction-local setting. App code knows the user, the reason and
the business action, but can be forgotten. Use triggers on critical tables
and app code for business events and reads.

**Q4. A DBA has superuser access. How do you stop them changing the
log?** You cannot stop them inside that database. You make it detectable:
chain the hashes, verify nightly, and store the latest hash in a system
they cannot write to. Without that outside copy they could rebuild the
whole chain.

**Q5. Your hash chain is limiting write throughput. What do you do?** The
chain needs one writer at a time. First shorten the lock by writing the
audit row last. Then split into one chain per tenant, or insert rows
unhashed and let one worker chain them in batches.

**Q6. The table has 400 million rows and history takes 40 seconds. Fix
it.** Check the plan for a Seq Scan. Add an index on
`(entity, entity_id, at DESC)`, built concurrently. On a partitioned table
`CREATE INDEX CONCURRENTLY` does not work on the parent, so build it on
each partition and attach it. Then partition by month and move old months
to cheap storage.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Row          at, actor, acting_as, action, entity, entity_id, old_val, new_val
Actor        req.user.id, never req.body ; jobs = service:name
Trigger ctx  set_config('app.actor', 'user:12', true)   -- true = this tx only
Old value    SELECT ... FOR UPDATE, then UPDATE ... RETURNING *
Atomic       BEGIN -> change -> audit row -> COMMIT, on ONE client
Grants       INSERT (columns) + SELECT ; app is not the owner
Block edits  BEFORE UPDATE OR DELETE (row) + BEFORE TRUNCATE (statement)
Chain        hash = sha256(prev_hash + named columns), head row locked
Verify       nightly ; empty result = intact ; compare with outside copy
Secrets      allow-list per table ; cards last 4 ; tokens never
Index        (entity, entity_id, at DESC) and (actor, at DESC)
Partitions   monthly, created ahead ; DETACH ... CONCURRENTLY to archive
```

> **Write the log with the change, take the name from the session, lock
> the table, and keep one hash where nobody on the team can reach it.**
