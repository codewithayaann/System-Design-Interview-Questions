<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Database Schema Design --- Step-by-Step Deep Dive

A practical guide to designing a relational schema that keeps bad data
out, stays easy to query, and does not need a painful migration six
months later.

All SQL in this guide is Postgres syntax and was run on Postgres 16.
MySQL notes are added where the behaviour differs.

The key principle:

> **The schema is the last line of defence. Every rule the database
> enforces is a bug no code path can bring back.**

Apps, admin panels, cron jobs, one-off scripts and a teammate in `psql`
all write to the same tables. Only the database sees every one of them.

``` mermaid
flowchart LR
    A[API server] --> DB[(Database<br/>constraints + types)]
    W[Background worker] --> DB
    S[One-off script] --> DB
    P[psql by hand] --> DB
    AD[Admin panel] --> DB
    style DB fill:#14532d,color:#fff
```

The 8 steps covered here:

``` text
1. Pick the right keys
2. Normalize first
3. Choose the right types
4. Constraints in the DB
5. Many to many: join tables
6. Consistent naming
7. Timestamps everywhere
8. Use JSONB wisely
```

The example schema we build up through the guide:

``` mermaid
erDiagram
    users ||--o{ orders : places
    orders ||--|{ order_items : contains
    products ||--o{ order_items : "appears in"
    students ||--o{ enrollments : has
    courses ||--o{ enrollments : has
    users {
        bigint id PK
        text email UK
        timestamptz created_at
    }
    orders {
        bigint id PK
        bigint user_id FK
        text status
        timestamptz created_at
    }
    order_items {
        bigint order_id PK
        bigint product_id PK
        int qty
    }
    products {
        bigint id PK
        text name
        bigint price_paise
        jsonb attrs
    }
```

------------------------------------------------------------------------

# 1. Why Schemas Go Wrong

Most schema problems are not visible on day one. They show up later as:

-   **Update anomalies:** the same fact stored in two places, and only
    one of them gets changed.
-   **Silent data damage:** a type that quietly changes the value
    (a phone number losing its leading zero).
-   **Garbage rows:** a script that skipped the API and inserted values
    the app would have rejected.
-   **Slow, fragile queries:** lists stuffed into strings, core fields
    hidden inside JSON.

A useful first question for every column:

> **Who can write this value, and what stops them writing a wrong one?**

------------------------------------------------------------------------

# 2. Step 1 --- Pick the Right Keys

A primary key must be **unique, never null, and never change**. Real
world data (email, phone, username, PAN number) fails the last rule.

## 2.1 The Wrong Way

``` sql
CREATE TABLE users (
  email text PRIMARY KEY,
  name  text
);
-- every orders, payments, sessions... table stores email as its FK
-- the user changes their email -> every one of those rows must change
```

The email is copied into every child table. A change means a cascading
update across all of them, and every join compares long strings.

## 2.2 The Right Way

``` sql
CREATE TABLE users (
  id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE,
  name  text
);
```

The id never changes, child tables store an 8-byte number, and email
stays unique through its own constraint.

What I saw on Postgres 16:

-   Inserting a duplicate email failed with
    `duplicate key value violates unique constraint "users_email_key"`.
-   Inserting an explicit `id` failed with
    `cannot insert a non-DEFAULT value into column "id"`. `GENERATED
    ALWAYS` stops scripts from inventing their own ids. (`OVERRIDING
    SYSTEM VALUE` exists for data imports.)
-   A failed insert still used up a sequence value, so ids have **gaps**.
    That is normal. Never build logic that expects ids to be continuous.

## 2.3 Case-Insensitive Email

`UNIQUE` on `email` treats `a@x.com` and `A@X.com` as different. Two
common fixes:

``` sql
-- option 1: unique index on the lowercased value
CREATE UNIQUE INDEX users_email_lower ON users (lower(email));

-- option 2: the citext extension
-- CREATE EXTENSION citext;  email citext NOT NULL UNIQUE
```

In my test, inserting `A@X.com` after `a@x.com` was rejected by the
`lower(email)` index.

## 2.4 Which Key Type?

