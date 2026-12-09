<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Authorization and Role-Based Access --- Step-by-Step Deep Dive

A practical guide to deciding what a logged-in user is allowed to do,
on every request, in a way that is easy to change, easy to audit, and
fails closed when something goes wrong.

Code samples are Node.js (Express style). SQL is Postgres syntax and
was run on Postgres. The `can()` middleware and the permission matrix
in this guide were run as Node tests before publishing.

The key principle:

> **Authentication tells you who the user is. Authorization must be
> checked on the server, for every action, on every request.**

Broken access control is number 1 on the OWASP Top 10 (2021), and
Broken Object Level Authorization is number 1 on the OWASP API Security
Top 10 (2023). Most of these bugs are not clever attacks. Someone
changes an id in a URL, or calls an endpoint the UI never showed them.

``` mermaid
flowchart LR
    R[Request] --> A{"Authenticated?"}
    A -- no --> E401["401 Unauthorized"]
    A -- yes --> P{"Has permission<br/>for this action?"}
    P -- no --> E403["403 Forbidden"]
    P -- yes --> O{"Owns or can see<br/>this object?"}
    O -- no --> E404["404 Not Found"]
    O -- yes --> H[Handler runs]
    H --> L[(Audit log)]
    E403 --> L
```

The 8 steps covered here:

``` text
1. Logged in is not allowed
2. Check ownership
3. Roles map to permissions
4. One place to decide
5. Deny by default
6. Store roles in the database
7. Audit every decision
8. Test every role
```

------------------------------------------------------------------------

# 1. Step 1 --- Logged In Is Not Allowed

Authentication (AuthN) answers "who are you?". Authorization (AuthZ)
answers "what are you allowed to do?". A valid session or JWT only
proves the first one.

## 1.1 The Wrong Way

``` js
app.delete('/orders/:id', auth, async (req, res) => {
  await Order.delete(req.params.id);
  res.sendStatus(204);
});
```

Any logged-in customer can delete any order. Hiding the Delete button
in the UI does nothing: anyone can send the request with curl or the
browser dev tools.

## 1.2 The Right Way

``` js
app.delete('/orders/:id', auth, can('order:delete'), async (req, res) => {
  await Order.delete(req.params.id);
  res.sendStatus(204);
});
```

`auth` sets `req.user`. `can()` checks the action. The handler only
runs when both pass.

## 1.3 401 vs 403 vs 404

| Status | Meaning | When to use it |
|--------|---------|----------------|
| 401 Unauthorized | We don't know who you are | Missing, expired, or invalid token |
| 403 Forbidden | We know you, and you can't do this | Missing permission for the action |
| 404 Not Found | This object doesn't exist for you | Object belongs to someone else (hide existence) |

The name "401 Unauthorized" is historical. It really means
"unauthenticated".

## 1.4 Where Checks Must Live

-   **Server side, always.** UI checks are only for user experience.
-   **Every entry point:** REST routes, GraphQL resolvers (per field
    if needed), WebSocket messages, background jobs triggered by users,
    file download links, admin tools.
-   **Every request.** Don't cache "is admin" in the client or in a
    long-lived token you can't revoke (see Step 6).

------------------------------------------------------------------------

# 2. Step 2 --- Check Ownership

Permission checks answer "can managers refund orders?". Ownership
checks answer "is this specific order yours?". You need both.

The bug when you skip ownership is called **IDOR** (Insecure Direct
Object Reference), or **BOLA** (Broken Object Level Authorization) in
the OWASP API list.

``` mermaid
sequenceDiagram
    participant A as User from Org A
    participant API
    participant DB
    A->>API: GET /invoices/1041
    API->>DB: WHERE id=1041 AND org_id=A
    DB-->>API: invoice 1041
    API-->>A: 200 OK
    A->>API: GET /invoices/1042
    API->>DB: WHERE id=1042 AND org_id=A
    DB-->>API: no rows
    API-->>A: 404 Not Found
```

## 2.1 The Wrong Way

``` js
const inv = await Invoice.findOne({ id: req.params.id });
// any id works, including other companies' invoices
```

## 2.2 The Right Way

