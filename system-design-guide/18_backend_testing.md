<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Testing a Backend --- Step-by-Step Deep Dive

A practical guide to building a backend test suite that catches real
bugs, runs in minutes, and that your team actually trusts.

Examples are Node.js. The runnable ones use the built-in `node:test`
runner (Node 22+, no npm installs). SQL is Postgres and was run on
Postgres 16. Jest, Testcontainers and nock snippets are shown because
most teams use them, but they were only syntax-checked here, not run.

The key principle:

> **A test is only worth something if it fails when the code is wrong,
> and passes every time when the code is right.**

A suite that misses real bugs gives false confidence. A suite that fails
randomly gets ignored. Both are worse than they look, because people stop
reading the results.

``` mermaid
flowchart LR
    C["Code change"] --> F{"Fast suite<br/>under 5 min"}
    F -->|"red"| FIX["Fix before merge"]
    F -->|"green"| T{"Do people<br/>trust green?"}
    T -->|"yes"| SHIP["Merge and deploy"]
    T -->|"no, it is flaky"| IGN["Re-run until green<br/>real bugs slip through"]
```

The 8 steps covered here:

``` text
1. Shape the pyramid
2. Pull logic out of the handler
3. Use a real database
4. Isolate each test
5. Test the sad paths
6. Freeze time
7. Stub the third party
8. Build data with factories
```

------------------------------------------------------------------------

# 1. Step 1 --- Shape the Pyramid

Different tests answer different questions at very different costs.
Get the mix wrong and the suite is either slow or blind.

| Layer | What it tests | Speed | How many |
|-------|---------------|-------|----------|
| Unit | One pure function, no I/O | ~1 ms | Hundreds to thousands |
| Integration | API handler + real DB, HTTP in and out | 10-100 ms | Tens to hundreds |
| End-to-end | Full system through the UI or public API | seconds | A handful |

## 1.1 The Wrong Way

``` text
e2e/   412 tests   48 min
int/    20 tests
unit/   12 tests
```

This is the "ice cream cone". Almost everything goes through a browser.
The results:

- **48 minutes per run**, so developers stop running it locally and push
  and pray.
- **One CSS change breaks 50 tests** that were really testing discount
  logic through a button.
- **When it fails, nobody knows why.** An E2E failure says "checkout
  broke", not "the VIP rule rounds wrong".

## 1.2 The Right Way

``` text
unit/  600 tests   20 s
int/   120 tests   90 s
e2e/    10 tests    3 min
```

``` mermaid
flowchart TB
    E2E["E2E: 10<br/>login, checkout, signup"]
    INT["Integration: 120<br/>every endpoint + real DB"]
    UNIT["Unit: 600<br/>pricing, validation, state rules"]
    E2E --- INT --- UNIT
```

Rules of thumb:

- **Push each check down to the cheapest layer that can catch it.** A
  rounding rule belongs in a unit test. A UNIQUE constraint needs an
  integration test. "Can a user actually pay" needs one E2E test.
- **E2E only for journeys that make money or lose it**: signup, login,
  checkout, payout.
- **Budget the time.** Keep the whole suite under about 5 minutes on CI.
  If it grows past that, split it, parallelise it, or delete tests that
  duplicate a cheaper one.

## 1.3 The "Trophy" Variant

Many backend teams find most of their bugs at the boundary with the
database, so they run more integration tests than unit tests. That is
fine. The shape matters less than the rule: **many fast tests, few slow
ones, and each bug caught at the cheapest layer.**

| Your service is mostly... | Put more weight on |
|---------------------------|--------------------|
| Business rules (pricing, tax, scheduling) | Unit tests |
| CRUD over a database | Integration tests |
| Glue between many services | Contract tests + a few E2E |

------------------------------------------------------------------------

# 2. Step 2 --- Pull Logic Out of the Handler

You cannot unit test a rule that is buried inside an HTTP handler. Move
the rule into a plain function, and the handler becomes thin wiring.

## 2.1 The Wrong Way

``` js
app.post('/cart', async (req, res) => {
  const u = await db.user(req.uid);
  let t = req.body.total;
  if (u.vip && t > 999) t *= 0.9;
  // ... save, respond
});
```

To test one `if`, you now need a running server, a database with a VIP
user in it, and a valid auth token. So nobody tests the edge cases
(exactly 999? fractional paise?).

