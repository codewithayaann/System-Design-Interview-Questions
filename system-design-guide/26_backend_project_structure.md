<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Backend Project Structure --- Step-by-Step Deep Dive

A practical guide to structuring a Node.js backend: where each file goes,
which file may import which, and a small starter project you can copy.

The starter project was run on Node 24 with Express 5.3.0, and the SQL on
Postgres 16. It keeps its data in memory, so you can start it without a
database. Anything that was not run (the `pg` code, ESLint, madge,
CODEOWNERS) is marked.

The key principle:

> **Put things that change together in one folder, and let other folders
> use it through one file only.**

``` mermaid
flowchart LR
    C["Client"] --> R["routes.js<br/>reads the request"]
    A["Admin panel"] --> S
    J["Cron job"] --> S
    R --> S["service.js<br/>business rules"]
    S --> P["repo.js<br/>database queries"]
    P --> D[("Database")]
    S --> X["SMS and payments<br/>passed in"]
```

The 8 steps covered here:

``` text
1. Group by feature
2. Keep routes thin
3. Keep SQL in one place
4. One door per feature
5. Avoid import circles
6. Pass in what you use
7. Split app and server
8. Clean out utils
```

In a hurry? The full starter project is in section 11.

------------------------------------------------------------------------

# 1. The Folder Layout

``` text
src/
  server.js          connects the parts, opens the port
  app.js             builds the Express app
  orders/
    index.js         the one door
    routes.js        reads the request, sends the reply
    service.js       the rules
    repo.js          the queries
  users/
    index.js
    service.js
    repo.js
  shared/
    db.js            the database connection
    money.js         formatPrice
test/
check-imports.js     fails in CI when a rule below is broken
```

| File | May import | Must not contain |
|---|---|---|
| `routes.js` | Nothing from the database side | Business rules, SQL |
| `service.js` | `shared/`, other features' `index.js` | `req`, `res`, SQL |
| `repo.js` | `shared/` | Business rules |
| `shared/*` | Other `shared/` files | Anything about one feature |
| `server.js` | Everything | Rules |

This is for one application with one database. It is not microservices.
If you split a feature out later, clear borders make that easier, but they
are useful even if you never do.

------------------------------------------------------------------------

# 2. Step 1 --- Group by Feature

## 2.1 The Wrong Way

``` text
controllers/orderController.js
services/orderService.js
models/orderModel.js
validators/orderValidator.js
```

You add a coupon field to orders, edit three folders, and forget the
validator in the fourth. The folders tell you what **kind** of file it is,
but you rarely change "all validators". You change orders.

## 2.2 The Right Way

``` text
src/
  orders/  routes.js service.js repo.js
  users/   routes.js service.js repo.js
  shared/  db.js money.js
```

## 2.3 What Counts as a Feature?

| Good name | Weak name | Why |
|---|---|---|
| `orders` | `api` | Every feature has an API |
| `payments` | `database` | That is a technical layer |
| `notifications` | `helpers` | Says nothing about the job |

A quick test: would someone outside engineering understand the name? If
two features are always edited in the same PR, they may be one feature.

## 2.4 Moving an Old Project

Do not move everything in one PR. It conflicts with every open branch.

1.  Pick the feature you are working on this week.
2.  Move its files with `git mv`, and change only the import paths.
3.  Merge that PR alone, with no logic changes in it.
4.  Clean up the code in the next PR.

A tiny project with five routes does not need this. Start when finding a
file begins to take time.

------------------------------------------------------------------------

# 3. Step 2 --- Keep Routes Thin

## 3.1 The Wrong Way

``` js
app.post('/orders/:id/cancel', async (req, res) => {
  // 80 lines: check, refund, update, send SMS
})
```

The admin panel needs the same thing, so someone copies the code. Later
the refund is added to one copy only. Support cancels an order, and the
customer never gets the money.

## 3.2 The Right Way

``` js
const CODE = { not_found: 404, not_cancellable: 409 };

// Thin: read the request, call the service, send the reply.
export const cancelRoute = (orders) => async (req, res) => {
  const id = Number(req.params.id);
  if (!Number.isInteger(id)) return res.status(400).json({ error: 'bad order id' });

  const out = await orders.cancelOrder(id);
  res.status(out.ok ? 200 : CODE[out.reason]).json(out);
};
```

