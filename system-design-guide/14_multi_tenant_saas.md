<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Multi-Tenant SaaS --- Step-by-Step Deep Dive

A practical guide to serving many customer companies (tenants) from one
application and one database, without one tenant ever seeing, blocking
or slowing down another.

All SQL here is Postgres syntax and was run on Postgres 16. The app
examples are Node.js with the `pg` driver. MySQL, ORMs and other stacks
are noted where they differ. The full Postgres setup is in Section 10.

The key principle:

> **Every row, key, file and job belongs to exactly one tenant, and the
> system, not the developer's memory, makes sure it stays that way.**

``` mermaid
flowchart LR
    A["acme.yourapp.com"] --> MW["Tenant middleware<br/>resolve once"]
    G["globex.yourapp.com"] --> MW
    MW --> R["Scoped repo<br/>WHERE tenant_id"]
    R --> DB[("Postgres<br/>RLS on")]
    MW --> C["Redis<br/>t:id:..."]
    MW --> Q["Job queue<br/>tenantId in payload"]
    Q --> W["Worker<br/>withTenant"]
    W --> DB
```

The 8 steps covered here:

``` text
1. Pick your model
2. Resolve the tenant once
3. Scope every query
4. Turn on row level security
5. Make unique keys unique per tenant
6. Prefix cache keys and file paths
7. Carry the tenant into background jobs
8. Delete a tenant in one statement
```

------------------------------------------------------------------------

# 1. Step 1 --- Pick Your Model

There are three common ways to separate tenants. The choice decides
your cost, your deploy time and how hard a data leak is to cause.

## 1.1 The Wrong Way

``` text
-- 1 database per customer
-- 400 customers = 400 databases
-- every deploy runs 400 migrations
-- one failed migration = tenants on different schema versions
```

Database per tenant feels safe, but at a few hundred tenants it means
hundreds of connection pools, hundreds of backups to check, slow deploys
and no easy way to answer "how many invoices did all customers create
this month?".

## 1.2 The Right Way

Start with shared tables and a `tenant_id` column on every tenant-owned
table. Move only the tenants that need it (huge, or with a contract that
demands isolation) to their own database later.

``` sql
CREATE TABLE tenants (
  id        bigserial PRIMARY KEY,
  subdomain text UNIQUE NOT NULL
);

CREATE TABLE invoices (
  id          bigserial PRIMARY KEY,
  tenant_id   bigint NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  number      text   NOT NULL,
  total_paise bigint NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now()
);
```

## 1.3 The Three Models

``` mermaid
flowchart TB
    subgraph Pool["Pool: shared tables"]
        P1[("One DB<br/>tenant_id on every row")]
    end
    subgraph Bridge["Bridge: schema per tenant"]
        B1[("One DB")] --> S1["schema acme"]
        B1 --> S2["schema globex"]
    end
    subgraph Silo["Silo: DB per tenant"]
        D1[("acme DB")]
        D2[("globex DB")]
    end
```

| | Pool (shared tables) | Bridge (schema per tenant) | Silo (DB per tenant) |
|---|---|---|---|
| Isolation | Logical (tenant_id + RLS) | Schema + `search_path` | Physical |
| Cost per tenant | Lowest | Low | Highest |
| Migrations | Once | Once per schema | Once per database |
| Cross-tenant reports | One query | `UNION` over schemas | ETL to a warehouse |
| Noisy neighbour risk | Highest | High | Lowest |
| Leak risk if code forgets | Highest without RLS | Wrong `search_path` | Wrong connection string |
| Good up to | Millions of tenants | Hundreds to low thousands | Tens to hundreds |

Notes per database:

-   **Postgres:** every schema adds catalog entries. Thousands of
    schemas with dozens of tables each make `pg_dump`, autovacuum and
    migrations slow. Pool + RLS is the usual default.
-   **MySQL:** a "schema" is a database, so the bridge and silo models
    are close to the same thing. MySQL has no row level security, so in
    the pool model the scoped repository (Step 3) and views are your
    only guard.
-   **Hybrid** is common: pool for small tenants, silo for enterprise.
    Keep a `tenants.shard` or `tenants.db_url` column so the app knows
    where each tenant lives.

Write the decision down (an ADR) with the reason and the trigger that
would make you move a tenant to a silo, such as "over 50 GB" or
"contract requires a dedicated database".

------------------------------------------------------------------------