## 2.2 The Right Way

``` js
// domain/price.js: data in, data out, no I/O
const price = (totalPaise, vip) =>
  vip && totalPaise > 99900 ? Math.round(totalPaise * 0.9) : totalPaise;

test('price: boundaries', () => {
  assert.equal(price(100000, true), 90000);
  assert.equal(price(99900, true), 99900);   // exactly at the limit: no discount
  assert.equal(price(100000, false), 100000);
  assert.equal(price(100001, true), 90001);  // rounding is explicit
});
```

This test ran in under a millisecond. Note two design choices that make
it testable and correct:

- **Money in integer paise**, not floating rupees. `999.9 * 0.9` in
  floating point is not exactly `899.91`.
- **Rounding is a decision in the function**, so the test pins it.

## 2.3 The Layers

``` mermaid
flowchart LR
    H["Handler<br/>parse, auth, status code"] --> S["Service<br/>load, call rule, save"]
    S --> D["Domain<br/>pure rules"]
    S --> R["Repository<br/>SQL"]
    R --> DB[("Postgres")]
```

| Layer | Knows about | Tested by |
|-------|-------------|-----------|
| Domain | Nothing but data | Unit tests, no mocks |
| Service | Domain + repository | Integration tests with a real DB |
| Handler | HTTP | Integration tests through HTTP |

If a unit test needs five mocks, that is a design smell: the logic still
lives too close to the I/O.

------------------------------------------------------------------------

# 3. Step 3 --- Use a Real Database

A mocked repository agrees with whatever you tell it. Your real database
has opinions: constraints, types, collations, transaction rules.

## 3.1 The Wrong Way

``` js
db.insert = jest.fn().mockResolvedValue({ id: 1 });
// UNIQUE never checked
```

Every test passes. In production, the first duplicate signup throws
`duplicate key value violates unique constraint` and the handler turns
it into a 500, because no test ever saw that error.

## 3.2 What a Real DB Catches

These all failed on Postgres 16 with the schema below, and a mock would
have said OK to every one:

``` sql
CREATE TABLE users (
  id    bigserial PRIMARY KEY,
  email text NOT NULL UNIQUE,
  role  text NOT NULL DEFAULT 'member' CHECK (role IN ('member','admin'))
);
CREATE TABLE products (sku text PRIMARY KEY, price_paise int NOT NULL CHECK (price_paise > 0));
CREATE TABLE orders (
  id         bigserial PRIMARY KEY,
  user_id    bigint NOT NULL REFERENCES users(id),
  sku        text   NOT NULL REFERENCES products(sku),
  qty        int    NOT NULL CHECK (qty > 0),
  created_at timestamptz NOT NULL DEFAULT now()
);

INSERT INTO users(email) VALUES ('a@t.io');
INSERT INTO users(email) VALUES ('a@t.io');                  -- unique violation
INSERT INTO users(email, role) VALUES ('b@t.io','owner');    -- check violation
INSERT INTO orders(user_id, sku, qty) VALUES (999,'nope',1); -- foreign key violation
INSERT INTO products VALUES ('tee', 49900);
INSERT INTO orders(user_id, sku, qty) VALUES (1,'tee',0);    -- check violation (qty)
```

| Postgres error code | Meaning | HTTP status your API should return |
|---------------------|---------|-------------------------------------|
| `23505` | unique_violation | 409 Conflict |
| `23503` | foreign_key_violation | 404 or 422 |
| `23514` | check_violation | 422 or 400 |
| `23502` | not_null_violation | 400 |
| `40001` | serialization_failure | retry, then 503 |

Map these in one place and test each mapping with a real insert.

## 3.3 The Right Way: Testcontainers

``` js
const { PostgreSqlContainer } = require('@testcontainers/postgresql');
const { Pool } = require('pg');
const { execSync } = require('node:child_process');

let container, pool;
beforeAll(async () => {
  container = await new PostgreSqlContainer('postgres:16').start();
  process.env.DATABASE_URL = container.getConnectionUri();
  execSync('npx node-pg-migrate up', { env: process.env, stdio: 'inherit' });
  pool = new Pool({ connectionString: process.env.DATABASE_URL, max: 1 });
}, 60_000);
afterAll(async () => { await pool.end(); await container.stop(); });
```