The route does three things: read the request, call the service, send the
reply.

## 3.3 What Goes Where?

| Question | Place |
|---|---|
| Is the id a number? | Route |
| Who is logged in? | Middleware, then pass the user id on |
| May this user cancel **this** order? | Service |
| Can a shipped order be cancelled? | Service |
| Is it a 404 or a 409? | Route |

The ownership check belongs in the service because the rule must hold for
every caller. The starter project has **no login**, so add that check
before you use the cancel route for real.

## 3.4 Return a Reason, Not a Status Code

The service returns `not_found`, and the route turns it into 404. A cron
job calling the same service has no use for a 404, but it can log a
reason.

## 3.5 Express 4 or 5?

In Express 5, an error thrown in an `async` handler goes to the error
handler. In the test, a service that threw gave the client a 500. In
Express 4 it does not, so you must catch it and call `next(err)`.

------------------------------------------------------------------------

# 4. Step 3 --- Keep SQL in One Place

## 4.1 The Wrong Way

``` js
// cron/reminder.js
const r = await db.query('SELECT * FROM users WHERE id = $1', [id])
// forgot deleted_at
```

You add `deleted_at`, fix 13 queries and miss the 14th. Deleted users
still get emails.

## 4.2 The Right Way

``` js
// users/repo.js, with the pg package (this version was not run)
export const makeUsersRepo = (db) => ({
  async findUser(id) {
    const { rows } = await db.query(
      `SELECT id, name, phone FROM users
       WHERE id = $1 AND deleted_at IS NULL`,
      [id],
    );
    return rows[0] ?? null;
  },
});
```

The SQL itself was run on Postgres 16: the active user came back, and the
deleted one did not.

## 4.3 Repo Names

| Name | What it tells you |
|---|---|
| `findUser` | One user, or nothing |
| `listUnpaid` | Which orders you get |
| `moveStatus` | Changes one thing |
| `getData` | Nothing. Rename it |

Avoid a general `find(where)` method. It lets every caller write its own
filter, and you are back to queries everywhere.

## 4.4 The Bug This Step Can Hide: Two Cancels at Once

A clean structure does not make the logic safe. This looks fine:

``` js
const order = await repo.findOrder(id);
if (order.status === 'cancelled') return;
await payments.refund(order.id, order.total);
await repo.setStatus(id, 'cancelled');
```

When two cancels arrive together, both read `paid` before either one
writes. In the test this code made **two refunds**.

``` mermaid
sequenceDiagram
    participant A as Customer cancels
    participant DB as orders table
    participant B as Support cancels
    A->>DB: read status
    DB-->>A: paid
    B->>DB: read status
    DB-->>B: paid
    A->>A: refund
    B->>B: refund again
    A->>DB: set cancelled
    B->>DB: set cancelled
```

Let the database pick one winner. Put the old status in the `WHERE`:

``` sql
UPDATE orders SET status = 'cancelling'
WHERE id = $1 AND status = 'paid'
RETURNING id;
```

This was run from two Postgres sessions at the same time. The second one
waited for the first to commit, checked the row again, and got 0 rows. One
row back means "you won, do the refund". No row means "someone else has
it".

## 4.5 What If the Refund Fails?

The order stays in `cancelling`, and no SMS is sent. That is on purpose:
you can see that it needs attention. The starter stops there. In a real
app, add a job that finds old `cancelling` orders and tries again with the
**same** idempotency key, so the payment provider does not refund twice.

``` mermaid
stateDiagram-v2
    [*] --> paid
    paid --> cancelling: cancel claimed
    cancelling --> cancelled: refund accepted
    cancelling --> cancelling: retry, same key
    cancelled --> [*]
```

## 4.6 A Transaction Across Two Repos

Create the repos from the transaction's client, not from the pool:

``` js
// not run here; client comes from pool.connect()
await client.query('BEGIN');
const orders = makeOrdersRepo(client);
const users = makeUsersRepo(client);
// ... use both, then COMMIT, or ROLLBACK on an error
```