``` mermaid
flowchart TD
    A[New table] --> B{Ids created in many<br/>places or exposed publicly?}
    B -- No --> C[bigint identity<br/>small, ordered, fast]
    B -- Yes --> D{Need time ordering<br/>for index locality?}
    D -- Yes --> E[UUIDv7]
    D -- No --> F[UUIDv4 gen_random_uuid]
    A --> G{Is there a natural key that<br/>truly never changes?}
    G -- "Yes, e.g. ISO country code" --> H[Natural key is fine]
```

| Key type | Size | Pros | Cons |
|---|---|---|---|
| `bigint` identity | 8 bytes | Small, ordered, fast joins | Guessable, single source |
| UUIDv4 | 16 bytes | Generated anywhere, not guessable | Random inserts spread across the index |
| UUIDv7 | 16 bytes | Generated anywhere, time-ordered | Leaks creation time |
| Natural key | varies | No extra column | Breaks the day it changes |

Notes:

-   `gen_random_uuid()` (v4) is built in from Postgres 13.
-   `uuidv7()` is built in only from **Postgres 18**. On Postgres 16 it
    returned `function uuidv7() does not exist`, so generate v7 in the
    app or with an extension.
-   Use `bigint`, not `int`. `int` tops out at about 2.1 billion, and
    changing a primary key type later is a table rewrite.
-   MySQL: `BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY`. InnoDB clusters
    rows by primary key, so random UUIDv4 keys hurt insert speed even
    more there.
-   If you expose ids in URLs and do not want them guessable, keep the
    bigint internally and add a separate `public_id uuid UNIQUE`.

------------------------------------------------------------------------

# 3. Step 2 --- Normalize First

Store each fact **in exactly one place**. Everything else points to it.

## 3.1 The Wrong Way

``` sql
CREATE TABLE orders (
  id             bigint PRIMARY KEY,
  customer_name  text,
  customer_phone text
);
-- customer updates their phone once
-- 200 old orders still hold the old number
```

## 3.2 The Right Way

``` sql
CREATE TABLE customers (
  id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name  text NOT NULL,
  phone text
);

CREATE TABLE orders (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id bigint NOT NULL REFERENCES customers (id)
);
```

``` mermaid
flowchart LR
    subgraph Before["Copied data"]
        O1["order 1<br/>phone 98xx-old"]
        O2["order 2<br/>phone 98xx-old"]
        O3["order 3<br/>phone 99xx-new"]
    end
    subgraph After["Normalized"]
        C["customers<br/>phone 99xx-new"]
        A1[order 1] --> C
        A2[order 2] --> C
        A3[order 3] --> C
    end
```

## 3.3 Normal Forms in One Line Each

| Form | Rule | Typical violation |
|---|---|---|
| 1NF | One value per cell, no repeating groups | `tags = 'a,b,c'` |
| 2NF | Every column depends on the **whole** key | `order_items(order_id, product_id, product_name)` |
| 3NF | Every column depends **only** on the key | `orders(customer_id, customer_city)` |

Aim for 3NF by default. It covers almost every real app.

## 3.4 When to Denormalize

Denormalize **on purpose, later, with a reason**, never by accident:

-   **Snapshots that must not change:** an invoice must show the price
    and address *at the time of purchase*. Copy them into the order. That
    is not duplication, it is a different fact ("price paid").
-   **Read-heavy counters:** `posts.comment_count` kept in sync by a
    trigger or job, because counting on every page view is too slow.
-   **Reporting tables / materialized views** built from the normalized
    source of truth.

Rule of thumb: if two copies can disagree, decide which one wins and
write down who keeps them in sync.

------------------------------------------------------------------------

# 4. Step 3 --- Choose the Right Types

The column type is your first, cheapest validation. A wrong type either
rejects good data or, worse, **silently changes it**.

## 4.1 The Wrong Way

``` sql
phone      bigint,   -- '0987654321' becomes 987654321
birthday   text,     -- '31/02/2000' accepted
is_active  char(1)   -- 'Y', 'y', '1', 'T' all mean yes?
price      float8    -- 0.1 + 0.2 = 0.30000000000000004
```

What I saw on Postgres 16:

``` text
SELECT '0987654321'::bigint;      -> 987654321      (leading zero gone)
SELECT '+919876543210'::bigint;   -> 919876543210   (plus sign gone)
SELECT '31/02/2000'::text;        -> 31/02/2000     (accepted)
SELECT 0.1::float8 + 0.2::float8; -> 0.30000000000000004
```