``` mermaid
sequenceDiagram
    participant R as Test runner
    participant D as Docker
    participant P as Postgres 16
    R->>D: start postgres:16
    D-->>R: connection URI
    R->>P: run migrations (same files as prod)
    loop each test
        R->>P: BEGIN, test queries, ROLLBACK
    end
    R->>D: stop container
```

Rules:

- **Same major version as production.** Postgres 13 and 16 differ in
  real ways (for example `MERGE` exists only from 15).
- **Build the schema with your real migrations**, not a hand-written
  `schema.sql`. Then every CI run also tests that migrations apply.
- **Mock only what you do not own** (SMS, payments, email). Your own
  database is not on that list.

## 3.4 Options Compared

| Option | Realism | Speed | Notes |
|--------|---------|-------|-------|
| Testcontainers | Real engine, fresh per run | 2-5 s startup | Needs Docker on CI |
| docker compose test DB | Real engine, shared | Fast after first start | Must clean between runs |
| CI service container | Real engine | Fast | GitHub Actions `services:` |
| pg-mem / SQLite in memory | Partial | Very fast | Misses many Postgres features and error codes |
| Mocked repository | None | Fastest | Only for pure service logic |

MySQL and MongoDB have Testcontainers modules too. For MySQL, also
match `sql_mode` and the collation to production, since they change
whether `'a' = 'A'` and whether bad dates are rejected.

------------------------------------------------------------------------

# 4. Step 4 --- Isolate Each Test

If test B depends on what test A left behind, the suite passes or fails
depending on order. That is the most common source of "flaky only in
CI".

## 4.1 The Wrong Way

``` js
test('count users', async () => {
  expect(await count()).toBe(1);
}); // fails after other tests
```

It passes alone. It fails when the signup test runs first. It passes
again when someone runs only this file. Nobody trusts it.

## 4.2 The Right Way: BEGIN and ROLLBACK

``` js
let client;
beforeEach(async () => {
  client = await pool.connect();   // ONE connection for the whole test
  await client.query('BEGIN');
});
afterEach(async () => {
  await client.query('ROLLBACK');
  client.release();
});
```

Run on Postgres 16:

``` sql
BEGIN;
INSERT INTO users(email) VALUES ('x@t.io') RETURNING id;  -- 1
SELECT count(*) AS inside FROM users;                      -- 1
ROLLBACK;
SELECT count(*) AS after_rollback FROM users;              -- 0
```

``` mermaid
sequenceDiagram
    participant T as Test
    participant C as One pooled client
    participant P as Postgres
    T->>C: BEGIN
    T->>C: INSERT user, call service, assert
    C->>P: all queries in the same transaction
    T->>C: ROLLBACK
    Note over P: nothing was ever committed,<br/>next test sees an empty table
```

## 4.3 Edge Cases That Bite

Each of these was checked on Postgres 16:

| Gotcha | What happens | Fix |
|--------|--------------|-----|
| **Sequences do not roll back** | After a rolled-back insert of id 1, the next insert got id 2 | Never assert on a specific id; use the id the insert returned |
| **One error aborts the transaction** | After a duplicate-key error, even `SELECT 1` fails with "current transaction is aborted" | Use `SAVEPOINT s` before a statement you expect to fail, then `ROLLBACK TO SAVEPOINT s` |
| **`now()` is frozen** | `now()` returns the transaction start time for every call; `clock_timestamp()` moves | Do not test "created_at increases" inside one transaction; pass times in explicitly |
| **Deferred constraints never fire** | A `UNIQUE ... DEFERRABLE INITIALLY DEFERRED` let 2 duplicate rows exist inside the transaction; the error only came at `COMMIT` | Run `SET CONSTRAINTS ALL IMMEDIATE` at the end of the test, which raised the error |
| **Code that commits itself** | Your service calls `BEGIN`/`COMMIT` on its own connection, outside the test's transaction | Pass the client into the service, or use savepoints for nested transactions |
| **Pool with many connections** | Service uses a different connection, so it cannot see the test's uncommitted rows | Inject the test's client into the repository |

Example of the savepoint pattern:

``` sql
BEGIN;
INSERT INTO users(email) VALUES ('d@t.io');
SAVEPOINT s1;
INSERT INTO users(email) VALUES ('d@t.io');  -- ERROR 23505, expected
ROLLBACK TO SAVEPOINT s1;
SELECT count(*) FROM users;                  -- 1, transaction still usable
ROLLBACK;
```