Do not call a payment API inside the transaction. The row stays locked
while you wait, and a rollback cannot take the refund back.

------------------------------------------------------------------------

# 5. Step 4 --- One Door per Feature

## 5.1 The Wrong Way

``` js
// orders/service.js
import { findUser } from '../users/repo.js'
sms.send(user.phone)   // the users team renamed it to mobile
```

Their tests pass, and the orders page breaks. They had no way of knowing
that someone else used that file.

## 5.2 The Right Way

``` js
// users/index.js
// The one door. Other features import from here only.
export { makeUsers } from './service.js';
export { makeUsersRepo } from './repo.js';
```

Everything else in `users/` is private. The service also returns a chosen
shape, not the raw row:

``` js
// users/service.js
return u && { id: u.id, name: u.name, phone: u.phone };
```

Now a renamed column is fixed in one line, inside `users/`.

``` mermaid
flowchart LR
    subgraph orders
      OS["service.js"]
    end
    subgraph users
      UI["index.js"] --> US["service.js"]
      US --> UR["repo.js"]
    end
    OS -->|allowed| UI
    OS -.->|"not allowed"| UR
```

In the starter, `users/index.js` also exports `makeUsersRepo`, because
`server.js` needs it to connect the parts. If you want a stricter door,
export one `createUsers(db)` function that builds both inside.

## 5.3 Let CI Check It

A rule that lives only in a README gets broken. `check-imports.js` from
section 11 fails the build:

``` text
$ node check-imports.js
orders/service.js reaches into users/repo.js
1 problem(s)
```

It reads the code with a regular expression, so it is small but simple. It
covers `import ... from`, plain `import '...'` and `import('...')` with
relative paths. It does not see `require()` or path aliases.

| Tool | Good for |
|---|---|
| The script | Small projects, no extra package |
| ESLint `no-restricted-imports` | You already use ESLint (not run here) |
| CODEOWNERS on `index.js` | The owner reviews changes to the door (not run here) |

------------------------------------------------------------------------

# 6. Step 5 --- Avoid Import Circles

## 6.1 The Wrong Way

``` js
// orders.js
import { LIMITS } from './users.js';
export const STATUS = ['paid', 'sent'];

// users.js
import { STATUS } from './orders.js';
export const LIMITS = { max: STATUS.length };
```

``` text
$ node orders.js
ReferenceError: Cannot access 'STATUS' before initialization
$ node users.js
(works)
```

Same two files, and the result depends on which one loads first. That is
why the app can work for months and then crash after someone reorders the
imports.

## 6.2 Why Does the Order Matter?

``` mermaid
sequenceDiagram
    participant N as Node
    participant O as orders.js
    participant U as users.js
    N->>O: load orders.js
    O->>U: it imports users.js, run that first
    U->>O: read STATUS
    O-->>U: not created yet
    U-->>N: ReferenceError
```

Imports run before the file's own code. Starting from `orders.js`, Node
runs `users.js` first, and it reads `STATUS` while `orders.js` has not run
a single line. Starting from `users.js`, `orders.js` runs first and does
not read `LIMITS` while loading, so nothing fails.

A circle is only dangerous when a value is used **while loading**. If both
sides use each other only inside functions, it works. It is still worth
removing, because the next edit can break it.

| Module system | What you see |
|---|---|
| ES modules, `const` or `let` | `ReferenceError ... before initialization` |
| CommonJS (`require`) | A half-filled object, often `undefined` later |

## 6.3 The Right Way

``` js
// status.js imports nothing
export const STATUS = ['paid', 'sent'];

// users.js and orders.js
import { STATUS } from './status.js';
```

Both start files worked after this change. There are three ways out:

1.  **Move the shared value out** to a file that imports nothing.
2.  **Pass the value in** as an argument.
3.  **Turn the call around.** If orders and users call each other, let a
    third place call both.

`check-imports.js` finds circles too:

``` text
circle: orders.js -> users.js -> orders.js
```

For a bigger project, `npx madge --circular src` does this job (not run
here).

------------------------------------------------------------------------

# 7. Step 6 --- Pass In What You Use

## 7.1 The Wrong Way