None of these raised an error. The data was simply wrong.

## 4.2 The Right Way

``` sql
phone       text,                        -- store E.164: '+919876543210'
birthday    date,
is_active   boolean NOT NULL DEFAULT true,
price_paise bigint  NOT NULL             -- or numeric(12,2)
```

And the same inputs with the right types:

``` text
SELECT '2000-02-31'::date;  -> ERROR: date/time field value out of range
SELECT 'maybe'::boolean;    -> ERROR: invalid input syntax for type boolean
SELECT 0.1::numeric + 0.2::numeric; -> 0.3
```

## 4.3 Quick Type Guide

| Data | Use | Avoid | Why |
|---|---|---|---|
| Phone, PIN code, Aadhaar, card last 4 | `text` | `int`, `bigint` | Leading zeros and `+` matter; you never do maths on them |
| Money | `bigint` (paise) or `numeric(12,2)` | `float`, `real` | Floats cannot store 0.1 exactly |
| A moment in time | `timestamptz` | `timestamp`, `text` | Keeps the absolute instant |
| A calendar date | `date` | `text` | Rejects 31 Feb |
| Yes / no | `boolean` | `char(1)`, `int` | Two values, nothing else |
| Fixed set of states | `text` + `CHECK`, or an enum | free text | Typos rejected |
| Free text | `text` | `varchar(255)` by habit | Same speed in Postgres; add a limit only if it is a real rule |

## 4.4 By Database

| Topic | Postgres | MySQL |
|---|---|---|
| `text` vs `varchar` | Same performance | `TEXT` has index and default limits; use `VARCHAR(n)` |
| Time with zone | `timestamptz` stores UTC | `TIMESTAMP` stores UTC but ends in 2038; `DATETIME` has no zone |
| Boolean | real `boolean` | `TINYINT(1)` alias |
| Invalid dates | always rejected | rejected only in strict SQL mode (default in 8.0) |

------------------------------------------------------------------------

# 5. Step 4 --- Constraints in the Database

The app validates the happy path. The database validates **every**
path.

## 5.1 The Wrong Way

``` sql
CREATE TABLE order_items (
  qty int,
  sku text
);
-- 0, -5 and NULL all fit
-- a script that skips the API inserts them happily
```

## 5.2 The Right Way

``` sql
CREATE TABLE orders (
  id      bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id bigint NOT NULL REFERENCES users (id),
  status  text   NOT NULL DEFAULT 'pending'
          CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled'))
);

CREATE TABLE order_items (
  order_id   bigint NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
  product_id bigint NOT NULL REFERENCES products (id),
  qty        int    NOT NULL CHECK (qty > 0),
  PRIMARY KEY (order_id, product_id)
);
```

Every bad insert I tried on Postgres 16 was rejected:

| Insert | Error |
|---|---|
| `qty = 0` | `violates check constraint "order_items_qty_check"` |
| `qty = NULL` | `violates not-null constraint` |
| `user_id = 12345` (no such user) | `violates foreign key constraint "orders_user_id_fkey"` |
| `status = 'PAID'` | `violates check constraint "orders_status_check"` |

``` mermaid
sequenceDiagram
    participant S as Script (skips API)
    participant DB as Postgres
    S->>DB: INSERT order_items qty = 0
    DB-->>S: ERROR check constraint qty > 0
    S->>DB: INSERT orders user_id = 12345
    DB-->>S: ERROR foreign key, user not found
    Note over DB: Bad rows never land
```

## 5.3 Edge Cases That Catch People

-   **`CHECK` passes on NULL.** `CHECK (q > 0)` on a nullable column
    accepted a `NULL` in my test, because the check result is unknown,
    not false. Pair `CHECK` with `NOT NULL` when the value is required.
-   **`UNIQUE` allows many NULLs.** Two `NULL` rows in a `UNIQUE` column
    were both accepted. From Postgres 15, `UNIQUE NULLS NOT DISTINCT`
    rejects the second one.
-   **Foreign keys are not indexed automatically.** After creating
    `orders.user_id REFERENCES users`, there was no index on
    `orders(user_id)`. Add one yourself, or every delete on `users` and
    every join scans `orders`.