## 4.4 Cleanup Strategies

| Strategy | Speed | When to use |
|----------|-------|-------------|
| Transaction + ROLLBACK | Fastest | Default for most integration tests |
| `TRUNCATE ... RESTART IDENTITY CASCADE` | Fast | Code under test must really commit (queues, triggers on commit, `LISTEN/NOTIFY`) |
| Database per worker from a template | Fast to create, full isolation | Parallel test workers |
| Fresh container per file | Slowest | Tests that change server settings or extensions |

Database per worker, checked on Postgres 16: a database created with
`TEMPLATE` got the tables and seed rows of the template, and rows added
in `test_w1` were not visible in `test_w2`.

``` sql
CREATE DATABASE test_w1 TEMPLATE app_template;
CREATE DATABASE test_w2 TEMPLATE app_template;
-- worker N connects to test_wN
```

The template must have no other connections open while you copy it.

## 4.5 Prove the Isolation

Run the suite in a random order. If it fails only in some orders, you
have a leak.

``` bash
node --test --test-randomize          # Node's runner prints the seed
node --test --test-random-seed=648941027   # replay a failing order
```

Jest has `--randomize` and `--seed` for the same purpose.

------------------------------------------------------------------------

# 5. Step 5 --- Test the Sad Paths

The happy path is the one case you tried by hand. Bugs live in the
inputs nobody tried.

## 5.1 The Wrong Way

``` js
it('creates order', async () => {
  await post('/orders', good).expect(201);
});
```

A request with no quantity creates an order with `qty: undefined`, which
becomes `NULL`, which becomes an empty order that ships.

## 5.2 The Right Way: a Table of Cases

This runs against a real HTTP server with `node:test`, all 9 cases
passed:

``` js
const cases = [
  ['no token',        '/orders',       { qty: 1, sku: 'tee' },   { authorization: '' }, 401],
  ['bad json',        '/orders',       '{qty:',                  {},                    400],
  ['empty body',      '/orders',       {},                       {},                    400],
  ['negative qty',    '/orders',       { qty: -1, sku: 'tee' },  {},                    400],
  ['qty as string',   '/orders',       { qty: '1', sku: 'tee' }, {},                    400],
  ['unknown sku',     '/orders',       { qty: 1, sku: 'x' },     {},                    404],
  ['member on admin', '/admin/orders', { qty: 1, sku: 'tee' },   {},                    403],
  ['happy path',      '/orders',       { qty: 1, sku: 'tee' },   { 'idempotency-key': 'k1' }, 201],
  ['same key again',  '/orders',       { qty: 1, sku: 'tee' },   { 'idempotency-key': 'k1' }, 409],
];
for (const [name, path, body, headers, code] of cases) {
  await t.test(name, async () => {
    const r = await call(path, body, headers);
    assert.equal(r.status, code);
    if (code >= 400) assert.ok((await r.json()).error, 'error body present');
  });
}
```

The same table in Jest with supertest:

``` js
test.each([
  [{}, 400],
  [{ qty: -1 }, 400],
  [{ qty: 1, sku: 'x' }, 404],
])('POST /orders %o -> %i', async (body, code) => {
  await request(app).post('/orders').set('authorization', 'Bearer t').send(body).expect(code);
});
```

## 5.3 Which Cases to Write

``` mermaid
flowchart TD
    R["Request"] --> A{"Token valid?"}
    A -->|"no"| E401["401"]
    A -->|"yes"| P{"Allowed for<br/>this user?"}
    P -->|"no"| E403["403"]
    P -->|"yes"| V{"Body valid?"}
    V -->|"no"| E400["400"]
    V -->|"yes"| X{"Resource exists?"}
    X -->|"no"| E404["404"]
    X -->|"yes"| C{"Conflict?"}
    C -->|"yes"| E409["409"]
    C -->|"no"| OK["201"]
```

Write at least one test per arrow out of that tree:

| Category | Cases |
|----------|-------|
| Input | missing field, wrong type (`"1"` vs `1`), negative, zero, too long, empty string, malformed JSON, extra unknown fields |
| Auth | no token, expired token, token for a deleted user |
| Authorization | another user's resource (should be 404 or 403, never 200), member hitting admin route |
| Existence | unknown id, soft-deleted row |
| Conflict | duplicate email (DB `23505`), same idempotency key twice, stale version number |
| Limits | page size over the max, body over the size limit, rate limit (429) |