``` js
const inv = await Invoice.findOne({
  id: req.params.id,
  org_id: req.user.orgId,   // from the verified session, never from the body
});
if (!inv) return res.sendStatus(404);
```

``` sql
SELECT * FROM invoices WHERE id = 1042 AND org_id = 1;
-- (0 rows)  -> 404
```

Put the owner in the query, not in an `if` after the fetch. A query
that can't return other people's rows can't leak them, even if a later
code change forgets the `if`.

## 2.3 Why 404 and Not 403

A 403 for `/invoices/1042` tells an attacker "this id exists, it's just
not yours". That lets them enumerate how many invoices or customers you
have. A 404 reveals nothing. Use 403 only when the user is allowed to
know the object exists (for example, a teammate's document they can
see but not edit).

## 2.4 Defence in Depth: Postgres Row-Level Security

If you want the database to enforce tenant isolation even when the app
forgets, use Row-Level Security (RLS):

``` sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;

CREATE POLICY org_isolation ON invoices
  USING (org_id = NULLIF(current_setting('app.org_id', true), '')::bigint);

-- per request, inside a transaction:
BEGIN;
SET LOCAL app.org_id = '1';
SELECT id, org_id FROM invoices;   -- only org 1's rows
COMMIT;
```

Tested behaviour:

-   With `app.org_id = '1'` the app role sees only invoice 1041.
-   With `app.org_id = '2'` it sees only 1042.
-   With no setting, the `NULLIF(..., true)` version returns 0 rows
    (fails closed). Without `NULLIF` and the `true` flag it raises an
    error instead, which also fails closed but is noisier.

Edge cases:

-   **Superusers and the table owner bypass RLS** unless you run
    `ALTER TABLE ... FORCE ROW LEVEL SECURITY`. Connect the app as a
    separate, non-owner role.
-   Use `SET LOCAL` inside a transaction. A plain `SET` on a pooled
    connection (PgBouncer, connection pools) can leak one tenant's id
    into the next request.
-   MySQL has no RLS. Use views per tenant, or enforce it in a shared
    repository layer that always adds `org_id`.

## 2.5 Ids Are Not Secrets

Random UUIDs make guessing harder, but ids leak through URLs, logs,
emails, and shared links. Treat unguessable ids as a bonus, never as the
access check.

------------------------------------------------------------------------

# 3. Step 3 --- Roles Map to Permissions

Code should ask "can this user do `order:refund`?", not "is this user
an admin or a manager?". Roles are just named bundles of permissions.

``` mermaid
flowchart LR
    U1[Riya] --> R1[manager]
    U2[Aman] --> R2[support]
    R1 --> P1["order:read"]
    R1 --> P2["order:refund"]
    R2 --> P1
    R3[admin] --> P1
    R3 --> P2
    R3 --> P3["order:delete"]
```

## 3.1 The Wrong Way

``` js
if (user.role === 'admin' || user.role === 'manager') {
  refund(order);
}
```

When you add a `support_lead` role, you have to find every place that
lists role names. Miss one and the new role is either locked out or,
worse, let in where it shouldn't be.

## 3.2 The Right Way

``` js
const ROLES = {
  admin:   ['order:read', 'order:refund', 'order:delete', 'invoice:read'],
  manager: ['order:read', 'order:refund', 'invoice:read'],
  support: ['order:read', 'invoice:read'],
};

function permsFor(user) {
  const out = new Set();
  for (const role of user?.roles ?? []) {
    for (const p of ROLES[role] ?? []) out.add(p);
  }
  return out;
}
```

Naming tip: use `resource:action` (`order:refund`, `invoice:read`).
It sorts well, reads like a sentence, and maps to audit log entries.

## 3.3 RBAC vs ABAC vs ReBAC

| Model | Decides using | Good for | Example rule |
|-------|---------------|----------|--------------|
| RBAC | Role → permissions | Most SaaS back offices | Managers can refund |
| ABAC | Attributes of user, object, context | Limits and conditions | Refund only if amount < ₹10,000 and same region |
| ReBAC | Relationships in a graph | Sharing, folders, teams | Editors of a folder can edit its files |

Most real systems are RBAC plus a few attribute checks (ownership,
amount limits). Move to ReBAC (Google Zanzibar style, OpenFGA, SpiceDB)
when you have nested sharing like Google Drive.

