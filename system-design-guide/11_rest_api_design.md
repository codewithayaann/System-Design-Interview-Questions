<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# REST API Design --- Step-by-Step Deep Dive

A practical checklist for designing an HTTP API that clients can rely
on: predictable URLs, honest status codes, one error format, safe input
handling, responses that never leak secrets, and a contract that does
not break old apps.

Code samples are Node (Express style). Section 12 has a complete,
dependency-free Node server that puts all 8 rules together. It was run
on Node 24 and every response shown under it was captured with `curl`.
Python, Java and Go notes are added where the tooling differs.

The key principle:

> **An API is a contract. Clients you cannot update are reading every
> URL, status code and field name you ship.**

A web app updates on refresh. A mobile app on someone's phone may run
the same build for months. Partner integrations may never update. Every
rule below protects those clients.

``` mermaid
flowchart LR
    W[Web app<br/>updates daily] --> API[Your REST API]
    M[Mobile app<br/>old builds for months] --> API
    P[Partner scripts<br/>never update] --> API
    API --> DB[(Database)]
```

The 8 steps covered here:

``` text
1. Use nouns, not verbs
2. Return the right status code
3. One error format
4. Filter and sort with query params
5. Validate every input
6. Never leak DB rows
7. Version from day 1
8. Spec it in OpenAPI
```

------------------------------------------------------------------------

# 1. Why REST APIs Go Wrong

Most API pain comes from three things:

-   **Inconsistency:** every route invents its own URL style, error
    shape and pagination, so every client needs special cases.
-   **Leaky internals:** the API mirrors the database, so a schema
    change becomes a breaking API change, and private columns go out
    by accident.
-   **No contract:** fields are documented in chat messages, so
    frontend, mobile and backend each build against a different idea
    of the API.

A useful first question for every endpoint:

> **If I change this later, which clients break, and can I update
> them?**

## 1.1 Anatomy of a Request

``` mermaid
flowchart LR
    A["Method<br/>GET / POST / PATCH / DELETE"] --> B["URL<br/>/v1/orders/9"]
    B --> C["Query<br/>?status=paid&sort=-created_at"]
    C --> D["Body<br/>JSON input"]
    D --> E["Status code<br/>201 / 404 / 422"]
    E --> F["Response body<br/>public fields only"]
```

Each part has one job. The method says what to do, the URL says which
thing, the query narrows a list, the body carries input, the status
code says what happened, and the response body carries the result.

------------------------------------------------------------------------

# 2. Step 1 --- Use Nouns, Not Verbs

URLs name **resources**. HTTP methods are the verbs.

## 2.1 The Wrong Way

``` text
POST /getUser?id=42
POST /createOrder
POST /deleteOrder?id=9
POST /fetchUser
POST /loadUser
```

Problems:

-   Every action becomes a new URL, so the API surface grows without
    limit and nobody knows which of `/getUser`, `/fetchUser` and
    `/loadUser` is safe to delete.
-   Everything is `POST`, so caches, proxies, browsers and retry logic
    must treat every call as unsafe. A `GET` can be cached and retried.
    A `POST` cannot, by default.
-   Logs and metrics cannot group by resource.

## 2.2 The Right Way

``` text
GET    /users/42            read one user
GET    /orders              list orders
POST   /orders              create an order
PATCH  /orders/9            change some fields of order 9
PUT    /orders/9            replace order 9 completely
DELETE /orders/9            delete order 9
GET    /users/42/orders     orders that belong to user 42
```

Rules:

-   **Plural nouns** for collections: `/orders`, not `/order`.
-   **IDs in the path** for one item: `/orders/9`.
-   **Nest one level** at most: `/users/42/orders` is fine,
    `/users/42/orders/9/items/3/notes` is not. Once an item has its own
    ID, give it a top-level route: `/order-items/3`.
-   Use **kebab-case** in paths and one case style (`snake_case` or
    `camelCase`) in JSON. Do not mix.

## 2.3 Method Semantics

| Method | Safe (no change)? | Idempotent (repeat = same result)? | Typical success |
|---|---|---|---|
| `GET` | Yes | Yes | 200 |
| `HEAD` | Yes | Yes | 200 |
| `POST` | No | **No** | 201 / 202 |
| `PUT` | No | Yes | 200 / 204 |
| `PATCH` | No | Not guaranteed | 200 / 204 |
| `DELETE` | No | Yes | 204 |

Idempotent matters for retries. If a phone loses signal during
`DELETE /orders/9`, the app can safely send it again. If it loses
signal during `POST /orders`, a blind retry may create two orders. The
standard fix is an `Idempotency-Key` header that the server stores with
the result:

``` mermaid
sequenceDiagram
    participant App
    participant API
    participant Store as Idempotency store
    App->>API: POST /orders<br/>Idempotency-Key: k-123
    API->>Store: k-123 seen?
    Store-->>API: no
    API->>API: create order 9
    API->>Store: save k-123 -> 201, order 9
    API--xApp: response lost (network drop)
    App->>API: POST /orders (retry)<br/>Idempotency-Key: k-123
    API->>Store: k-123 seen?
    Store-->>API: yes: 201, order 9
    API-->>App: 201, order 9 (no second order)
```

## 2.4 What About Actions That Are Not CRUD?

Some operations really are actions: cancel an order, resend an email,
refund a payment. Two clean options:

``` text
# Option A: model the result as a resource
POST /orders/9/cancellation
POST /payments/77/refunds

# Option B: a sub-resource action (common, also fine)
POST /orders/9/cancel
```

Pick one style for the whole API. What you should avoid is
`POST /cancelOrder?id=9`, which hides the resource.

------------------------------------------------------------------------

# 3. Step 2 --- Return the Right Status Code

The status code is the first thing a client, a retry library, a load
balancer and your monitoring read. If it lies, all of them are wrong.

## 3.1 The Wrong Way

``` js
app.get('/orders/:id', async (req, res) => {
  const order = await db.orders.find(req.params.id);
  if (!order) {
    return res.status(200).json({ error: 'Order not found' });
  }
  res.json(order);
});
```

The client sees 200 and shows "Order placed". Dashboards show 0% error
rate. Retry logic never fires on a real outage, because outages also
come back as 200.

## 3.2 The Right Way

``` js
app.post('/orders', async (req, res) => {
  const order = await createOrder(req.body);
  res.status(201).location(`/v1/orders/${order.id}`).json(toOrderDto(order));
});

app.get('/orders/:id', async (req, res) => {
  const order = await db.orders.find(req.params.id);
  if (!order) return sendProblem(res, 404, 'NOT_FOUND', 'Order not found');
  res.json(toOrderDto(order));
});

app.delete('/orders/:id', async (req, res) => {
  await db.orders.delete(req.params.id);
  res.status(204).end();
});
```

## 3.3 Choosing the Code

``` mermaid
flowchart TD
    S[Request handled] --> Q1{Did it work?}
    Q1 -- yes --> Q2{Created something?}
    Q2 -- yes --> C201[201 Created<br/>+ Location header]
    Q2 -- no --> Q3{Body to return?}
    Q3 -- yes --> C200[200 OK]
    Q3 -- no --> C204[204 No Content]
    Q1 -- "no, client's fault" --> Q4{Why?}
    Q4 -- not logged in --> C401[401]
    Q4 -- not allowed --> C403[403]
    Q4 -- does not exist --> C404[404]
    Q4 -- state clash --> C409[409]
    Q4 -- "bad fields" --> C422[422]
    Q4 -- too many calls --> C429[429]
    Q1 -- "no, our fault" --> Q5{Temporary?}
    Q5 -- yes --> C503[503 + Retry-After]
    Q5 -- no --> C500[500]
```

| Code | Meaning | Use it when |
|---|---|---|
| 200 | OK | Read or update succeeded and you return a body |
| 201 | Created | `POST` created a resource. Add a `Location` header |
| 202 | Accepted | Work is queued, not done yet |
| 204 | No Content | Success with no body (`DELETE`, some `PUT`) |
| 400 | Bad Request | The request cannot be parsed (broken JSON) |
| 401 | Unauthorized | No valid credentials. Really means "unauthenticated" |
| 403 | Forbidden | Logged in, but not allowed |
| 404 | Not Found | No such resource, or you hide that it exists |
| 409 | Conflict | State clash: duplicate email, stale version |
| 412 | Precondition Failed | `If-Match` ETag did not match |
| 422 | Unprocessable Content | JSON is valid but fields fail validation |
| 429 | Too Many Requests | Rate limited. Add `Retry-After` |
| 500 | Internal Server Error | Bug on your side |
| 503 | Service Unavailable | Overloaded or in maintenance. Add `Retry-After` |

Edge cases:

-   **400 vs 422.** Many teams use 400 for everything. That works, but
    keeping 400 for "cannot parse" and 422 for "parsed, but invalid"
    lets clients tell a broken client build from a user typo.
-   **403 vs 404.** If a user asks for another tenant's
    `/invoices/1042`, returning 404 hides that the invoice exists. Use
    404 when the existence itself is private.
-   **Retries.** Clients and gateways usually retry 429, 502, 503 and
    504, never 4xx in general. That only works if you return the
    right code.

------------------------------------------------------------------------

# 4. Step 3 --- One Error Format

## 4.1 The Wrong Way