# 2. Step 2 --- Resolve the Tenant Once

The tenant must come from something the user cannot freely edit: the
host name they logged into, or a signed token. Never from the body or
query string.

## 2.1 The Wrong Way

``` js
app.get('/invoices', async (req, res) => {
  const t = req.query.tenantId;          // user controls this
  res.json(await listInvoices(t));       // ?tenantId=43 shows another company
});
```

This is an IDOR (insecure direct object reference): one changed number
gives a full data leak.

## 2.2 The Right Way

``` js
function resolveTenant(rootDomain) {
  return async (req, res, next) => {
    const host = req.hostname;
    if (!host.endsWith('.' + rootDomain)) return res.sendStatus(404);
    const sub = host.slice(0, -(rootDomain.length + 1));
    const tenant = await findTenantBySubdomain(sub);
    if (!tenant || tenant.status !== 'active') return res.sendStatus(404);
    // the logged-in user must belong to this tenant
    if (req.user && String(req.user.tenantId) !== String(tenant.id)) {
      return res.sendStatus(403);
    }
    req.tenant = tenant;
    tenantStore.run({ tenantId: tenant.id }, next);
  };
}
```

``` mermaid
sequenceDiagram
    participant U as Browser
    participant M as Tenant middleware
    participant T as tenants table
    participant H as Route handler
    U->>M: GET acme.yourapp.com/invoices
    M->>T: find by subdomain acme
    T-->>M: id 42, active
    M->>M: check JWT tenant claim = 42
    M->>H: req.tenant = 42
    H-->>U: only tenant 42 data
```

## 2.3 Where the Tenant Can Come From

| Source | Example | Watch out for |
|---|---|---|
| Subdomain | `acme.yourapp.com` | Reserve `www`, `api`, `admin`; lowercase before lookup |
| Custom domain | `billing.acme.com` | Verify ownership (DNS TXT) before mapping it |
| JWT claim | `"tenant_id": 42` | Must match the host, or a token from tenant A works on B |
| Path | `/t/acme/invoices` | Easy to forget in links; still check membership |
| Header | `X-Tenant-Id` | Only for internal service-to-service calls behind auth |

Edge cases:

-   **Users in several tenants** (agencies, consultants): store
    memberships in a `tenant_users` table and check the pair
    `(user_id, tenant_id)` on every request, not just "is logged in".
-   **Cache the lookup** (subdomain to id) for a minute, but clear it
    when a tenant is suspended.
-   **Return 404, not 403, for unknown hosts**, so attackers cannot
    list your customers by guessing subdomains.

------------------------------------------------------------------------

# 3. Step 3 --- Scope Every Query

If every route writes its own `WHERE tenant_id = $1`, one day someone
will forget it. Put the filter in one place that routes cannot bypass.

## 3.1 The Wrong Way

``` js
const r = await db.query(
  `SELECT sum(total_paise) FROM invoices`);   // sums every tenant
```

## 3.2 The Right Way

``` js
const invoicesRepo = (db, tenantId) => ({
  list: (limit = 20) => db.query(
    `SELECT id, number, total_paise, created_at
       FROM invoices
      WHERE tenant_id = $1
      ORDER BY created_at DESC
      LIMIT $2`, [tenantId, limit]),
  revenue: () => db.query(
    'SELECT coalesce(sum(total_paise), 0) AS total FROM invoices WHERE tenant_id = $1',
    [tenantId]),
  create: (number, totalPaise) => db.query(
    `INSERT INTO invoices (tenant_id, number, total_paise)
     VALUES ($1, $2, $3) RETURNING id`, [tenantId, number, totalPaise]),
});
```

Routes get a repo that is already bound to `req.tenant.id`. They never
see a raw `db` handle.

## 3.3 Index With tenant_id First

Almost every query filters by tenant, so `tenant_id` should lead your
indexes:

``` sql
CREATE INDEX invoices_tenant_created ON invoices (tenant_id, created_at);
```

On my test database, `EXPLAIN` for
`WHERE tenant_id = 2 ORDER BY created_at DESC LIMIT 20` used
`invoices_tenant_created`. An index on `created_at` alone would scan
every tenant's rows and throw most of them away.

## 3.4 Equivalents by Stack