------------------------------------------------------------------------

# 4. Step 4 --- One Place to Decide

Every access decision should go through one function. Scattered checks
drift apart, and the one route that forgets the check is the one that
leaks.

## 4.1 The Wrong Way

``` js
// route A
if (u.role !== 'admin') return res.sendStatus(403);
// route B
if (!u.isStaff) return res.sendStatus(403);
// route C: someone forgot
```

## 4.2 The Right Way

``` js
const PERMISSIONS = new Set(['order:read', 'order:refund', 'order:delete', 'invoice:read']);

function can(perm) {
  if (!PERMISSIONS.has(perm)) {
    throw new Error(`Unknown permission: ${perm}`); // typo fails at startup
  }
  return (req, res, next) => {
    try {
      if (!req.user) return res.sendStatus(401);
      if (permsFor(req.user).has(perm)) return next();
      return res.sendStatus(403);
    } catch (err) {
      return res.sendStatus(403); // fail closed
    }
  };
}

app.post('/orders/:id/refund', auth, can('order:refund'), refundHandler);
```

Because `can('order:refnud')` throws when the route is registered, a
typo crashes the app at boot in CI instead of shipping a broken check.

## 4.3 Where the Decision Point Sits

``` mermaid
flowchart TB
    subgraph App
        R1[REST route] --> PEP["can() middleware<br/>(enforcement point)"]
        R2[GraphQL resolver] --> PEP
        R3[Job worker] --> PEP
    end
    PEP --> PDP["Policy decision<br/>(permsFor or policy engine)"]
    PDP --> DB[(roles and permissions)]
```

In policy-engine terms, the middleware is the **PEP** (Policy
Enforcement Point) and the function that decides is the **PDP**
(Policy Decision Point). Keeping them separate lets you swap the PDP
for an external engine later without touching routes.

## 4.4 Tools by Ecosystem

| Stack | Libraries |
|-------|-----------|
| Node | CASL, accesscontrol |
| Python | django-guardian, Casbin, Oso |
| Java | Spring Security (`@PreAuthorize`) |
| Go | Casbin |
| Language-agnostic engines | OPA (Rego), Cerbos, OpenFGA, SpiceDB |

------------------------------------------------------------------------

# 5. Step 5 --- Deny by Default

If no rule says yes, the answer is no. This covers unknown permissions,
unknown roles, new routes, and errors during the check.

``` mermaid
flowchart TD
    S[Check perm] --> K{"Permission<br/>known?"}
    K -- no --> D1["Fail at startup"]
    K -- yes --> L{"Lookup<br/>succeeded?"}
    L -- no --> D2["403"]
    L -- yes --> H{"In user's<br/>allow-list?"}
    H -- no --> D3["403"]
    H -- yes --> OK["next()"]
```

## 5.1 The Wrong Way

``` js
const blocked = ['user:delete'];
if (!blocked.includes(perm)) {
  next(); // typo or new action? allowed
}
```

Block-lists grow forever and fail open: anything you forgot to block is
allowed.

## 5.2 The Right Way

``` js
const allowed = permsFor(req.user);
if (allowed.has(perm)) next();
else res.sendStatus(403);
```

## 5.3 Fail-Closed Rules

| Situation | Result |
|-----------|--------|
| Unknown permission name in code | Throw at startup |
| User has an unknown role | Role grants nothing (403) |
| Role lookup throws (DB down) | 403, never `next()` |
| New route with no `can()` | Add a test that every route has a check (see Step 8) |
| Missing tenant id in RLS | 0 rows or an error |

A common JavaScript trap: `if (user.permissions[perm] !== false)`
treats `undefined` as allowed. Only an explicit `true` or set membership
should grant access.

------------------------------------------------------------------------

# 6. Step 6 --- Store Roles in the Database

Roles hard-coded in config need a deploy to change. Removing a leaver's
access should take seconds, not a release.

``` mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : "assigned in"
    ROLES ||--o{ ROLE_PERMISSIONS : grants
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : "granted by"
    ORGS ||--o{ USER_ROLES : "scoped to"
```

## 6.1 The Wrong Way

``` js
// config.js
const ADMINS = ['riya@corp.com', 'aman@corp.com'];
```