``` js
import { sms } from './twilio.js'

export async function cancelOrder(id) {
  await sms.send(phone, text)
}
```

You run the tests on your laptop with real keys in `.env`, and 200
customers get a test message.

## 7.2 The Right Way

``` js
import { formatPrice } from '../shared/money.js';

// No req, no res. An API route, a cron job and an admin tool can all call this.
export function makeOrders({ repo, users, payments, sms }) {
  return {
    async cancelOrder(id) {
      const order = await repo.findOrder(id);
      if (!order) return { ok: false, reason: 'not_found' };

      // Only one caller can move the order from paid to cancelling.
      const claimed = await repo.moveStatus(id, 'paid', 'cancelling');
      if (!claimed) return { ok: false, reason: 'not_cancellable' };

      await payments.refund({ orderId: id, amount: order.total, key: `cancel-${id}` });
      await repo.moveStatus(id, 'cancelling', 'cancelled');

      const user = await users.getUser(order.user_id);
      if (user) await sms.send(user.phone, `Refund of ${formatPrice(order.total)} started`);
      return { ok: true };
    },
  };
}
```

This is dependency injection. It needs no library, only a function that
takes an object.

## 7.3 The Fake in a Test

``` js
const sent = [];
const orders = makeOrders({
  repo, users, payments,
  sms: { send: async (to, text) => { sent.push([to, text]); } },
});

await orders.cancelOrder(10);
assert.deepEqual(sent, [['9', 'Refund of Rs 499.00 started']]);
```

## 7.4 What Should You Pass In?

| Thing | Pass it in? | Why |
|---|---|---|
| SMS, email, payments | Yes | Real cost, real people |
| Database or repo | Yes | Tests need their own data |
| The clock | When a rule uses time | `now: () => new Date('2026-01-01')` |
| `formatPrice` | No | Same input, same output |

A fake can also hide problems. It never times out, and it does not check
your SQL. Keep a few tests that run the repo on a real database.

If a service needs eight things, it probably does the work of two. Split
the service before you reach for a framework.

------------------------------------------------------------------------

# 8. Step 7 --- Split App and Server

## 8.1 The Wrong Way

``` js
// app.js
export const app = express()
app.listen(3000)
// in a test: Error: listen EADDRINUSE
```

Importing the file opens the port. With the dev server running, every test
fails.

## 8.2 The Right Way

``` js
// app.js
// Builds the app. Does NOT open a port.
import express from 'express';
import { cancelRoute } from './orders/index.js';

export function createApp({ orders }) {
  const app = express();
  app.post('/orders/:id/cancel', cancelRoute(orders));
  return app;
}
```

``` js
// server.js
// Wires the real pieces together and opens the port. Tests never import this file.
import { createApp } from './app.js';
import { tables } from './shared/db.js';
import { makeUsers, makeUsersRepo } from './users/index.js';
import { makeOrders, makeOrdersRepo } from './orders/index.js';

const users = makeUsers({ repo: makeUsersRepo(tables) });
const orders = makeOrders({
  repo: makeOrdersRepo(tables),
  users,
  payments: { refund: async (r) => console.log('refund', r) },             // your gateway here
  sms: { send: async (to, text) => console.log('sms', to, text) }, // your SMS client here
});
createApp({ orders }).listen(process.env.PORT ?? 3000);
```

`server.js` is the only place that knows about the real SMS client. If you
want to see what the app is made of, read this one file.

## 8.3 Test Over HTTP Without a Fixed Port

Port `0` asks the system for any free port:

``` js
import test from 'node:test';
import assert from 'node:assert/strict';
import { createApp } from '../src/app.js';

test('POST /orders/10/cancel works over HTTP on a free port', async (t) => {
  const orders = { cancelOrder: async () => ({ ok: true }) };
  const server = createApp({ orders }).listen(0);
  t.after(() => server.close());
  await new Promise((r) => server.once('listening', r));

  const url = `http://127.0.0.1:${server.address().port}/orders/10/cancel`;
  const res = await fetch(url, { method: 'POST' });
  assert.equal(res.status, 200);
});