Also assert the **error body shape**, not just the status. Clients parse
it.

## 5.4 Concurrency Is a Sad Path Too

Two signups with the same email at the same moment both pass an
`if (!exists)` check in application code. Only the database's UNIQUE
index stops the second one. Test the mapping, and prefer `ON CONFLICT`
when "already exists" is a normal outcome. On Postgres 16 the first
insert returned an id, the second returned 0 rows, and exactly one row
existed:

``` sql
INSERT INTO users(email) VALUES ('c@t.io') ON CONFLICT (email) DO NOTHING RETURNING id;
INSERT INTO users(email) VALUES ('c@t.io') ON CONFLICT (email) DO NOTHING RETURNING id; -- 0 rows -> 409
```

------------------------------------------------------------------------

# 6. Step 6 --- Freeze Time

Any test that reads the real clock is a test that will fail on some
specific day.

## 6.1 The Wrong Way

``` js
const end = trialEnd(new Date());
expect(end.getDate()).toBe(new Date().getDate() + 7);
```

On the 25th, `getDate() + 7` is 32. No date has day 32. The test fails
every month from the 25th onward, people re-run it, it passes on the
1st, and everyone learns to ignore red builds.

## 6.2 The Right Way: Fake Timers

With `node:test`, all three boundaries passed:

``` js
test('trial end across month and year boundaries', (t) => {
  for (const [start, end] of [
    ['2026-01-25', '2026-02-01'],   // month end
    ['2026-12-28', '2027-01-04'],   // year end
    ['2028-02-25', '2028-03-03'],   // leap year February
  ]) {
    t.mock.timers.enable({ apis: ['Date'], now: new Date(start + 'T00:00:00Z') });
    assert.equal(trialEnd(new Date()).toISOString().slice(0, 10), end);
    t.mock.timers.reset();
  }
});
```

Jest equivalent:

``` js
beforeEach(() => { jest.useFakeTimers().setSystemTime(new Date('2026-01-25T00:00:00Z')); });
afterEach(() => { jest.useRealTimers(); });
```

## 6.3 Better: Inject the Clock

Global fake timers work, but passing a clock in is simpler and needs no
mocking library:

``` js
const makeTrial = (clock) => ({ endsAt: () => new Date(clock.now() + 7 * 864e5) });

const fixed = { now: () => Date.parse('2026-01-25T00:00:00Z') };
assert.equal(makeTrial(fixed).endsAt().toISOString(), '2026-02-01T00:00:00.000Z');
```

In production pass `{ now: Date.now }`.

## 6.4 Never Sleep in a Test

A retry with backoff should not make the test wait. Inject the sleep:

``` js
async function sendWithRetry(send, sleep, tries = 3) {
  for (let i = 1; ; i++) {
    try { return await send(); }
    catch (e) { if (i === tries) throw e; await sleep(100 * 2 ** (i - 1)); }
  }
}

test('retry backs off 100, 200 then gives up', async () => {
  const waits = [];
  let calls = 0;
  const send = async () => { calls++; throw new Error('503'); };
  await assert.rejects(sendWithRetry(send, async ms => waits.push(ms)), /503/);
  assert.equal(calls, 3);
  assert.deepEqual(waits, [100, 200]);
});
```

That test took half a millisecond instead of 300.

## 6.5 Other Sources of Non-Determinism

| Source | Symptom | Fix |
|--------|---------|-----|
| `Date.now()`, `new Date()` | Fails on certain days | Fake timers or an injected clock |
| Time zones | Passes in IST, fails on a UTC CI runner | Set `TZ=UTC` in the test script, store `timestamptz` |
| `Math.random()`, UUIDs | Different data every run | Seeded RNG, or assert on shape not value |
| DB `now()` | Frozen inside the test's transaction (see 4.3) | Pass timestamps from the app |
| Row order | `SELECT` without `ORDER BY` returns any order | Always `ORDER BY` in queries and in expectations |
| Async races | Passes locally, fails under CI load | Await the real event, never `setTimeout` and hope |

------------------------------------------------------------------------

# 7. Step 7 --- Stub the Third Party

Your tests should never send a real SMS, charge a real card, or depend
on someone else's uptime.