``` js
res.send('oops');
res.json({ msg: 'bad id' });
res.json({ error: { code: 7 } });
```

Three shapes means three parsers in every client, and one more crash
whenever a new route invents a fourth.

## 4.2 The Right Way: Problem Details (RFC 9457)

RFC 9457 (which replaced RFC 7807) defines `application/problem+json`.
Use it, and add your own stable `code` field:

``` json
{
  "type": "https://api.example.com/problems/out-of-stock",
  "title": "Item out of stock",
  "status": 409,
  "detail": "SKU 42 has 0 left",
  "instance": "/v1/orders",
  "code": "OUT_OF_STOCK",
  "errors": []
}
```

| Field | For | Rule |
|---|---|---|
| `status` | Everyone | Same as the HTTP status |
| `code` | Machines | Stable, UPPER_SNAKE, never reworded. Clients `switch` on it |
| `title` | Humans | Short, same for every instance of this error |
| `detail` | Humans | Specific to this request. Never parse it |
| `type` | Docs | A URL that explains the error |
| `errors` | Forms | Per-field list for validation failures |

## 4.3 One Function, One Handler

``` js
function sendProblem(res, status, code, title, extra = {}) {
  res.status(status)
    .type('application/problem+json')
    .json({ status, code, title, ...extra });
}

// Express error middleware: the last app.use()
app.use((err, req, res, next) => {
  if (err.expose) {
    return sendProblem(res, err.status, err.code, err.message);
  }
  req.log.error(err);                       // full error in logs
  sendProblem(res, 500, 'INTERNAL', 'Something went wrong');  // nothing internal to the client
});
```

Rules:

-   Never send stack traces, SQL or file paths to the client. Log them
    with a request ID and return the request ID instead.
-   404 for unknown routes and 405 for wrong methods should use the
    same shape. Framework defaults are often HTML.

``` mermaid
flowchart LR
    R1[Route A] --> E[One error handler]
    R2[Route B] --> E
    R3[Validation] --> E
    R4[Unknown route] --> E
    R5[Crash] --> E
    E --> P["application/problem+json<br/>status, code, title, detail"]
```

| Stack | Built-in support |
|---|---|
| Spring Boot 3 | `ProblemDetail`, `spring.mvc.problemdetails.enabled=true` |
| ASP.NET Core | `Results.Problem()`, `AddProblemDetails()` |
| FastAPI | Custom `exception_handler` returning problem JSON |
| Express / Fastify | Your own middleware (above) |

------------------------------------------------------------------------

# 5. Step 4 --- Filter and Sort With Query Params

## 5.1 The Wrong Way

``` text
GET /ordersByStatusPaid
GET /ordersSortedByDate
GET /paidOrdersSortedByDate
```

Every new screen asks for a new route, each one tested and documented
separately.

## 5.2 The Right Way

``` text
GET /orders?status=paid
GET /orders?sort=-created_at
GET /orders?status=paid&sort=-created_at&limit=20
GET /orders?fields=id,total
```

## 5.3 Whitelist Every Field

Query params come from the user. Never paste them into SQL.

``` js
const FILTERS = ['status', 'customer_id'];
const SORTS = { created_at: 'created_at', total: 'total_paise' };

function parseListQuery(q) {
  const where = {};
  for (const f of FILTERS) if (q[f] !== undefined) where[f] = String(q[f]);

  const raw = String(q.sort || '-created_at');
  const desc = raw.startsWith('-');
  const key = desc ? raw.slice(1) : raw;
  if (!SORTS[key]) {
    const e = new Error(`Cannot sort by "${key}"`);
    Object.assign(e, { status: 400, code: 'BAD_SORT', expose: true });
    throw e;
  }

  const limit = Math.min(Math.max(parseInt(q.limit, 10) || 20, 1), 100);
  return { where, orderBy: SORTS[key], dir: desc ? 'DESC' : 'ASC', limit };
}
```

Why a whitelist and not "any column":

-   **SQL injection:** a column name cannot be a bind parameter, so a
    raw `?sort=` value would be concatenated into SQL.
-   **Performance:** sorting or filtering on an unindexed column scans
    the whole table. Allow only fields that have an index.
-   **Privacy:** `?sort=password_hash` leaks information through the
    order of results even if the field is never returned.

## 5.4 Paginate Every List

Every list endpoint needs a limit from day one, because "it is only 50
rows" turns into 5 million.

| Style | Request | Good for | Problem |
|---|---|---|---|
| Offset | `?limit=20&offset=40` | Small lists, page numbers | Slow deep pages, rows shift when new rows arrive |
| Cursor | `?limit=20&after=eyJpZCI6OTB9` | Feeds, large tables | No "jump to page 37" |

``` mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as DB
    C->>A: GET /orders?limit=2
    A->>D: ... ORDER BY created_at DESC, id DESC LIMIT 3
    D-->>A: 3 rows (1 extra = there is a next page)
    A-->>C: 2 orders + next_cursor (last created_at, id)
    C->>A: GET /orders?limit=2&after=cursor
    A->>D: WHERE (created_at, id) < (cursor values) ... LIMIT 3
    D-->>A: next rows
    A-->>C: 2 orders + next_cursor
```

The cursor query in Postgres, using a row comparison that an index on
`(created_at DESC, id DESC)` can serve:

``` sql
SELECT id, status, total_paise, created_at
FROM orders
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 21;
```

On Postgres 16 with 200,000 rows, `EXPLAIN` shows this as a plain
`Index Scan using orders_cursor` with the row comparison as the index
condition, so page 5,000 is as fast as page 1.

Fetch `limit + 1` rows. If you get the extra one, there is a next
page. Always include a unique column (`id`) in the sort, or rows with
the same `created_at` can be skipped or repeated between pages. MySQL
8 supports the same row comparison syntax.

------------------------------------------------------------------------

# 6. Step 5 --- Validate Every Input

## 6.1 The Wrong Way: Mass Assignment

``` js
app.post('/users', async (req, res) => {
  await db.users.insert(req.body);
});
// body: { "name": "Ravi", "email": "r@x.com", "role": "admin" }
```

The client chooses which columns get written. `role`, `is_verified`,
`balance`, `org_id`: anything in the table can be set from outside.
OWASP calls this mass assignment, and it is part of
"Broken Object Property Level Authorization" in the OWASP API Top 10
(2023).

## 6.2 The Right Way: Pick, Check, Then Save

``` js
const { z } = require('zod');

const CreateUser = z.object({
  name: z.string().trim().min(1).max(80),
  email: z.string().trim().toLowerCase().email(),
});
// z.object() strips unknown keys by default, so "role" is dropped.

app.post('/v1/users', async (req, res) => {
  const parsed = CreateUser.safeParse(req.body);
  if (!parsed.success) {
    return sendProblem(res, 422, 'VALIDATION_FAILED', 'Invalid input', {
      errors: parsed.error.issues.map(i => ({
        field: i.path.join('.'), message: i.message,
      })),
    });
  }
  const user = await db.users.insert(parsed.data);
  res.status(201).json(toUserDto(user));
});
```

Use `.strict()` instead if you want unknown fields to be an error
rather than silently dropped. Silent dropping is friendlier for old
clients. Strict is better for catching client bugs. Pick one per API.

## 6.3 Where Validation Sits

``` mermaid
flowchart LR
    B[Raw body] --> P{Parses as JSON?}
    P -- no --> E400[400 BAD_JSON]
    P -- yes --> S{Matches schema?<br/>known fields, types, formats}
    S -- no --> E422[422 + per-field errors]
    S -- yes --> R{Business rules?<br/>stock, unique email}
    R -- no --> E409[409 CONFLICT]
    R -- yes --> DB[(Insert only picked fields)]
```

Checklist for every input:

-   [ ] Only known fields are read. Unknown fields are dropped or
    rejected.
-   [ ] Types are checked (`"5"` is not `5`).
-   [ ] Strings have a max length. Arrays have a max size.
-   [ ] Numbers have ranges. Money is an integer in the smallest unit
    (paise, cents).
-   [ ] Enums are checked against a list.
-   [ ] IDs in the body are checked for ownership, not just format.
-   [ ] The request body has a size limit (`express.json({ limit: '100kb' })`).
-   [ ] Database constraints back it up (`NOT NULL`, `UNIQUE`, `CHECK`),
    because scripts and other services do not go through your
    validator.

| Stack | Validator |
|---|---|
| Node | zod, joi, ajv (JSON Schema) |
| Python | pydantic (FastAPI uses it built in) |
| Java | Jakarta Bean Validation (`@Valid`, `@Email`, `@Size`) |
| Go | go-playground/validator |

------------------------------------------------------------------------

# 7. Step 6 --- Never Leak DB Rows

## 7.1 The Wrong Way

``` js
const user = await db.users.find(id);
res.json(user);
// { id, name, email, password_hash, otp, is_admin, deleted_at, ... }
```

Two problems:

-   **Secrets leave the server.** Every client, every browser
    extension and every scraper now has `password_hash`.
-   **The DB is now the API.** Rename a column and every client breaks.
    Add a sensitive column next month and it is public by default.

## 7.2 The Right Way: An Explicit Mapper