test('a rejected promise in the service becomes a 500', async (t) => {
  t.mock.method(console, 'error', () => {});
  const orders = { cancelOrder: async () => { throw new Error('gateway down'); } };
  const server = createApp({ orders }).listen(0);
  t.after(() => server.close());
  await new Promise((r) => server.once('listening', r));
  const url = `http://127.0.0.1:${server.address().port}/orders/10/cancel`;
  assert.equal((await fetch(url, { method: 'POST' })).status, 500);
});
```

## 8.4 More Than One Start File

``` mermaid
flowchart TD
    S["server.js<br/>opens the port"] --> O["orders service"]
    W["worker.js<br/>runs jobs"] --> O
    C["cron.js<br/>runs on a timer"] --> O
    T["tests<br/>pass in fakes"] --> O
```

Each one connects the same service in its own way. If the three start
files repeat the same lines, move those lines to a `build-services.js`.

------------------------------------------------------------------------

# 9. Step 8 --- Clean Out Utils

## 9.1 The Wrong Way

``` js
// utils.js, 1,900 lines
formatPrice()   parseCsv()
isWeekend()     retry()
formatPrice2()  // why?
```

You change `formatPrice` for the invoice page, and the next day the cart
shows the wrong price.

## 9.2 The Right Way

``` text
orders/invoice-price.js   only orders uses it
shared/money.js           two features use it
shared/retry.js
shared/csv.js
```

``` mermaid
flowchart TD
    A{"How many features use it?"} -->|One| B["Keep it in that feature"]
    A -->|"Two or more"| C{"Would they always<br/>change together?"}
    C -->|No| D["Keep two copies"]
    C -->|Yes| E{"Is it a business rule?"}
    E -->|Yes| F["Service of the feature<br/>that owns the rule"]
    E -->|No| G["shared/, named by its job"]
```

## 9.3 Two Copies Can Be Right

The invoice price and the cart price look the same today. If accounts can
change one without the other, they are two rules that happen to match.
Sharing them creates the bug above.

## 9.4 Money

The starter stores the price in paise as a whole number and formats it
only for display. One thing to know if you move to Postgres: the `pg`
package returns `bigint` columns as **strings** by default, because they
can be larger than a safe JavaScript number. Convert them in the repo, so
the rest of the code never has to think about it.

------------------------------------------------------------------------

# 10. The Structure Checklist

**Folders**
- [ ] One folder per feature, named after the business
- [ ] The same file names in every feature
- [ ] No file called `utils.js` or `helpers.js`

**Inside a feature**
- [ ] Routes only read, call and reply
- [ ] No `req` or `res` in a service
- [ ] All SQL for a table is in one repo
- [ ] A status change checks the old status in the `WHERE`

**Between features**
- [ ] Imports go through `index.js`
- [ ] `shared/` imports no feature
- [ ] No import circles
- [ ] CI runs `node check-imports.js`

**Start and test**
- [ ] SMS, email and payments are passed in
- [ ] Only `server.js` opens the port
- [ ] No test can reach a real customer

------------------------------------------------------------------------

# 11. The Starter Project

Create these files, then run:

``` sh
npm install
npm test
npm run check
npm start
```

``` sh
curl -X POST localhost:3000/orders/10/cancel   # 200
curl -X POST localhost:3000/orders/10/cancel   # 409, already cancelled
curl -X POST localhost:3000/orders/99/cancel   # 404
curl -X POST localhost:3000/orders/abc/cancel  # 400
```

`src/app.js`, `src/server.js`, `src/orders/service.js`,
`src/orders/routes.js` and `src/users/index.js` are shown in full in the
steps above (sections 8.2, 7.2, 3.2 and 5.2), and `test/app.test.js` is in
8.3. The rest is here.

**package.json**

``` json
{
  "name": "backend-structure",
  "private": true,
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "test": "node --test",
    "check": "node check-imports.js"
  },
  "dependencies": { "express": "^5.0.0" }
}
```

**src/orders/index.js**

``` js
export { makeOrders } from './service.js';
export { makeOrdersRepo } from './repo.js';
export { cancelRoute } from './routes.js';
```

**src/orders/repo.js**

``` js
// The only file that touches the orders table.
export const makeOrdersRepo = (tables) => ({
  findOrder: async (id) => {
    const o = tables.orders.find((x) => x.id === id);
    return o ? { ...o } : null;
  },
  // UPDATE orders SET status = $3 WHERE id = $1 AND status = $2 RETURNING id
  moveStatus: async (id, from, to) => {
    const o = tables.orders.find((x) => x.id === id && x.status === from);
    if (o) o.status = to;
    return Boolean(o);
  },
});
```

**src/users/service.js**

``` js
export const makeUsers = ({ repo }) => ({
  async getUser(id) {
    const u = await repo.findUser(id);
    return u && { id: u.id, name: u.name, phone: u.phone };
  },
});
```

**src/users/repo.js**

``` js
// The only file that touches the users table.
export const makeUsersRepo = (tables) => ({
  // SELECT * FROM users WHERE id = $1 AND deleted_at IS NULL
  findUser: async (id) => tables.users.find((u) => u.id === id && !u.deleted_at) ?? null,
});
```

**src/shared/money.js**

``` js
// Shared because orders AND users both need it. Named by what it does, not "utils".
export const formatPrice = (paise) => `Rs ${(paise / 100).toFixed(2)}`;
```

**src/shared/db.js**

``` js
// In-memory stand-in so the project runs without a database.
// In a real app this file exports your pg Pool.
export const tables = {
  users: [{ id: 1, name: 'Asha', phone: '9000000001', deleted_at: null },
          { id: 2, name: 'Ravi', phone: '9000000002', deleted_at: '2026-12-01' }],
  orders: [{ id: 10, user_id: 1, total: 49900, status: 'paid' }],
};
```

**test/orders.test.js**

``` js
import test from 'node:test';
import assert from 'node:assert/strict';
import { makeOrders, makeOrdersRepo, cancelRoute } from '../src/orders/index.js';
import { makeUsers, makeUsersRepo } from '../src/users/index.js';