## 7.1 The Wrong Way

``` js
await sms.send(user.phone, otp);
// real SMS, real money, real person
```

The suite sent 300 real OTP texts to a phone number someone had put in
the seed data. It also failed every time the SMS provider had a bad
minute.

## 7.2 The Right Way: Block the Network, Stub Each API

With `node:test`, stubbing the global `fetch` (this passed):

``` js
async function sendOtp(phone, code, log = () => {}) {
  const r = await fetch('https://sms.example.com/send', {
    method: 'POST', body: JSON.stringify({ to: phone, text: `OTP ${code}` }),
  });
  if (!r.ok) { log('sms_failed', r.status); return { sent: false }; }
  return { sent: true };
}

test('SMS: we send the right body, and survive a 500', async (t) => {
  const seen = [];
  const fake = t.mock.method(globalThis, 'fetch', async (url, init) => {
    seen.push({ url, body: JSON.parse(init.body) });
    return new Response('{}', { status: seen.length === 1 ? 200 : 500 });
  });
  assert.deepEqual(await sendOtp('+911234567890', '4821'), { sent: true });
  assert.deepEqual(seen[0], { url: 'https://sms.example.com/send',
    body: { to: '+911234567890', text: 'OTP 4821' } });
  const logs = [];
  assert.deepEqual(await sendOtp('+911234567890', '1111', (...a) => logs.push(a)), { sent: false });
  assert.deepEqual(logs, [['sms_failed', 500]]);
  assert.equal(fake.mock.callCount(), 2);
});
```

With nock (for code that uses Node's `http` module or a client built on
it):

``` js
beforeAll(() => nock.disableNetConnect());
afterEach(() => { expect(nock.isDone()).toBe(true); nock.cleanAll(); });

test('SMS provider 500 is retried, then logged', async () => {
  nock('https://sms.example.com').post('/send').times(3).reply(500);
  const r = await sendOtp('+911234567890', '4821');
  expect(r.sent).toBe(false);
});
```

Note: nock intercepts Node's `http` module. Native `fetch` in Node 18+
uses undici and is only intercepted by recent nock versions (v14+); on
older nock, use undici's `MockAgent` or MSW for `fetch`.

``` mermaid
flowchart LR
    T["Test"] --> APP["Your code"]
    APP -->|"HTTP"| STUB["Stub<br/>nock / MSW / fake fetch"]
    APP -.->|"blocked"| REAL["Real SMS API"]
    STUB -->|"200, 500, timeout,<br/>slow, bad JSON"| APP
```

## 7.3 What to Test Against the Stub

| Case | Why |
|------|-----|
| Success | The happy path, plus check the exact request you sent (URL, body, headers, idempotency key) |
| 500 / 503 | Do you retry, how many times, and what does the user see? |
| Timeout | Do you have a timeout at all? Without one, a slow provider hangs your request threads |
| 429 | Do you respect `Retry-After`? |
| Malformed body | Does a bad JSON reply crash the handler? |
| Webhook in | Replay a recorded webhook payload, including a bad signature that must be rejected |

## 7.4 Stubs Drift From Reality

A stub only knows what you told it. If the provider changes its API,
your stubs keep passing. Guard against that with:

- **Contract tests** (for example Pact) between your own services.
- **A small, separate smoke job** that hits the provider's sandbox with
  test keys, nightly, not on every commit.
- **Recorded real responses** stored as fixtures and refreshed on
  purpose.

| Tool | Best for |
|------|----------|
| nock | Node `http`/`https` clients |
| MSW | `fetch` in Node and in the browser |
| undici MockAgent | Native `fetch` in Node |
| WireMock | Any language, runs as a separate HTTP server |
| Provider sandboxes | Stripe/Razorpay test mode, for a few smoke tests |

------------------------------------------------------------------------

# 8. Step 8 --- Build Data With Factories

Test data decides how readable and how fragile your tests are.

## 8.1 The Wrong Way

``` js
const u = fixtures.users[17];
// why 17? what is special?
```

A shared `fixtures.json` grew to 2,000 lines. User 17 happened to be a
VIP with an expired card. Someone changed user 17 for a new test and 40
unrelated tests broke.

## 8.2 The Right Way: Factories