``` js
function toUserDto(u) {
  return {
    id: u.public_id,          // not the internal serial id
    name: u.name,
    avatar_url: u.avatar_url,
    created_at: u.created_at.toISOString(),
  };
}

app.get('/v1/users/:id', async (req, res) => {
  const u = await db.users.findByPublicId(req.params.id);
  if (!u) return sendProblem(res, 404, 'NOT_FOUND', 'User not found');
  res.json(toUserDto(u));
});
```

An **allow-list** (name the fields you send) is safe by default. A
**deny-list** (`delete user.password_hash`) leaks every new column you
forget to add to it.

``` mermaid
flowchart LR
    DB["DB row<br/>id, name, email,<br/>password_hash, otp,<br/>is_admin, deleted_at"] --> M["toUserDto()<br/>allow-list"]
    M --> R["Response<br/>id, name,<br/>avatar_url, created_at"]
```

Also:

-   Select only the columns you need (`SELECT id, name ...`) so secrets
    never reach the app process for a public route.
-   Use different DTOs for different audiences: `toPublicUser`,
    `toSelfUser` (adds email), `toAdminUser`.
-   Format consistently: ISO 8601 UTC times, money as integer minor
    units plus a currency, IDs as strings.
-   Sequential IDs leak business volume (order 10432 tomorrow means
    you got 50 orders today). A public UUID or random ID avoids that.

| Stack | Response shaping |
|---|---|
| Node | Mapper functions, class-transformer `@Expose` |
| Django | DRF serializers with explicit `fields` |
| Spring | DTO records, never return `@Entity` directly |
| Go | Separate response structs with `json` tags |

------------------------------------------------------------------------

# 8. Step 7 --- Version From Day 1

## 8.1 The Wrong Way

``` text
// Monday deploy
{ "amount": 49900 }
// old app still reads "total" -> shows "Rs undefined"
```

You can redeploy a server in minutes. You cannot redeploy the app on a
million phones.

## 8.2 The Right Way

``` text
GET /v1/orders/9   { "total": 499 }
GET /v2/orders/9   { "amount": 49900, "currency": "INR" }
```

What counts as breaking:

| Change | Breaking? |
|---|---|
| Add an optional response field | No (if clients ignore unknown fields) |
| Add an optional request field | No |
| Add a new endpoint | No |
| Rename or remove a field | **Yes** |
| Change a field's type or unit (rupees to paise) | **Yes** |
| Make an optional request field required | **Yes** |
| Add a new enum value clients must handle | Often, yes |
| Change a status code or error `code` | **Yes** |

## 8.3 Versioning Styles

| Style | Example | Pros | Cons |
|---|---|---|---|
| URL path | `/v1/orders` | Visible, easy to route and cache, easy in logs | URL changes per version |
| Header | `Accept-Version: 2` | Clean URLs | Hidden, easy to forget, harder caching |
| Media type | `Accept: application/vnd.acme.v2+json` | Very RESTful | Hardest for clients |
| Date-based | `Stripe-Version: 2024-06-20` | Small, frequent changes | Needs a strong platform team |

Most teams should start with the URL path. It is the easiest to see
and debug.

## 8.4 Lifecycle of a Version

``` mermaid
stateDiagram-v2
    [*] --> Active: v1 launched
    Active --> Deprecated: v2 launched, Deprecation + Sunset headers
    Deprecated --> Sunset: traffic near zero and date passed
    Sunset --> [*]: v1 returns 410 Gone
```

The `Sunset` header is defined in RFC 8594. The `Deprecation` header is
RFC 9745. Send both on every v1 response once v2 exists, and track v1
traffic per client so you know who to contact before the date.

``` http
HTTP/1.1 200 OK
Deprecation: @1767225600
Sunset: Wed, 30 Jun 2027 23:59:59 GMT
Link: </v2/orders/9>; rel="successor-version"
```

Rules:

-   Add fields, never rename. If you must rename, add the new name,
    keep sending the old one, and remove it only in the next major
    version.
-   Make clients ignore unknown fields (the default in JS, needs
    `@JsonIgnoreProperties(ignoreUnknown = true)` or
    `FAIL_ON_UNKNOWN_PROPERTIES=false` with Jackson).
-   Keep v1 and v2 on the same service and database where you can, with
    two mappers, so you do not maintain two codebases.

------------------------------------------------------------------------

# 9. Step 8 --- Spec It in OpenAPI

## 9.1 The Wrong Way

``` text
// docs: ask Rahul on Slack
// last updated: 2023
// real fields: read the code
```

## 9.2 The Right Way: Contract First