| Stack | How to scope automatically |
|---|---|
| Rails | `acts_as_tenant` gem or a `default_scope` on `Current.tenant` |
| Django | `django-tenants` (schema model) or a custom manager |
| Prisma | Client extension that adds `where: { tenantId }` |
| Hibernate | `@TenantId` (Hibernate 6) or `@Filter` |
| Laravel | Global scope on a `BelongsToTenant` trait |
| EF Core | Global query filter `HasQueryFilter(e => e.TenantId == _tenantId)` |

Add a lint or code review rule: raw SQL against a tenant table needs a
second reviewer.

------------------------------------------------------------------------

# 4. Step 4 --- Turn On Row Level Security

The repo protects routes. It does not protect a one-off admin script, a
new report written in a hurry, or a bug in the ORM. Postgres row level
security (RLS) makes the database itself filter rows by tenant.

## 4.1 The Wrong Way

``` sql
-- tenant filter lives only in application code
SELECT * FROM invoices;   -- returns every tenant
```

## 4.2 The Right Way

``` sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;   -- owner obeys it too

CREATE POLICY tenant_rows ON invoices
  USING      (tenant_id = current_setting('app.tenant_id')::bigint)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::bigint);

CREATE ROLE app LOGIN;                -- not the table owner, not superuser
GRANT SELECT, INSERT, UPDATE, DELETE ON invoices TO app;
```

And in the app, per transaction:

``` js
async function withTenant(tenantId, fn) {
  if (!tenantId) throw new Error('withTenant: tenantId is required');
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    // same as SET LOCAL, but accepts a bind parameter
    await client.query("SELECT set_config('app.tenant_id', $1, true)", [String(tenantId)]);
    const result = await fn(client);
    await client.query('COMMIT');
    return result;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

``` mermaid
flowchart TD
    Q["SELECT * FROM invoices<br/>no WHERE"] --> S{"app.tenant_id set?"}
    S -- no --> E["ERROR<br/>query fails"]
    S -- yes, 42 --> P["Policy adds<br/>tenant_id = 42"]
    P --> R["Only tenant 42 rows"]
    I["INSERT tenant_id = 43"] --> C{"WITH CHECK<br/>43 = 42?"}
    C -- no --> X["ERROR<br/>violates RLS policy"]
```

## 4.3 What I Tested

On a local Postgres 16 with two tenants (acme with 2 invoices, globex
with 1), connected as the `app` role:

| Test | Result |
|---|---|
| `SELECT count(*) FROM invoices` with tenant 1 set, no `WHERE` | 2 rows, sum 3000 |
| Same query, fresh session, tenant never set | `ERROR: unrecognized configuration parameter "app.tenant_id"` |
| Same query, tenant was set earlier in the session but the transaction ended | `ERROR: invalid input syntax for type bigint: ""` |
| `INSERT ... tenant_id = 2` while tenant 1 is set | `ERROR: new row violates row-level security policy` |
| `UPDATE invoices SET tenant_id = 2` while tenant 1 is set | Same RLS error |
| After `COMMIT`, `current_setting('app.tenant_id', true)` | Empty string (the `SET LOCAL` is gone) |
| Role with `BYPASSRLS` | Sees all 3 rows |

The last two lines matter for connection pools: `SET LOCAL` (or
`set_config(..., true)`) ends with the transaction, so the next request
that borrows the same connection does not inherit the previous tenant.
A plain `SET` (session level) would leak across requests.

## 4.4 Fail Loud or Fail Empty?

The policy above errors when no tenant is set, which is what you want in
most apps: a missing tenant is a bug, and an error gets noticed. If you
prefer zero rows instead, use:

``` sql
CREATE POLICY tenant_rows ON notes
  USING (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::bigint);
```

`current_setting(name, true)` returns NULL instead of an error when the
setting was never defined, and `NULLIF(..., '')` turns the empty string
left after a finished transaction into NULL. `tenant_id = NULL` is never
true, so the query returns 0 rows. I ran this and got 0.

## 4.5 RLS Gotchas

-   **Superusers always skip RLS, and table owners skip it** unless the
    table has `FORCE ROW LEVEL SECURITY`. I checked:
    without `FORCE`, the owner saw the row with no tenant set. Run the
    app as a separate role.
-   **`USING` alone** is also used as the check for inserts and updates
    when the policy is `FOR ALL`, but writing `WITH CHECK` makes the
    intent clear.
-   **Admin access:** give support tools a separate role with
    `BYPASSRLS`, and log every query it makes.
-   **Views** run with the view owner's rights by default. On Postgres
    15+ create them `WITH (security_invoker = true)` so RLS applies to
    the caller.
-   **Performance:** the policy is added to every query as a normal
    condition, so it uses your `(tenant_id, ...)` indexes. Keep the
    policy expression simple; a subquery in a policy runs for each
    query.
-   **Audit:** this finds tables that have `tenant_id` but no RLS:

``` sql
SELECT c.relname
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public' AND c.relkind = 'r' AND NOT c.relrowsecurity
  AND EXISTS (SELECT 1 FROM pg_attribute a
              WHERE a.attrelid = c.oid AND a.attname = 'tenant_id'
                AND NOT a.attisdropped);