``` js
let seq = 0;
const userF  = (o = {}) => ({ id: ++seq, email: `u${seq}@t.io`, role: 'member', vip: false, ...o });
const orderF = (o = {}) => {
  const user = o.user ?? userF();
  return { id: ++seq, userId: user.id, sku: 'tee', qty: 1, ...o, user };
};

test('factories: unique, overridable, related', () => {
  const a = userF(), b = userF({ role: 'admin' });
  assert.notEqual(a.email, b.email);       // no UNIQUE clashes
  assert.equal(b.role, 'admin');           // only what matters is written
  const o = orderF({ qty: 3 });
  assert.equal(o.userId, o.user.id);       // related rows built for you
  const vip = userF({ vip: true });
  assert.equal(orderF({ user: vip }).user.vip, true);
});
```

``` mermaid
flowchart LR
    T["Test says:<br/>orderF with a VIP user"] --> OF["orderF"]
    OF --> UF["userF<br/>vip: true"]
    UF --> D1["defaults:<br/>unique email, role member"]
    OF --> D2["defaults:<br/>sku tee, qty 1"]
    OF --> R["Order + User<br/>valid and linked"]
```

The test now shows the one thing that matters (`vip: true`), and every
other field gets a safe, valid default.

## 8.3 Factory Rules

- **Defaults must be valid.** A bare `userF()` must pass every
  constraint, so a test never fails for a reason it did not mean to test.
- **Unique values per call** (counter or UUID) for anything with a
  UNIQUE index.
- **Override only what the test is about.** If a test sets 8 fields,
  most of them are noise.
- **Build related rows inside the factory**, with the option to pass an
  existing one in.
- **Two kinds of factory**: one that returns an object (`build`) for unit
  tests, one that inserts it (`create`) for integration tests.
- **Faker for realism, a fixed seed for repeatability.** Random names
  are fine; random data that changes the test result is not.

| Tool | Language |
|------|----------|
| fishery, rosie, @faker-js/faker | Node |
| factory_bot | Ruby |
| factory_boy | Python |
| Instancio, builder pattern | Java |

Fixtures still have a place: a small, read-only reference set (country
codes, plans) that every test can share.

------------------------------------------------------------------------

# 9. Common Testing Bugs and Their Fix

| Bug | Symptom | Fix |
|-----|---------|-----|
| Asserting on auto-increment ids | Fails after a rolled-back insert | Use the returned id |
| Missing `await` on an assertion | Test always passes | Lint rule `no-floating-promises`, `await expect(...).rejects` |
| `expect` inside a callback that never runs | Test passes with zero assertions | `expect.assertions(n)` in Jest, or `t.plan(n)` in `node:test` |
| Shared mutable module state | Order-dependent failures | Reset in `beforeEach`, run with random order |
| Snapshot of a whole response | Every harmless change breaks it | Assert on the fields that matter |
| Testing private functions | Refactors break tests | Test through the public function or endpoint |
| `setTimeout` to "wait for" work | Flaky under CI load | Await the promise or poll with a timeout |
| Real SMTP/SMS in CI | Real messages sent | Block network, stub every provider |
| Over-mocking | Tests pass, prod breaks | Use the real DB, mock only third parties |

------------------------------------------------------------------------

# 10. The Full Test Setup

Everything below was run on 14 Dec 2026: the Node file with
`node --test` on Node 24 (16 tests passed, also in random order) and the
SQL on Postgres 16.

``` text
test/
  unit/        price.test.js, validation.test.js
  integration/ orders.test.js        (real HTTP + real DB)
  helpers/     db.js (BEGIN/ROLLBACK), factories.js, clock.js
  e2e/         checkout.spec.js      (few, slow)
```

`package.json` scripts:

``` json
{
  "scripts": {
    "test": "TZ=UTC node --test --test-randomize test/unit test/integration",
    "test:e2e": "TZ=UTC node --test test/e2e"
  }
}
```

Integration helper with a real Postgres (Jest + pg + Testcontainers,
syntax-checked only):

``` js
let client;
beforeEach(async () => {
  client = await pool.connect();
  await client.query('BEGIN');
});
afterEach(async () => {
  await client.query('ROLLBACK');
  client.release();
});

test('duplicate email is rejected by the real UNIQUE index', async () => {
  await client.query("INSERT INTO users(email) VALUES ('a@t.io')");
  await client.query('SAVEPOINT s');
  await expect(client.query("INSERT INTO users(email) VALUES ('a@t.io')"))
    .rejects.toMatchObject({ code: '23505' });
  await client.query('ROLLBACK TO SAVEPOINT s');
});
```