function setup({ refund } = {}) {
  const tables = {
    users: [{ id: 1, name: 'Asha', phone: '9', deleted_at: null },
            { id: 2, name: 'Ravi', phone: '8', deleted_at: '2026-12-01' }],
    orders: [{ id: 10, user_id: 1, total: 49900, status: 'paid' }],
  };
  const sent = [], refunds = [];
  const users = makeUsers({ repo: makeUsersRepo(tables) });
  const orders = makeOrders({
    repo: makeOrdersRepo(tables),
    users,
    payments: { refund: refund ?? (async (r) => { refunds.push(r); }) },
    sms: { send: async (to, text) => { sent.push([to, text]); } },
  });
  return { tables, sent, refunds, users, orders };
}

test('cancel refunds once and records one SMS', async () => {
  const s = setup();
  assert.deepEqual(await s.orders.cancelOrder(10), { ok: true });
  assert.deepEqual(s.refunds, [{ orderId: 10, amount: 49900, key: 'cancel-10' }]);
  assert.deepEqual(s.sent, [['9', 'Refund of Rs 499.00 started']]);
});

test('two cancels at the same time give one refund', async () => {
  const s = setup();
  const out = await Promise.all([s.orders.cancelOrder(10), s.orders.cancelOrder(10)]);
  assert.equal(out.filter((o) => o.ok).length, 1);
  assert.equal(s.refunds.length, 1);
});

test('a failed refund leaves the order in cancelling and sends no SMS', async () => {
  const s = setup({ refund: async () => { throw new Error('gateway down'); } });
  await assert.rejects(s.orders.cancelOrder(10), /gateway down/);
  assert.equal(s.tables.orders[0].status, 'cancelling');
  assert.equal(s.sent.length, 0);
});

test('route turns results into 200, 409, 404 and 400', async () => {
  const route = cancelRoute(setup().orders);
  const codes = [];
  const res = { status(c) { codes.push(c); return this; }, json() {} };
  for (const id of ['10', '10', '99', 'abc']) await route({ params: { id } }, res);
  assert.deepEqual(codes, [200, 409, 404, 400]);
});