```

Run it in CI after migrations and fail the build if it returns rows.

------------------------------------------------------------------------

# 5. Step 5 --- Make Unique Keys Unique Per Tenant

## 5.1 The Wrong Way

``` sql
CREATE TABLE invoices (
  ...
  number text UNIQUE      -- INV-001 is taken by acme, so globex can't use it
);
```

Besides blocking the second tenant, the error itself leaks information:
"invoice number already exists" tells a user something about another
company.

## 5.2 The Right Way

``` sql
ALTER TABLE invoices
  ADD CONSTRAINT inv_no UNIQUE (tenant_id, number);
```

Tested: acme and globex both have `INV-001`. A second `INV-001` inside
globex fails with `duplicate key value violates unique constraint
"inv_no"`.

## 5.3 Keep Foreign Keys Inside the Tenant

A plain `customer_id REFERENCES customers(id)` lets an invoice in tenant
1 point at a customer in tenant 2. Put the tenant in the key:

``` sql
CREATE TABLE customers (
  tenant_id bigint NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  id        bigserial,
  name      text NOT NULL,
  PRIMARY KEY (tenant_id, id)
);

ALTER TABLE invoices ADD COLUMN customer_id bigint;
ALTER TABLE invoices
  ADD FOREIGN KEY (tenant_id, customer_id)
  REFERENCES customers (tenant_id, id);