-   **Pick `ON DELETE` on purpose:** `NO ACTION` (the default) or `RESTRICT` (both
    refuse), `CASCADE` (delete children, fine for order items), or
    `SET NULL` (keep the child, unlink it).
-   **Adding constraints to a big live table** takes locks. Use
    `NOT VALID` then `VALIDATE CONSTRAINT` (see the zero-downtime
    migrations guide, 08).

## 5.4 Constraint Types

| Constraint | Use it for |
|---|---|
| `NOT NULL` | The value must exist. Make it the default for every column. |
| `UNIQUE` | Real-world uniqueness: email, slug, (user_id, date) |
| `CHECK` | Ranges and allowed values: `qty > 0`, status lists |
| `FOREIGN KEY` | Links between tables |
| `EXCLUDE` (Postgres) | No overlaps, e.g. two bookings for one room at the same time |

------------------------------------------------------------------------

# 6. Step 5 --- Many to Many Needs a Join Table

Never store a list of ids in one column.

## 6.1 The Wrong Way

``` sql
CREATE TABLE students (
  id         bigint PRIMARY KEY,
  course_ids text   -- '1,4,9'
);

SELECT id FROM students WHERE course_ids LIKE '%4%';
```

In my test this query returned students 1 **and 2**. Student 2 had
`'14,2'`, and `'14'` contains `'4'`. String matching gives wrong answers,
cannot use a normal index, and cannot have a foreign key, so deleted
course ids stay in the string forever.

## 6.2 The Right Way

``` sql
CREATE TABLE enrollments (
  student_id  bigint NOT NULL REFERENCES students (id),
  course_id   bigint NOT NULL REFERENCES courses (id),
  enrolled_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (student_id, course_id)
);

-- the PK index serves "courses of a student";
-- this one serves "students in a course"
CREATE INDEX enrollments_course_id_idx ON enrollments (course_id);

SELECT s.id
FROM students s
JOIN enrollments e ON e.student_id = s.id
WHERE e.course_id = 4;
```

This returned only student 1. Enrolling the same student twice failed
on the primary key, and enrolling in course 99 failed on the foreign key.

``` mermaid
erDiagram
    students ||--o{ enrollments : "enrolls in"
    courses ||--o{ enrollments : "has"
    enrollments {
        bigint student_id PK
        bigint course_id PK
        timestamptz enrolled_at
    }
```

## 6.3 Relationship Cheat Sheet

| Relationship | Where the key goes | Example |
|---|---|---|
| 1 : 1 | Same table, or child PK = parent PK | `users` and `user_profiles` |
| 1 : many | FK on the "many" side | `orders.user_id` |
| many : many | Join table with both FKs | `enrollments` |

A join table is a real table. Put data about the relationship there:
`enrolled_at`, `role`, `grade`, `quantity`.

What about Postgres arrays (`bigint[]`)? They are fine for small lists
of **values** you never join on (tags you only display). For links to
other rows, use a join table, because arrays cannot have foreign keys.

------------------------------------------------------------------------

# 7. Step 6 --- Consistent Naming

## 7.1 The Wrong Way

``` sql
tblUser.UserID
order_tbl.userId
Payment.created_date
refunds.createdAt
```

Postgres folds unquoted names to lowercase. In my test,
`SELECT UserID FROM "tblUser"` failed with
`column "userid" does not exist`. Once a name has capitals, you must
quote it everywhere, forever.

## 7.2 The Right Way

``` sql
users.id
orders.user_id
payments.created_at
refunds.created_at
```

## 7.3 The Rules

| Thing | Convention | Example |
|---|---|---|
| Tables | plural, snake_case | `order_items` |
| Primary key | `id` | `users.id` |
| Foreign key | `<singular table>_id` | `orders.user_id` |
| Timestamps | `<verb>_at` | `created_at`, `paid_at` |
| Booleans | `is_` / `has_` | `is_active` |
| Indexes | `<table>_<cols>_idx` | `orders_user_id_idx` |
| Money | unit in the name | `price_paise`, `amount_cents` |

Singular vs plural tables is a style choice. What matters is **one
choice, written down, enforced in review**. Map to camelCase in the ORM
layer if your language prefers it, not in the database.

------------------------------------------------------------------------