test('deleted users are hidden', async () => {
  assert.equal(await setup().users.getUser(2), null);
});
```

**check-imports.js**

``` js
// Fails when a feature reaches inside another feature, when shared/ imports
// a feature, or when files import each other in a circle.
// Usage: node check-imports.js [srcFolder]
import { readdirSync, readFileSync } from 'node:fs';
import { join, relative, dirname, sep } from 'node:path';

const root = process.argv[2] ?? 'src';
const files = readdirSync(root, { recursive: true }).map(String).filter((f) => f.endsWith('.js'));
const IMPORT = /(?:from|import)\s*\(?\s*['"](\.[^'"]+)['"]/g;
const problems = [];
const graph = new Map();

for (const file of files) {
  const from = file.includes(sep) ? file.split(sep)[0] : null;
  const code = readFileSync(join(root, file), 'utf8');
  const targets = [...code.matchAll(IMPORT)].map((m) => relative(root, join(root, dirname(file), m[1])));
  graph.set(file, targets);

  for (const target of targets) {
    const [to, ...rest] = target.split(sep);
    if (!rest.length || to === from) continue;
    if (from === 'shared') problems.push(`${file} is shared but imports ${target}`);
    else if (to !== 'shared' && rest.join('/') !== 'index.js') problems.push(`${file} reaches into ${target}`);
  }
}

const done = new Set();
function walk(file, path) {
  if (path.includes(file)) {
    problems.push(`circle: ${[...path.slice(path.indexOf(file)), file].join(' -> ')}`);
    return;
  }
  if (done.has(file)) return;
  for (const next of graph.get(file) ?? []) walk(next, [...path, file]);
  done.add(file);
}
for (const file of files) walk(file, []);

problems.forEach((p) => console.log(p));
console.log(problems.length ? `${problems.length} problem(s)` : 'imports ok');
process.exit(problems.length ? 1 : 0);
```

## 11.1 Moving It to Postgres

``` sql
CREATE TABLE users (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL,
  phone text NOT NULL,
  deleted_at timestamptz
);
CREATE TABLE orders (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id bigint NOT NULL REFERENCES users (id),
  total bigint NOT NULL CHECK (total >= 0),
  status text NOT NULL CHECK (status IN ('paid', 'cancelling', 'cancelled'))
);
CREATE VIEW active_users AS
  SELECT id, name, phone FROM users WHERE deleted_at IS NULL;
```

Then change three things: `shared/db.js` exports a `pg` Pool, the two repo
files run the SQL from their comments, and `server.js` passes the pool to
them. The services, routes and tests stay as they are.

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. Why group by feature and not by layer?** Most changes are about one
feature. With feature folders, one change stays in one folder and one team
can own it. The layers still exist, as files inside the folder.

**Q2. What belongs in a service and what in a route?** The route handles
HTTP: input format, status codes, the reply. The service has the rules. If
a cron job would need the same check, it belongs in the service.

**Q3. Why can an import circle work on one machine and crash on another
start file?** The first file loaded decides the order. The crash happens
only if one side reads a value while loading, before the other side has
created it. I move the shared value to a file that imports nothing.

**Q4. Do you need a DI framework in Node?** Usually not. A factory
function that takes its dependencies is enough, with one file that
connects them. A container starts to help when that file gets hard to
manage.

**Q5. Two requests cancel the same order together. How do you stop a
double refund?** I update the row with the old status in the `WHERE`, and
only the request that gets a row back does the refund. I also send the
provider an idempotency key, so a retry is safe.

**Q6. When would you share code, and when would you copy it?** I share it
when both users would always want the same change. If they only look alike
today, I keep two copies.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Where does it go?
  Reads req, sends res        routes.js
  A business rule             service.js
  SQL                         repo.js
  Used by other features      export it from index.js
  Used by one feature         keep it in that feature
  Used by two, no rules       shared/<its job>.js
  Opens a port                server.js only

Who may import whom?
  service  ->  another feature's index.js
  feature  ->  shared
  shared   ->  shared only

Common errors
  EADDRINUSE                  a test imported a file that listens
  before initialization       an import circle
  Works in app, not in admin  the rule is in a route
  Double refund               no old status in the WHERE
```

> **One folder per feature, one door per folder, rules in the service, and
> only one file that opens the port.**