## 6.2 The Right Way

``` sql
CREATE TABLE roles (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text UNIQUE NOT NULL
);
CREATE TABLE permissions (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text UNIQUE NOT NULL            -- 'order:refund'
);
CREATE TABLE role_permissions (
  role_id bigint REFERENCES roles(id) ON DELETE CASCADE,
  permission_id bigint REFERENCES permissions(id) ON DELETE CASCADE,
  PRIMARY KEY (role_id, permission_id)
);
CREATE TABLE user_roles (
  user_id bigint REFERENCES users(id) ON DELETE CASCADE,
  role_id bigint REFERENCES roles(id) ON DELETE CASCADE,
  org_id  bigint NOT NULL REFERENCES orgs(id),   -- roles are per tenant
  PRIMARY KEY (user_id, role_id, org_id)
);
```

Load a user's permissions for one org:

``` sql
SELECT DISTINCT p.name
FROM user_roles ur
JOIN role_permissions rp USING (role_id)
JOIN permissions p ON p.id = rp.permission_id
WHERE ur.user_id = $1 AND ur.org_id = $2;
-- manager in org 1 -> order:read, order:refund
```

Revoke instantly:

``` sql
DELETE FROM user_roles ur USING roles r
WHERE ur.role_id = r.id AND r.name = 'support' AND ur.user_id = 11;
```

## 6.3 Caching Without Breaking Revocation

| Approach | Revocation delay | Notes |
|----------|------------------|-------|
| Query per request | None | Fine for most apps with the indexes above |
| Cache per request | None | Load once, reuse in that request |
| Redis cache with TTL | Up to the TTL | Delete the key when roles change |
| Permissions inside the JWT | Until the token expires | Keep access tokens short (5-15 min) |

Putting full permission lists in a JWT is the most common reason a
"revoked" user still has access an hour later.

------------------------------------------------------------------------

# 7. Step 7 --- Audit Every Decision

Log sensitive actions and denied attempts. Denials are the early
warning: one account getting 50 403s in a minute is someone probing.

## 7.1 The Wrong Way

``` js
await refund(order);
res.sendStatus(200);
// who? when? nobody knows
```

## 7.2 The Right Way

``` js
await audit.log({
  actor: req.user.id,
  action: 'order:refund',
  target: `order:${order.id}`,
  allowed: true,
  ip: req.ip,
  requestId: req.id,
});
```

``` sql
CREATE TABLE audit_log (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  at timestamptz NOT NULL DEFAULT now(),
  actor_id bigint NOT NULL,
  action text NOT NULL,
  target text,
  allowed boolean NOT NULL,
  reason text
);
REVOKE UPDATE, DELETE ON audit_log FROM PUBLIC;   -- append-only for app roles
```

Find accounts with repeated denials:

``` sql
SELECT actor_id, count(*) AS denials
FROM audit_log
WHERE NOT allowed AND at > now() - interval '10 minutes'
GROUP BY actor_id
HAVING count(*) >= 3;
```

## 7.3 What to Log and What Not To

| Log | Never log |
|-----|-----------|
| Actor (user id or API key id) | Passwords, tokens, cookies |
| Action (permission name) | Full card numbers, OTPs |
| Target (object type and id) | Full request bodies with personal data |
| Result (allowed or denied) and reason | |
| Time, IP, request id | |

For compliance (SOC 2, ISO 27001) keep audit logs in a separate store
the app cannot modify, with a retention period your policy sets.

------------------------------------------------------------------------

# 8. Step 8 --- Test Every Role

Most test suites only check that an admin can do things. The bugs live
in what a role should NOT be able to do.

``` mermaid
flowchart LR
    M["Permission matrix<br/>roles x actions"] --> T["test.each<br/>allowed AND denied"]
    T --> CI{"CI on every PR"}
    CI -- drift --> F[Build fails]
    CI -- ok --> D[Deploy]
```

## 8.1 The Wrong Way

``` js
test('admin can refund', ...);
// nobody tests that support CAN'T refund
```

## 8.2 The Right Way