# 8. Step 7 --- Timestamps Everywhere

## 8.1 The Wrong Way

``` sql
CREATE TABLE refunds (
  id           bigint PRIMARY KEY,
  amount_paise bigint
);
-- when was this refund created? when did it last change? no idea
```

## 8.2 The Right Way

``` sql
created_at timestamptz NOT NULL DEFAULT now(),
updated_at timestamptz NOT NULL DEFAULT now()
```

`DEFAULT now()` only fills `updated_at` on insert. Keep it current with
a trigger, so scripts that skip the ORM still update it:

``` sql
CREATE FUNCTION set_updated_at() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  NEW.updated_at := now();
  RETURN NEW;
END $$;

CREATE TRIGGER orders_set_updated_at
BEFORE UPDATE ON orders
FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

In my test, after setting `updated_at` to `2000-01-01` and then updating
`status`, the trigger set it back to the current time.

``` mermaid
sequenceDiagram
    participant App
    participant DB as orders table
    participant T as BEFORE UPDATE trigger
    App->>DB: UPDATE orders SET status = 'paid'
    DB->>T: row about to change
    T-->>DB: NEW.updated_at = now()
    DB-->>App: row saved with fresh updated_at
```

MySQL can do this in the column itself:
`updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`.

## 8.3 Details That Matter

-   **`timestamptz`, not `timestamp`.** With the session timezone set to
    `Asia/Kolkata`, `'2026-12-05 10:00:00+00'::timestamptz` showed
    `15:30+05:30`, the same instant. The same text cast to `timestamp`
    dropped the offset and showed `10:00:00`, so the zone was lost.
-   **`now()` is the transaction start time.** Every row in one
    transaction gets the same value. Use `clock_timestamp()` if you need
    the real wall clock.
-   **Soft delete** with `deleted_at timestamptz` only if you need it.
    Every query must then filter `WHERE deleted_at IS NULL`, and unique
    constraints usually become partial indexes.
-   **Business times are separate columns:** `paid_at`, `shipped_at`,
    `cancelled_at`. They answer "when did this happen", not "when did
    the row change".
-   For "who changed what", add an audit table or use change data
    capture. `updated_at` only tells you *when*.

------------------------------------------------------------------------

# 9. Step 8 --- Use JSONB Wisely

JSONB is great for data whose shape really varies. It is a trap for
data you filter, join, or validate.

## 9.1 The Wrong Way

``` sql
CREATE TABLE orders (
  id   bigint PRIMARY KEY,
  data jsonb  -- status, total, user, items...
);
-- no types: '{"total": "100"}' and '{"total": 100}' both fit
-- no foreign keys into JSON
-- every status filter digs into JSON
```

In my test, `'{"total":"100"}'::jsonb->>'total'` returned the text
`100`. Nothing tells you whether `total` was a number or a string, and
nothing stops the next writer from sending `"abc"`.

## 9.2 The Right Way

``` sql
CREATE TABLE products (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name        text   NOT NULL,
  price_paise bigint NOT NULL CHECK (price_paise >= 0),
  attrs       jsonb  NOT NULL DEFAULT '{}'
              CHECK (jsonb_typeof(attrs) = 'object')
);

-- index for containment queries: attrs @> '{"colour":"red"}'
CREATE INDEX products_attrs_gin ON products USING gin (attrs jsonb_path_ops);

-- expression index for one hot key: attrs->>'size' = 'M'
CREATE INDEX products_size_idx ON products ((attrs->>'size'));
```

The `jsonb_typeof` check rejected `'[1,2]'` in my test, so `attrs` is
always an object.

``` mermaid
flowchart TD
    A[New field] --> B{Filter, sort, join<br/>or validate on it?}
    B -- Yes --> C[Real column<br/>with type + constraints]
    B -- No --> D{Shape varies per row<br/>or comes from outside?}
    D -- Yes --> E[JSONB]
    D -- No --> C
    E --> F{Started querying it often?}
    F -- Yes --> G[Promote to a column<br/>or add an expression index]
    style C fill:#14532d,color:#fff
    style E fill:#1e3a8a,color:#fff