``` yaml
openapi: 3.1.0
info:
  title: Orders API
  version: 1.0.0
paths:
  /v1/orders/{id}:
    get:
      summary: Get one order
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: string }
      responses:
        '200':
          description: The order
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Order' }
        '404':
          description: Not found
          content:
            application/problem+json:
              schema: { $ref: '#/components/schemas/Problem' }
components:
  schemas:
    Order:
      type: object
      required: [id, status, total_paise, created_at]
      properties:
        id: { type: string }
        status: { type: string, enum: [pending, paid, shipped, cancelled] }
        total_paise: { type: integer, minimum: 0 }
        created_at: { type: string, format: date-time }
    Problem:
      type: object
      required: [status, code, title]
      properties:
        status: { type: integer }
        code: { type: string }
        title: { type: string }
        detail: { type: string }
```

## 9.3 What the Spec Gives You

``` mermaid
flowchart TD
    S[openapi.yaml<br/>reviewed in a PR] --> D[Docs<br/>Swagger UI / Redoc]
    S --> M[Mock server<br/>Prism]
    S --> C[Typed clients<br/>openapi-generator]
    S --> V[Request validation<br/>in the server]
    S --> L[Lint in CI<br/>Spectral]
    S --> B[Breaking change check<br/>oasdiff]
```

-   **Frontend starts on day 1** against a mock server, before the
    backend exists.
-   **Lint in CI** catches verbs in URLs, missing error responses and
    inconsistent naming before review.
-   **Breaking change checks** compare the spec in the PR with `main`
    and fail the build if a field was removed or renamed.

``` yaml
# .github/workflows/api.yml (sketch)
- run: npx @stoplight/spectral-cli lint openapi.yaml
- run: oasdiff breaking origin-main.yaml openapi.yaml --fail-on ERR
```

| Need | Tool |
|---|---|
| Spec format | OpenAPI 3.1 |
| Docs | Swagger UI, Redoc, Scalar |
| Lint | Spectral |
| Mock | Prism |
| Clients | openapi-generator, orval (TS) |
| Code first instead | FastAPI, springdoc-openapi, NestJS Swagger |

Code first (generate the spec from annotations) is fine too, as long
as the generated spec is committed, reviewed and checked in CI.

------------------------------------------------------------------------

# 10. Full Request Lifecycle

``` mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant A as API handler
    participant V as Validator
    participant D as DB
    C->>G: POST /v1/orders (JSON)
    G->>G: auth, rate limit (429)
    G->>A: forward + request id
    A->>V: parse and check body
    V-->>A: 422 with field errors, or clean data
    A->>D: insert picked fields
    D-->>A: row
    A->>A: toOrderDto(row)
    A-->>C: 201 + Location + public fields
```

------------------------------------------------------------------------

# 11. Bonus Rules That Save You Later

| Rule | Why |
|---|---|
| Every list is paginated | A list without a limit eventually times out |
| Use HTTPS only | Tokens in headers are plain text otherwise |
| Rate limit and return 429 + `Retry-After` | Protects you, tells clients when to retry |
| Send a request ID header (`X-Request-Id`) | Support can find the exact log line |
| ETags + `If-None-Match` for reads | 304 saves bandwidth |
| ETags + `If-Match` for updates | 412 stops lost updates when two people edit |
| Times in ISO 8601 UTC | No timezone guessing |
| Money as integer minor units + currency | No float rounding |
| `Idempotency-Key` on `POST` that charges or creates | Safe retries |

------------------------------------------------------------------------

# 12. Full Working Example (Tested)

A single file with no dependencies (`node:http` only) that follows all
8 rules: noun URLs, `/v1`, correct codes, one problem+json shape,
whitelisted filter and sort, picked and validated input, and a mapper
that never sends `password_hash`.