CI flow:

``` mermaid
flowchart LR
    PR["Pull request"] --> L["Lint + types"]
    L --> U["Unit<br/>20 s"]
    U --> I["Integration<br/>Postgres container, 90 s"]
    I --> E["E2E smoke<br/>3 min"]
    E --> M["Merge"]
    N["Nightly"] --> SB["Provider sandbox<br/>smoke tests"]
```

------------------------------------------------------------------------

# 11. Backend Testing Checklist

- [ ] Most tests are unit or integration; E2E only for key journeys
- [ ] Full suite runs in under about 5 minutes on CI
- [ ] Business rules live in pure functions with no I/O
- [ ] Integration tests use the same database engine and version as production
- [ ] Test schema is built by the real migrations
- [ ] Each test runs in a transaction that is rolled back
- [ ] Tests never assert on specific auto-increment ids
- [ ] Suite passes in random order
- [ ] Every endpoint has tests for 400, 401/403, 404 and 409 where they apply
- [ ] DB error codes (23505, 23503, 23514) are mapped and tested
- [ ] No test reads the real clock; `TZ=UTC` is set
- [ ] No `sleep` / `setTimeout` waits in tests
- [ ] Real network is blocked; every third party is stubbed
- [ ] Third-party failures (500, timeout, 429) are tested
- [ ] Test data comes from factories with valid defaults
- [ ] Flaky tests are fixed or deleted within a week, not retried forever

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. What is the test pyramid, and when would you not follow it
exactly?** Many fast unit tests, fewer integration tests, very few E2E
tests, because cost and flakiness rise as you go up. For a CRUD-heavy
backend where most bugs are at the database boundary, many teams run
more integration tests than unit tests (the "trophy"). The real rule is
to catch each bug at the cheapest layer that can catch it.

**Q2. Should integration tests mock the database?** Usually no. A mock
cannot enforce UNIQUE, foreign keys, CHECK constraints, types or
transaction behaviour, which is where many real bugs are. Run the real
engine in a container with the production version and the real
migrations. Mock only systems you do not own.

**Q3. How do you keep integration tests isolated and fast?** Wrap each
test in a transaction on a single connection and roll it back at the
end. Watch for the edge cases: sequences do not roll back, an error
aborts the transaction (use savepoints), `now()` is frozen, deferred
constraints only fire at commit, and code that opens its own connection
cannot see the test's rows. For parallel workers, give each worker its
own database created from a template.

**Q4. A test fails only in CI, about one run in ten. How do you debug
it?** Look for shared state (run in random order with a fixed seed to
reproduce), real time or time zone use, missing `await`, unordered
queries, and races with background work. Reproduce with the CI seed,
fix the cause, and do not add automatic retries as the fix.

**Q5. How do you test code that calls a payment or SMS provider?** Block
real network in tests. Stub the provider (nock, MSW, or a fake `fetch`)
and test success, 5xx, timeout, 429 and malformed responses, and check
the exact request you send. Stubs drift, so add a small nightly job
against the provider's sandbox and contract tests between your own
services.

**Q6. Fixtures or factories?** Factories for most data: each test builds
only what it needs, with valid defaults and unique values, so tests are
readable and independent. A small shared, read-only fixture set is fine
for reference data like countries or plans.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Pyramid      many unit, some integration, few E2E; suite < 5 min
Logic        rules in pure functions; handler only wires HTTP
Real DB      Testcontainers postgres:16 + real migrations
Isolate      BEGIN in beforeEach, ROLLBACK in afterEach, one client
Gotchas      sequences skip, SAVEPOINT after expected errors,
             now() frozen, deferred constraints fire at COMMIT
Random       node --test --test-randomize  (Jest: --randomize)
Sad paths    400 401 403 404 409 429, plus error body shape
DB codes     23505 -> 409   23503 -> 404/422   23514 -> 422
Time         t.mock.timers / jest.useFakeTimers / inject clock; TZ=UTC
No sleep     inject sleep, assert the waits
Third party  block network; stub 200, 500, timeout, 429
Data         factories with valid defaults + unique values
```

> **A suite nobody trusts is worse than no suite. Fix the flakiest test
> first.**