``` js
test.each([
  ['admin',   'order:delete', true],
  ['manager', 'order:delete', false],
  ['manager', 'order:refund', true],
  ['support', 'order:refund', false],
  ['support', 'order:read',   true],
])('%s %s -> %s', (role, perm, ok) => {
  expect(permsFor({ roles: [role] }).has(perm)).toBe(ok);
});
```

These exact rows were run with Node's `assert` before publishing, along
with: no user → 401, unknown role → 403, typo `order:refnud` → throws at
startup, and an org 1 lookup of invoice 1042 → not found.

## 8.3 Three Kinds of Authorization Tests

| Test | Catches |
|------|---------|
| Permission matrix (unit) | Roles gaining or losing permissions |
| Two-account test (integration) | IDOR: user A requests user B's object, expect 404 |
| Route coverage | A route registered without any `can()` |

A route coverage test can walk the Express router stack and fail if a
route has `auth` but no `can()` middleware, or keep an explicit list of
public routes and fail on anything else.

------------------------------------------------------------------------

# 9. Full Request Walkthrough

``` mermaid
sequenceDiagram
    participant C as Client
    participant Auth as auth()
    participant Can as can middleware
    participant H as Handler
    participant DB
    participant Log as Audit log
    C->>Auth: POST /orders/77/refund + token
    Auth->>Auth: verify token, set req.user
    Auth->>Can: next()
    Can->>DB: load perms for user in org
    DB-->>Can: order:read, order:refund
    Can->>H: next()
    H->>DB: SELECT order WHERE id=77 AND org_id=user.org
    DB-->>H: order 77
    H->>DB: refund
    H->>Log: actor, order:refund, order:77, allowed
    H-->>C: 200 OK
```

------------------------------------------------------------------------

# 10. Authorization Checklist

-   [ ] Every route, resolver, socket message, and job checks a
    permission on the server?
-   [ ] Every object lookup is scoped by owner or tenant in the query?
-   [ ] Other tenants' objects return 404, not 403?
-   [ ] Code checks permissions, not role names?
-   [ ] One `can()` function, used everywhere?
-   [ ] Unknown permissions fail at startup; errors return 403?
-   [ ] Roles and permissions live in the database, scoped per org?
-   [ ] Revoking a role takes effect within minutes (short tokens,
    cache invalidation)?
-   [ ] Sensitive actions and denials go to an append-only audit log?
-   [ ] Permission matrix, two-account IDOR tests, and route coverage
    run in CI?

------------------------------------------------------------------------

# 11. Interview Questions

**Q1. What is the difference between authentication and
authorization?** Authentication proves who the user is (login, token).
Authorization decides what that user can do. A failed authentication is
401; a failed authorization is 403 (or 404 to hide the object).

**Q2. What is IDOR or BOLA, and how do you prevent it?** The API takes
an object id from the client and returns the object without checking
the caller may see it. Prevent it by scoping every query by owner or
tenant (`WHERE id = $1 AND org_id = $2`), optionally backed by
Row-Level Security, and test it with two accounts.

**Q3. RBAC vs ABAC vs ReBAC?** RBAC maps roles to permissions. ABAC
evaluates rules on attributes (amount, region, time). ReBAC decides from
relationships, like folder membership. Most apps use RBAC plus a few
attribute or ownership checks.

**Q4. Why check permissions instead of role names?** Roles change and
multiply. Permission checks keep the code stable: adding a role is a
data change, not a code change in 40 places.

**Q5. How do you revoke access immediately when permissions are in a
JWT?** You can't fully, until the token expires. Keep access tokens
short-lived, keep permissions in the database or a cache you can
invalidate, and use a denylist or session version for emergencies.

**Q6. What does "deny by default" mean in practice?** Allow-lists, not
block-lists. Unknown permissions, unknown roles, lookup errors, and new
routes all end in "no". Only an explicit grant allows access.

------------------------------------------------------------------------

# 12. Quick Reference

``` text
Logged in is not allowed     check the action too
Check ownership              scope the query, return 404
Roles map to permissions     code checks order:refund
One place to decide          can() middleware everywhere
Deny by default              unknown = 403, errors = 403
Store roles in the DB        revoke without a deploy
Audit every decision         who, what, target, result
Test every role              permission matrix in CI
```

> **If the server didn't check it on this request, the user is not
> authorized. Everything else is just UI.**