``` js
// server.js  ->  node server.js
const http = require('node:http');

const users = [];   // in-memory "table" for the demo
const orders = [
  { id: 1, public_id: 'ord_a1', status: 'paid',    total_paise: 49900, created_at: new Date('2026-12-01T10:00:00Z') },
  { id: 2, public_id: 'ord_b2', status: 'pending', total_paise: 12900, created_at: new Date('2026-12-03T10:00:00Z') },
  { id: 3, public_id: 'ord_c3', status: 'paid',    total_paise: 99900, created_at: new Date('2026-12-05T10:00:00Z') },
];

function send(res, status, body, type = 'application/json') {
  if (body === undefined) { res.writeHead(status); return res.end(); }
  res.writeHead(status, { 'Content-Type': type });
  res.end(JSON.stringify(body));
}
function problem(res, status, code, title, extra = {}) {
  send(res, status, { status, code, title, ...extra }, 'application/problem+json');
}

const toUserDto  = u => ({ id: u.public_id, name: u.name, email: u.email });
const toOrderDto = o => ({ id: o.public_id, status: o.status,
  total_paise: o.total_paise, created_at: o.created_at.toISOString() });

const EMAIL = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
function validateUser(body) {
  const errors = [];
  const name = typeof body.name === 'string' ? body.name.trim() : '';
  const email = typeof body.email === 'string' ? body.email.trim().toLowerCase() : '';
  if (!name || name.length > 80) errors.push({ field: 'name', message: '1-80 characters' });
  if (!EMAIL.test(email)) errors.push({ field: 'email', message: 'Must be a valid email' });
  return { errors, data: { name, email } };   // only picked fields
}

const SORTS = { created_at: 'created_at', total: 'total_paise' };

async function readJson(req) {
  let raw = '';
  for await (const chunk of req) {
    raw += chunk;
    if (raw.length > 100_000) throw Object.assign(new Error('too big'), { status: 413 });
  }
  try { return JSON.parse(raw || '{}'); }
  catch { throw Object.assign(new Error('bad json'), { status: 400 }); }
}

const server = http.createServer(async (req, res) => {
  const url = new URL(req.url, 'http://x');
  const parts = url.pathname.split('/').filter(Boolean);   // ['v1','orders','ord_a1']
  try {
    if (parts[0] !== 'v1') return problem(res, 404, 'NOT_FOUND', 'Unknown route');

    if (parts[1] === 'users' && parts.length === 2 && req.method === 'POST') {
      const body = await readJson(req);
      const { errors, data } = validateUser(body);
      if (errors.length) return problem(res, 422, 'VALIDATION_FAILED', 'Invalid input', { errors });
      if (users.some(u => u.email === data.email))
        return problem(res, 409, 'EMAIL_TAKEN', 'Email already registered');
      const user = { public_id: 'usr_' + (users.length + 1), ...data,
        role: 'member', password_hash: '$2b$12$secret' };
      users.push(user);
      res.setHeader('Location', `/v1/users/${user.public_id}`);
      return send(res, 201, toUserDto(user));
    }

    if (parts[1] === 'users' && parts.length === 3 && req.method === 'GET') {
      const u = users.find(x => x.public_id === parts[2]);
      return u ? send(res, 200, toUserDto(u)) : problem(res, 404, 'NOT_FOUND', 'User not found');
    }

    if (parts[1] === 'orders' && parts.length === 2 && req.method === 'GET') {
      const raw = url.searchParams.get('sort') || '-created_at';
      const desc = raw.startsWith('-');
      const key = SORTS[desc ? raw.slice(1) : raw];
      if (!key) return problem(res, 400, 'BAD_SORT', `Cannot sort by "${raw}"`);
      const status = url.searchParams.get('status');
      const limit = Math.min(Math.max(parseInt(url.searchParams.get('limit'), 10) || 20, 1), 100);
      const rows = orders
        .filter(o => !status || o.status === status)
        .sort((a, b) => (a[key] < b[key] ? -1 : a[key] > b[key] ? 1 : 0) * (desc ? -1 : 1))
        .slice(0, limit);
      return send(res, 200, { data: rows.map(toOrderDto) });
    }

    if (parts[1] === 'orders' && parts.length === 3 && req.method === 'GET') {
      const o = orders.find(x => x.public_id === parts[2]);
      return o ? send(res, 200, toOrderDto(o)) : problem(res, 404, 'NOT_FOUND', 'Order not found');
    }

    if (parts[1] === 'orders' && parts.length === 3 && req.method === 'DELETE') {
      const i = orders.findIndex(x => x.public_id === parts[2]);
      if (i === -1) return problem(res, 404, 'NOT_FOUND', 'Order not found');
      orders.splice(i, 1);
      return send(res, 204);
    }

    return problem(res, 404, 'NOT_FOUND', 'Unknown route');
  } catch (err) {
    if (err.status === 400) return problem(res, 400, 'BAD_JSON', 'Body is not valid JSON');
    if (err.status === 413) return problem(res, 413, 'TOO_LARGE', 'Body too large');
    console.error(err);
    return problem(res, 500, 'INTERNAL', 'Something went wrong');
  }
});

server.listen(3000, () => console.log('listening on :3000'));
```

Results, captured with `curl -i` against the server above on Node 24:

``` text
POST /v1/users  {"name":"Ravi","email":"Ravi@X.com","role":"admin"}
  -> 201  Location: /v1/users/usr_1
     {"id":"usr_1","name":"Ravi","email":"ravi@x.com"}
     (role ignored: the stored user is still "member")

POST /v1/users  {"name":"","email":"not-an-email"}
  -> 422  Content-Type: application/problem+json
     {"status":422,"code":"VALIDATION_FAILED","title":"Invalid input",
      "errors":[{"field":"name","message":"1-80 characters"},
                {"field":"email","message":"Must be a valid email"}]}

POST /v1/users  {"name":"Ravi","email":"ravi@x.com"}   (again)
  -> 409  {"status":409,"code":"EMAIL_TAKEN","title":"Email already registered"}

POST /v1/users  {broken json
  -> 400  {"status":400,"code":"BAD_JSON","title":"Body is not valid JSON"}

GET /v1/users/usr_1
  -> 200  {"id":"usr_1","name":"Ravi","email":"ravi@x.com"}
     (no password_hash, no role)

GET /v1/orders?status=paid&sort=-total
  -> 200  {"data":[{"id":"ord_c3",...,"total_paise":99900,...},
                   {"id":"ord_a1",...,"total_paise":49900,...}]}

GET /v1/orders?sort=password_hash
  -> 400  {"status":400,"code":"BAD_SORT","title":"Cannot sort by \"password_hash\""}

GET /v1/orders/ord_zz
  -> 404  {"status":404,"code":"NOT_FOUND","title":"Order not found"}

DELETE /v1/orders/ord_b2
  -> 204  (empty body)

GET /orders
  -> 404  {"status":404,"code":"NOT_FOUND","title":"Unknown route"}
```

In a real service you would add auth, a database, and a proper
validator such as zod, but the shape of every response stays the same.

------------------------------------------------------------------------

# 13. Pre-Launch Checklist

-   [ ] URLs are plural nouns, methods are the verbs, nesting is one
    level deep at most.
-   [ ] Every route returns the right status code. No 200 with an
    error inside.
-   [ ] Every error, including 404, 405 and 500, uses one
    problem+json shape with a stable `code`.
-   [ ] No stack traces, SQL or internal paths in responses.
-   [ ] Lists filter and sort with whitelisted query params, and every
    list is paginated with a max limit.
-   [ ] Every body is validated: known fields only, types, lengths,
    formats, ranges, body size limit.
-   [ ] Every response goes through an allow-list mapper. No raw rows.
-   [ ] `/v1` is in the URL. Clients ignore unknown fields. Breaking
    changes go to `/v2` with `Deprecation` and `Sunset` headers on v1.
-   [ ] An OpenAPI spec exists, is reviewed in PRs, linted, and checked
    for breaking changes in CI.
-   [ ] `POST` endpoints that charge money or create orders accept an
    `Idempotency-Key`.

------------------------------------------------------------------------

# 14. Interview Questions

**Q1. What is the difference between PUT and PATCH?** `PUT` replaces
the whole resource with the body you send, and is idempotent. `PATCH`
changes only the fields you send. A JSON Merge Patch (RFC 7386) that
sets fields is idempotent in practice, but `PATCH` in general is not
guaranteed to be (for example "append to list").

**Q2. Which HTTP methods are idempotent, and why does it matter?**
`GET`, `HEAD`, `PUT`, `DELETE` (and `OPTIONS`). Clients and gateways can
retry them safely after a timeout. `POST` is not, so you add an
`Idempotency-Key` header and store the first result to make retries
safe.

**Q3. 401 or 403? 400 or 422?** 401 means "who are you?" (no valid
credentials). 403 means "I know who you are, and you cannot do this".
400 means the request cannot be parsed. 422 means it parsed but the
fields are invalid.

**Q4. How would you version a public API?** Put the major version in
the URL (`/v1`), make only additive changes inside a version, ship
breaking changes as `/v2`, send `Deprecation` and `Sunset` headers on
the old version, track who still calls it, and return 410 after the
sunset date.

**Q5. Offset or cursor pagination?** Offset is simple and supports page
numbers, but deep pages are slow (the DB still reads the skipped rows)
and rows shift when new data arrives. Cursor pagination uses
`WHERE (created_at, id) < (...)` on an index, so every page is equally
fast and stable, but you cannot jump to an arbitrary page.

**Q6. What is mass assignment, and how do you prevent it?** Saving the
request body straight into the model lets a client set fields like
`role` or `balance`. Prevent it by picking known fields through a
schema (zod, pydantic, Bean Validation) and by mapping responses
through an allow-list DTO.

------------------------------------------------------------------------

# 15. Quick Reference

``` text
Nouns, not verbs          /orders, not /createOrder
Right status code         201, 204, 404, 409, 422, never 200 + error
One error format          problem+json: status, code, title, detail
Filter and sort           ?status=paid&sort=-created_at, whitelisted
Paginate                  limit + cursor, max 100
Validate input            pick known fields, 422 with field errors
Never leak rows           allow-list mapper, no password_hash
Version from day 1        /v1, add fields, never rename
Spec in OpenAPI           contract first, lint + breaking check in CI
```

> **A good API is boring: every route looks the same, every error looks
> the same, and nothing a client depends on ever changes under it.**