```

Tested: inserting a tenant 1 invoice with a tenant 2 customer id fails
with `violates foreign key constraint`.

``` mermaid
erDiagram
    TENANTS ||--o{ CUSTOMERS : owns
    TENANTS ||--o{ INVOICES : owns
    CUSTOMERS ||--o{ INVOICES : billed
    TENANTS {
        bigint id PK
        text subdomain UK
    }
    CUSTOMERS {
        bigint tenant_id PK
        bigint id PK
        text name
    }
    INVOICES {
        bigint id PK
        bigint tenant_id FK
        bigint customer_id FK
        text number
        bigint total_paise
    }
```

## 5.4 Numbering Per Tenant

Users expect INV-001, INV-002 inside their own account, not global
sequence values with gaps from other tenants. A counter row per tenant
works and is safe under concurrency because the `UPDATE` locks the row:

``` sql
CREATE TABLE tenant_counters (
  tenant_id    bigint PRIMARY KEY REFERENCES tenants(id) ON DELETE CASCADE,
  next_invoice int NOT NULL DEFAULT 1
);

UPDATE tenant_counters
   SET next_invoice = next_invoice + 1
 WHERE tenant_id = 2
RETURNING 'INV-' || lpad((next_invoice - 1)::text, 3, '0') AS number;
```

I ran it twice and got `INV-001`, then `INV-002`. Do it in the same
transaction as the invoice insert. Under heavy load per tenant the row
lock serialises invoice creation for that tenant, which is usually fine
(and is what an accountant wants: no gaps).

| Key | Make it unique on |
|---|---|
| Invoice number | `(tenant_id, number)` |
| User email | `(tenant_id, lower(email))` (or global if one login spans tenants) |
| Page slug | `(tenant_id, slug)` |
| External id from an integration | `(tenant_id, provider, external_id)` |

------------------------------------------------------------------------

# 6. Step 6 --- Prefix Cache Keys and File Paths

RLS protects Postgres only. Redis, S3 and the search index know nothing
about tenants unless you tell them.

## 6.1 The Wrong Way

``` js
const key = 'dashboard:stats';
let s = await redis.get(key);   // first tenant to fill it wins
```

## 6.2 The Right Way

``` js
const cacheKey = (tenantId, ...parts) => ['t', tenantId, ...parts].join(':');
const fileKey  = (tenantId, name) => `tenants/${tenantId}/${name}`;

const key = cacheKey(req.tenant.id, 'dashboard', 'stats');  // t:42:dashboard:stats
```

Build keys only through these helpers, never by hand, so the prefix
cannot be forgotten.

``` mermaid
flowchart LR
    A["Tenant 42<br/>dashboard"] --> K1["t:42:dashboard:stats"]
    B["Tenant 43<br/>dashboard"] --> K2["t:43:dashboard:stats"]
    K1 --> R[("Redis")]
    K2 --> R
    A --> F1["s3: tenants/42/report.pdf"]
    B --> F2["s3: tenants/43/report.pdf"]
```

## 6.3 Clearing One Tenant

``` js
async function flushTenantCache(redis, tenantId) {
  let cursor = '0';
  do {
    const [next, keys] = await redis.scan(cursor, 'MATCH', `t:${tenantId}:*`, 'COUNT', 500);
    if (keys.length) await redis.unlink(...keys);
    cursor = next;
  } while (cursor !== '0');
}
```

Use `SCAN`, never `KEYS`, on a live Redis: `KEYS` blocks the server
while it walks every key.

## 6.4 Other Shared Stores

| Store | Isolation |
|---|---|
| Redis | `t:{id}:` prefix; Redis Cluster hash tag `t:{42}:...` keeps one tenant on one slot |
| S3 / GCS | `tenants/{id}/` prefix; signed URLs generated only after a tenant check |
| Elasticsearch / OpenSearch | `tenant_id` field + filter on every query, or filtered alias per tenant |
| Postgres full-text | Same table, same RLS |
| Logs | `tenant_id` field on every line (Step 7) |
| Rate limits | Key by `tenant:{id}` so one tenant cannot use everyone's quota |

------------------------------------------------------------------------

# 7. Step 7 --- Carry the Tenant Into Background Jobs

A worker has no request, no host name and no JWT. If the job does not
carry the tenant, the worker runs without one.

## 7.1 The Wrong Way

``` js
queue.add('report', { reportId });
// worker connects as a superuser: no tenant, no RLS, sees everyone
```

## 7.2 The Right Way

``` js
async function enqueueReport(queue, tenantId, reportId) {
  await queue.add('report', { tenantId, reportId });
}

async function reportWorker(job) {
  const { tenantId, reportId } = job.data;
  if (!tenantId) throw new Error('job has no tenantId');
  return withTenant(tenantId, (db) => buildReport(db, tenantId, reportId));
}
```

``` mermaid
sequenceDiagram
    participant API as API request
    participant Q as Queue
    participant W as Worker
    participant DB as Postgres
    API->>Q: add report, tenantId 42
    Q->>W: job data tenantId 42
    W->>W: no tenantId? fail the job
    W->>DB: BEGIN, set app.tenant_id = 42
    W->>DB: SELECT ... RLS applies
    W->>DB: COMMIT
```

## 7.3 Jobs That Cover All Tenants

Nightly jobs should loop tenant by tenant, each in its own
`withTenant`, rather than run one query across all tenants:

``` js
async function nightlyForAllTenants() {
  const { rows } = await pool.query("SELECT id FROM tenants WHERE status = 'active'");
  for (const t of rows) {
    await withTenant(t.id, (db) => buildReport(db, t.id, 'nightly'));
  }
}
```

One tenant's failure then stops only that tenant's report, and each
tenant's data stays behind its own RLS context.

## 7.4 Tenant in Every Log Line

Node's `AsyncLocalStorage` carries the tenant through `await` calls
without passing it to every function:

``` js
const { AsyncLocalStorage } = require('node:async_hooks');
const tenantStore = new AsyncLocalStorage();

function log(level, msg, fields = {}) {
  const ctx = tenantStore.getStore() || {};
  console.log(JSON.stringify({ level, msg, tenant_id: ctx.tenantId, ...fields }));
}
```

Python has `contextvars`, Java has `ThreadLocal` (or `ScopedValue` in
newer versions), Go passes `context.Context`.

------------------------------------------------------------------------

# 8. Step 8 --- Delete a Tenant in One Statement

Customers leave, and many ask for their data to be deleted. Deleting by
hand table by table always misses the table added last month.

## 8.1 The Wrong Way

``` sql
DELETE FROM users    WHERE tenant_id = 42;
DELETE FROM invoices WHERE tenant_id = 42;
-- forgot 7 other tables
```

## 8.2 The Right Way

``` sql
tenant_id bigint NOT NULL REFERENCES tenants(id) ON DELETE CASCADE
-- on every tenant-owned table, then:
DELETE FROM tenants WHERE id = 42;
```

Tested: deleting tenant 1 removed its 2 invoices and its customer; tenant
2's rows stayed.

``` mermaid
flowchart TD
    E["Export tenant data<br/>for the customer"] --> S["Mark tenant deleting<br/>block logins"]
    S --> D["DELETE FROM tenants<br/>WHERE id = 42"]
    D --> C["CASCADE removes<br/>every child row"]
    S --> F["Delete s3 prefix<br/>tenants/42/"]
    S --> K["Flush Redis<br/>t:42:*"]
    C --> V["Verify: count rows = 0"]
    F --> V
    K --> V
```

## 8.3 Edge Cases

-   **Big tenants:** one cascading delete of millions of rows is one
    long transaction with heavy WAL. Delete large child tables in
    batches first (`DELETE ... WHERE ctid IN (SELECT ctid ... LIMIT
    5000)`), then the tenant row.
-   **Index the FK column.** Postgres does not index foreign keys
    automatically. Without an index on `tenant_id`, each cascade scans
    the whole child table. MySQL InnoDB creates the index for you.
-   **Backups still contain the data.** State your backup retention in
    the contract (e.g. "removed from backups within 35 days").
-   **Soft delete first:** many apps mark `tenants.deleted_at`, wait a
    grace period (30 days), then hard delete.
-   **Find tables that would be missed:**

``` sql
SELECT c.relname
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public' AND c.relkind = 'r'
  AND EXISTS (SELECT 1 FROM pg_attribute a
              WHERE a.attrelid = c.oid AND a.attname = 'tenant_id'
                AND NOT a.attisdropped)
  AND NOT EXISTS (SELECT 1 FROM pg_constraint k
                  WHERE k.conrelid = c.oid AND k.contype = 'f'
                    AND k.confrelid = 'tenants'::regclass);
```

I ran this with a test table that had `tenant_id` but no foreign key,
and it was the one row returned.

------------------------------------------------------------------------

# 9. Common Multi-Tenant Bugs and Their Fix

| Symptom | Cause | Fix |
|---|---|---|
| Customer sees another company's data | Missing `WHERE tenant_id` | Scoped repo + RLS |
| Wrong tenant's data, only sometimes | Session-level `SET` on a pooled connection | `SET LOCAL` / `set_config(..., true)` in a transaction |
| RLS "does nothing" | App connects as table owner or superuser | Separate `app` role, `FORCE ROW LEVEL SECURITY` |
| "Number already exists" for a new customer | Global `UNIQUE` | `UNIQUE (tenant_id, ...)` |
| Dashboard shows someone else's numbers | Cache key without tenant | `t:{id}:` prefix via helper |
| Nightly email has every customer's data | Job without tenant context | `tenantId` in payload, `withTenant` in worker |
| One tenant slows everyone | Noisy neighbour | Per-tenant rate limits, move to silo |
| Deleted customer's rows found later | Manual delete per table | `ON DELETE CASCADE` + audit query |

------------------------------------------------------------------------

# 10. The Full Postgres Setup

Everything above in one script. I ran it on Postgres 16 before
publishing this guide.

``` sql
CREATE TABLE tenants (
  id        bigserial PRIMARY KEY,
  subdomain text UNIQUE NOT NULL
);

CREATE TABLE customers (
  tenant_id bigint NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  id        bigserial,
  name      text NOT NULL,
  PRIMARY KEY (tenant_id, id)
);

CREATE TABLE invoices (
  id          bigserial PRIMARY KEY,
  tenant_id   bigint NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  customer_id bigint,
  number      text   NOT NULL,
  total_paise bigint NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT inv_no UNIQUE (tenant_id, number),
  FOREIGN KEY (tenant_id, customer_id) REFERENCES customers (tenant_id, id)
);
CREATE INDEX invoices_tenant_created ON invoices (tenant_id, created_at);

CREATE TABLE tenant_counters (
  tenant_id    bigint PRIMARY KEY REFERENCES tenants(id) ON DELETE CASCADE,
  next_invoice int NOT NULL DEFAULT 1
);

ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_rows ON invoices
  USING      (tenant_id = current_setting('app.tenant_id')::bigint)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::bigint);
-- repeat ENABLE / FORCE / POLICY for customers and every tenant table

CREATE ROLE app LOGIN;
CREATE ROLE support_admin LOGIN BYPASSRLS;
GRANT SELECT, INSERT, UPDATE, DELETE ON invoices, customers, tenants TO app, support_admin;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO app, support_admin;

-- per request / job, as role app:
BEGIN;
SELECT set_config('app.tenant_id', '42', true);   -- or SET LOCAL app.tenant_id = '42';
SELECT * FROM invoices;                           -- only tenant 42
COMMIT;
```

The Node.js helpers from this guide (`resolveTenant`, `withTenant`,
`invoicesRepo`, `cacheKey`, `flushTenantCache`, the worker and the
logger) pass `node --check`. They need `pg` and your queue and Redis
clients to run.

------------------------------------------------------------------------

# 11. Multi-Tenant Checklist

-   [ ] The tenancy model (pool, bridge, silo) is written down with the
    trigger for moving a tenant to a silo.
-   [ ] Every tenant-owned table has `tenant_id bigint NOT NULL`.
-   [ ] The tenant comes from host or signed token, never body or query.
-   [ ] The user's membership in that tenant is checked on every request.
-   [ ] Routes only get repos bound to the tenant, no raw DB handle.
-   [ ] Indexes start with `tenant_id`.
-   [ ] RLS is enabled and forced on every tenant table; CI fails if one
    is missing.
-   [ ] The app connects as a non-owner role; admin uses a logged
    `BYPASSRLS` role.
-   [ ] Tenant is set with `SET LOCAL` / `set_config(..., true)` inside a
    transaction.
-   [ ] Unique keys and foreign keys include `tenant_id`.
-   [ ] Every cache key, file path and search query includes the tenant.
-   [ ] Every job payload carries `tenantId`; workers refuse jobs without
    it.
-   [ ] Every log line has `tenant_id`.
-   [ ] Every tenant table cascades from `tenants`; offboarding also
    clears files and cache.
-   [ ] Rate limits are per tenant.

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. Shared database, schema per tenant or database per tenant?**
Start with shared tables and `tenant_id` for cost and simple
operations, add RLS for safety, and move only large or regulated
tenants to their own database. Schema per tenant sits in between but
gets slow to migrate and back up past a few thousand schemas.

**Q2. How do you stop a developer from forgetting `WHERE tenant_id`?**
Two layers. In code, a scoped repository or ORM default scope so routes
never write the filter. In the database, row level security, so even a
raw query only returns the current tenant's rows, and returns an error
if no tenant is set.

**Q3. Why `SET LOCAL` instead of `SET` for the tenant?** Connections are
pooled. `SET` lasts for the whole session, so the next request on that
connection could run as the previous tenant. `SET LOCAL` ends with the
transaction. `set_config('app.tenant_id', $1, true)` is the same thing
but can take a bind parameter.

**Q4. A customer says invoice number INV-001 is "already taken". What
is wrong?** The unique constraint is global. Make it `UNIQUE
(tenant_id, number)`, and generate numbers from a per-tenant counter.

**Q5. How do you handle a noisy neighbour?** Measure per tenant first
(`tenant_id` on metrics with a bounded label, or in logs). Then rate
limit per tenant, give heavy jobs their own queue, and if one tenant is
consistently large, move it to its own database or shard using a
`tenants.db_url` lookup.

**Q6. How do you delete all of a tenant's data?** `ON DELETE CASCADE`
from every tenant table to `tenants`, plus deleting their file prefix,
cache keys and search documents. Export first, soft delete with a grace
period, batch large tables, verify the counts are zero, and state how
long backups keep the data.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Pick your model        shared tables + tenant_id; silo only big tenants
Resolve once           subdomain or JWT claim, in middleware, check membership
Scope every query      tenant-bound repo, indexes start with tenant_id
Turn on RLS            ENABLE + FORCE, policy on app.tenant_id, non-owner role
Set the tenant         BEGIN; set_config('app.tenant_id', $1, true); ... COMMIT
Unique per tenant      UNIQUE (tenant_id, number), FK (tenant_id, customer_id)
Prefix everything      t:{id}:...  tenants/{id}/...  tenant_id in search
Jobs                   tenantId in payload, withTenant in the worker
Delete a tenant        ON DELETE CASCADE + files + cache, verify zero
```

> **Multi-tenancy is safe when forgetting the tenant is impossible, not
> when everyone promises to remember it.**