```

## 9.3 Good and Bad Uses

| Good for JSONB | Bad for JSONB |
|---|---|
| Product attributes that vary by category | Order status, totals, user ids |
| User preferences / settings | Anything with a foreign key |
| Raw webhook or API payloads, kept for debugging | Fields every query filters on |
| Feature-flag rules | Data that needs per-field validation |

Notes:

-   Use `jsonb`, not `json`. `json` stores raw text and re-parses it on
    every read; `jsonb` is parsed once and can be indexed.
-   MySQL has a `JSON` type; index paths with generated columns or
    functional indexes.

------------------------------------------------------------------------

# 10. Full Worked Example

The tables from this guide, put together:

``` sql
CREATE TABLE users (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email      text NOT NULL UNIQUE,
  phone      text,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE products (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name        text   NOT NULL,
  price_paise bigint NOT NULL CHECK (price_paise >= 0),
  attrs       jsonb  NOT NULL DEFAULT '{}',
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE orders (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    bigint NOT NULL REFERENCES users (id),
  status     text   NOT NULL DEFAULT 'pending'
             CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled')),
  paid_at    timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX orders_user_id_idx ON orders (user_id);

CREATE TABLE order_items (
  order_id         bigint NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
  product_id       bigint NOT NULL REFERENCES products (id),
  qty              int    NOT NULL CHECK (qty > 0),
  unit_price_paise bigint NOT NULL CHECK (unit_price_paise >= 0), -- price at purchase
  PRIMARY KEY (order_id, product_id)
);
CREATE INDEX order_items_product_id_idx ON order_items (product_id);
```

`unit_price_paise` is the deliberate denormalization from Step 2: the
price the customer actually paid, which must not change when the
product price does.

------------------------------------------------------------------------

# 11. Schema Review Checklist

-   [ ] Every table has a surrogate `bigint` or UUID primary key?
-   [ ] Real-world identifiers (email, phone) are `UNIQUE`, not the PK?
-   [ ] Each fact lives in one table; any copy is deliberate and named?
-   [ ] Phones and codes are `text`, money is integer or `numeric`?
-   [ ] Moments are `timestamptz`, dates are `date`?
-   [ ] Columns are `NOT NULL` unless null has a real meaning?
-   [ ] `CHECK` for ranges and allowed values, paired with `NOT NULL`?
-   [ ] Every foreign key column has an index?
-   [ ] No comma-separated lists; many-to-many uses a join table?
-   [ ] One naming convention, no quoted identifiers?
-   [ ] `created_at` / `updated_at` on every table, trigger keeps it fresh?
-   [ ] JSONB only for optional, varying extras?

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. Why not use email as the primary key?** It can change, and a
primary key is copied into every child table as a foreign key. A change
means cascading updates everywhere. Use a surrogate id and keep email
`UNIQUE`.

**Q2. bigint identity or UUID?** bigint is smaller and ordered, best
when one database creates ids. UUIDs can be created anywhere and are not
guessable; prefer UUIDv7 over v4 for index locality. A common mix is a
bigint PK plus a public UUID.

**Q3. What is normalization and when would you denormalize?** Storing
each fact once (up to 3NF) to avoid update anomalies. Denormalize on
purpose for snapshots (price at purchase), read-heavy counters, or
reporting tables, with a clear owner that keeps copies in sync.

**Q4. The app already validates input. Why add database constraints?**
Scripts, workers, admin tools and manual fixes bypass the app. Only the
database sees every write, and a constraint cannot be forgotten in one
code path.

**Q5. How do you model students and courses?** A join table
`enrollments(student_id, course_id)` with FKs to both, a composite
primary key to stop duplicates, and an index on `course_id` for the
reverse lookup.

**Q6. When is JSONB the right choice?** For optional data whose shape
varies per row (product attributes, settings, raw payloads). Not for
fields you filter, join, or validate. Index hot paths with GIN or
expression indexes, and promote them to columns when they become core.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Pick the right keys       surrogate id, email UNIQUE
Normalize first           one fact, one place
Choose the right types    phones as text, real dates, no float money
Constraints in the DB     NOT NULL, UNIQUE, CHECK, FK
Many to many              join table, not '1,4,9'
Consistent naming         snake_case, table_id, _at
Timestamps everywhere     created_at, updated_at, timestamptz
Use JSONB wisely          extras, not core data
```

> **A good schema makes wrong data impossible to store, not just
> unlikely.**
