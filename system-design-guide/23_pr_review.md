<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Reviewing a Pull Request --- Step-by-Step Deep Dive

A practical guide to code review: what to read first, which bugs a diff
hides, how to check them, and how to write comments that get fixed.

The JavaScript was run on Node 24, the refund SQL on a local Postgres 16,
and the plain `git` commands on a throwaway repository. Anything that was
not run (`gh`, Prettier, ESLint, GitHub settings) is marked.

The key principle:

> **A review answers one question: is this change correct and safe to
> merge? Let tools check style, and spend your attention on what tools
> cannot see.**

``` mermaid
flowchart LR
    A["Read the why"] --> B{"One purpose?"}
    B -->|No| C["Ask for a split"]
    B -->|Yes| D{"CI green?"}
    D -->|No| E["Wait for the author"]
    D -->|Yes| F["Run it"]
    F --> G["Failures, access, tests"]
    G --> H["Comment with labels"]
    H --> I["Approve or request changes"]
```

The 8 steps covered here:

``` text
1. Read the why first
2. Ask for small PRs
3. Let CI check style
4. Run the branch
5. Ask what can fail
6. Check who can call it
7. Read the tests too
8. Say what is blocking
```

------------------------------------------------------------------------

# 1. What a Review Is For

| Question | Who answers it best |
|---|---|
| Is the spacing right? | Formatter |
| Is a variable unused? | Linter |
| Do the types match? | Compiler or type checker |
| Do the known cases still work? | Tests in CI |
| Does this solve the right problem? | **Reviewer** |
| What happens when a call fails halfway? | **Reviewer** |
| May this user see this row? | **Reviewer** |
| Will we understand this in a year? | **Reviewer** |

If your comments are mostly about the top half of the table, the bottom
half is probably not being checked by anyone.

A good reading order:

1.  The description and the ticket.
2.  The list of changed files, to see the size and the risky areas.
3.  Migrations, public API and auth changes. They are the hardest to undo.
4.  The tests, because they show what the author thinks should happen.
5.  The main logic.
6.  Everything else.

------------------------------------------------------------------------

# 2. Step 1 --- Read the Why First

## 2.1 The Wrong Way

``` text
Title: fix
Description: (empty)
Files changed: 12
```

You can only check whether the code runs. You cannot check whether it
fixes the right thing, because nobody told you what the right thing is.

## 2.2 The Right Way

``` text
Why:  refunds were paid twice when a user double-clicked (ticket 812)
What: unique request key on refunds
Test: open an order, click Refund twice fast, see one refund row
Risk: adds a table constraint. Roll back by dropping it
```

Now "correct" has a meaning. Before you open the code, say the goal in one
line. If you cannot, ask. That question is the first review comment.

## 2.3 A Template

Save this as `.github/pull_request_template.md` and GitHub fills it into
every new pull request. (Not run here.)

``` md
## Why
<!-- What was broken or missing? Link the ticket. -->

## What changed
<!-- One or two lines. What should the reviewer read first? -->

## How to test
<!-- Exact steps, and what you should see. -->

## Risk
<!-- Migration? Config change? How do we roll back? -->
```

Keep it short. Authors stop filling in a template with 15 headings.

------------------------------------------------------------------------

# 3. Step 2 --- Ask for Small PRs

## 3.1 The Wrong Way

``` sh
git diff --shortstat main...
# 47 files changed, 2310 insertions(+)
```

A rename, a refactor and one real fix are mixed together. The fix is three
lines, and nobody finds them.

## 3.2 The Right Way

``` text
PR 1: rename Order to Purchase      no logic change
PR 2: move tax code to tax.js       same behaviour
PR 3: fix rounding in tax.js        review slowly
```

``` mermaid
flowchart TD
    A["Big PR: 47 files"] --> B["PR 1: rename<br/>skim it"]
    A --> C["PR 2: refactor<br/>tests must not change"]
    A --> D["PR 3: the fix<br/>read every line"]
    B --> C
    C --> D
    D --> E["Bug found later?<br/>Revert only PR 3"]
```

There is no magic number of lines. A 900-line generated file can be fine
and a 10-line change to a payment query can need an hour. "One purpose" is
a better rule than any line limit.

## 3.3 When You Cannot Split It

Ask the author for clean commits instead, and review one commit at a time.
These commands also shrink the noise. All of them were run on a test repo
with a rename, a re-indent and a one-line fix:

| Command | What it does | Result in the test |
|---|---|---|
| `git diff --no-renames --shortstat main...feat` | Rename shown as delete plus add | 34 added, 34 deleted |
| `git diff --shortstat main...feat` | Rename detected | 2 added, 2 deleted |
| `git diff -w --shortstat main...feat` | Also ignores whitespace | 1 added, 1 deleted |

Same change, three very different sizes. On GitHub, the "Hide whitespace"
option in the diff settings does the job of `-w`. Be careful with it in
Python and YAML, where indentation changes the meaning.

## 3.4 Two Dots or Three?

``` sh
git diff main..feat     # compares the two tips
git diff main...feat    # compares feat with the point where it branched
```

When `main` has moved on, the two-dot version also shows other people's
work, in reverse. In the test, a file added on `main` appeared as deleted
by the branch. Use three dots for review. GitHub's pull request view does
the same.

------------------------------------------------------------------------

# 4. Step 3 --- Let CI Check Style

## 4.1 The Wrong Way

``` text
line 12: use single quotes
line 19: add a semicolon
line 40: extra blank line
```

Fourteen comments later everyone feels the PR was reviewed. The missing
check on line 31 ships.

## 4.2 The Right Way

``` yaml
# .github/workflows/pr.yml  (not run here)
name: pr
on: pull_request
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npx prettier --check .
      - run: npx eslint .
      - run: npm test
```

Then make the check **required** in the branch rules for `main`. A check
that is not required is only a suggestion.

## 4.3 Lint Rules That Catch Real Bugs

| Rule | Catches |
|---|---|
| `no-floating-promises` (typescript-eslint) | A promise nobody waits for |
| `no-misused-promises` (typescript-eslint) | An async function passed to `forEach` |
| `eqeqeq` | `==` surprises |
| `array-callback-return` | A `map` or `filter` that forgets to return |

The first two need type information, so they only work in a TypeScript
aware setup. If the same comment appears in three reviews, turn it into a
rule and stop writing it.

------------------------------------------------------------------------

# 5. Step 4 --- Run the Branch

## 5.1 The Wrong Way

``` js
const items = [{ price: 200 }, { price: 50 }];
const total = items.reduce((sum, i) => sum + i.price);
// '[object Object]50'
```

It looks fine in a diff. Without a start value, `reduce` uses the first
**item** as `sum`, so it adds an object to a number. An empty cart is
worse: it throws a `TypeError`.

With one item the callback never runs, so the result is the item object
itself. That is why you try zero, one and many.

## 5.2 The Right Way

``` js
const total = items.reduce((sum, i) => sum + i.price, 0);
// two items: 250, empty cart: 0
```

``` sh
gh pr checkout 482        # not run here
npm ci && npm run dev

# without the gh tool (not run here):
git fetch origin pull/482/head:pr-482
git switch pr-482
```

**Safety:** running a branch runs its code on your machine, and `npm ci`
runs install scripts. For a PR from someone you do not know, read
`package.json` and the lockfile changes first, or use a container or a
cloud workspace with no secrets in it.

## 5.3 What to Try

| Input | Examples |
|---|---|
| Zero | Empty list, empty string, `null`, a missing field |
| One | A single item, the first page |
| Many | 1,000 rows, a very long name |
| Odd text | Emoji, an apostrophe, spaces at both ends |
| Odd timing | Double click, refresh in the middle, two tabs |
| Edges | Price 0, the last day of the month, another time zone |

You do not need to run every PR. A typo in a README does not need it. A
change to a screen, a query or a payment does.

------------------------------------------------------------------------

# 6. Step 5 --- Ask What Can Fail

## 6.1 The Wrong Way

``` js
items.forEach(async (i) => {
  await reserveStock(i);
});
await chargeCard(order);
```

`forEach` ignores the promises it gets back. In the test the order was
`charge, reserve, reserve`.

There is a second bug. When `reserveStock` throws, a `try/catch` around
the loop does **not** catch it. In the test the charge still happened and
the error came out as an unhandled rejection, which stops a Node process
by default.

## 6.2 The Right Way

``` js
for (const i of items) {
  await reserveStock(i);
}
await chargeCard(order);
```

``` mermaid
sequenceDiagram
    participant C as Checkout
    participant S as Stock
    participant P as Payment
    Note over C,P: forEach with async
    C->>S: reserve (nobody waits)
    C->>P: charge card
    S-->>C: out of stock, too late
    Note over C,P: for...of with await
    C->>S: reserve
    S-->>C: out of stock
    Note over C: error stops here, no charge
```

## 6.3 Is Promise.all Better?

``` js
await Promise.all(items.map((i) => reserveStock(i)));
await chargeCard(order);
```

It is faster and it does wait. But when one call fails, the others keep
running. In the test, one reservation failed after 5 ms and another still
completed at 30 ms, after the error was already handled.

| | Waits? | On failure |
|---|---|---|
| `forEach(async ...)` | No | Unhandled rejection |
| `for...of` with `await` | Yes, one at a time | Stops, earlier items stay reserved |
| `Promise.all` | Yes, together | Rejects at once, the others still finish |
| `Promise.allSettled` | Yes, together | Never rejects, you check each result |

None of them undo the items that were already reserved. So the next
review question is always "who cleans up?" If the stock lives in one
database, put all the reservations in one transaction.

## 6.4 What If It Runs Twice?

This is the refund bug from Step 1:

``` sql
-- Wrong: check, then insert
SELECT count(*) FROM refunds WHERE payment_id = 1;   -- 0
INSERT INTO refunds (payment_id, amount) VALUES (1, 500);
```

Two sessions running this at the same moment both saw 0, and the test
ended with **two** refund rows. A transaction at the default isolation
level did not help. Let the database refuse the second one:

``` sql
CREATE TABLE refunds (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  payment_id  bigint NOT NULL REFERENCES payments (id),
  request_key text   NOT NULL UNIQUE,
  amount      int    NOT NULL CHECK (amount > 0)
);

INSERT INTO refunds (payment_id, request_key, amount)
VALUES (1, 'k-1', 500)
ON CONFLICT (request_key) DO NOTHING
RETURNING id;
```

With two sessions at once there was one row. The one that lost gets no
`id` back, so the code knows not to pay again.

The key must be created **once per user action**, for example when the
page opens. If the server creates a new key for every request, each click
gets its own key and nothing is protected.

## 6.5 What If It Is Slow?

``` js
const res = await fetch(url, { signal: AbortSignal.timeout(3000) });
```

Tested against a server that never answers: it throws a `TimeoutError`.
Look for this on every outgoing call. After a timeout you do not know
whether the other side did the work, so a retry needs the same request
key.

``` mermaid
flowchart TD
    A["Every await in the diff"] --> B{"What if it fails?"}
    B --> B1["Who cleans up<br/>the earlier steps?"]
    A --> C{"What if it is slow?"}
    C --> C1["Is there a timeout?"]
    A --> D{"What if it runs twice?"}
    D --> D1["Is there a unique key?"]
```

------------------------------------------------------------------------

# 7. Step 6 --- Check Who Can Call It

## 7.1 The Wrong Way

``` js
// GET /invoices/:id
db.query('SELECT * FROM invoices WHERE id = ?', [req.params.id]);
```

The user is logged in, so it feels safe. Change the number in the URL and
you read another company's invoice. This is called IDOR (insecure direct
object reference), or broken object level authorization.

## 7.2 The Right Way

``` js
db.query(
  `SELECT * FROM invoices
   WHERE id = ? AND org_id = ?`,
  [req.params.id, req.user.orgId]
);
```

In the test, a user from company 10 asking for company 20's invoice got no
row. Return 404 for that, not 403, so you do not confirm that the invoice
exists.

``` mermaid
sequenceDiagram
    participant U as User of company 10
    participant A as API
    participant D as Database
    U->>A: GET /invoices/2
    A->>D: id = 2 AND org_id = 10
    D-->>A: no row
    A-->>U: 404
```

`org_id` must come from the session or a verified token. If the diff reads
it from the body or the query string, the check is useless.

## 7.3 Security Checklist for a Diff

| Look for | Ask |
|---|---|
| A new route | Is there a login check **and** an owner check? |
| `UPDATE` or `DELETE` by id | Is the owner in the `WHERE` too? |
| List, search and export routes | Are they filtered the same way? |
| Text joined into SQL | Why is it not a parameter? |
| `{ ...req.body }` saved to the database | Can a user set `role` or `price`? |
| The full row in a response | Does it include a password hash or a token? |
| A new package | Who maintains it, and do we need it? |
| A new log line | Does it print personal data or a token? |

A quick search of the added lines for secrets:

``` sh
git diff main...HEAD | grep -nE '^\+.*(password|secret|api[_-]?key|AKIA[0-9A-Z]{16})'
```

It found a planted key in the test. It is a rough filter that is case
sensitive and misses a lot, so also run a real scanner in CI. If a secret
was pushed, removing it in a new commit is not enough. Replace it.

------------------------------------------------------------------------

# 8. Step 7 --- Read the Tests Too

## 8.1 The Wrong Way

``` js
test('rejects a fake coupon', () => {
  try {
    applyCoupon('FAKE');
  } catch (e) {
    assert.ok(e);
  }
});
```

If `applyCoupon` accepts everything, nothing is thrown, no assert runs and
the test is green. This was checked against a broken version: it passed.

## 8.2 The Right Way

``` js
test('rejects a fake coupon', () => {
  assert.throws(() => applyCoupon('FAKE'), /invalid/);
});
```

The same broken version now fails. The `/invalid/` part matters too.
Without it, a typo that throws a `TypeError` would also count as a pass.

## 8.3 Break It on Purpose

``` mermaid
flowchart LR
    A["Tests are green"] --> B["Remove the new check<br/>in the code"]
    B --> C{"Run the tests"}
    C -->|Red| D["Good test<br/>undo your change"]
    C -->|Green| E["The test proves nothing<br/>blocking comment"]
```

It takes a minute. Change `<` to `<=`, delete an `if`, or return early.
Mutation testing tools such as Stryker do this automatically.

For a bug fix there is a neat version: put the new test on top of the old
code. It should fail. If it passes, it does not cover the bug.

## 8.4 Other Tests That Cannot Fail

| Pattern | Why it is weak |
|---|---|
| `assert.rejects(...)` without `await` | The test can end before the check does |
| Everything is mocked | You test the mock |
| `assert.ok(result)` | Any object or non-empty text passes |
| A snapshot updated in the same PR | Nobody checked what changed |
| `test.skip` or `test.only` left in | Tests silently do not run |
| An existing assert was edited | Is that a new rule, or hiding a bug? |

The last row deserves the most care. When a PR changes an old expected
value, ask why.

------------------------------------------------------------------------

# 9. Step 8 --- Say What Is Blocking

## 9.1 The Wrong Way

``` text
"This is wrong."
"Why did you do it like this?"
"hmm, not sure about this"
```

The author cannot tell a must-fix from a thought, so the PR sits there.

## 9.2 The Right Way

``` text
blocking: two clicks make two refunds, because the check and the
insert are separate. Could we add a unique request key?

question: is the 30 second timeout on purpose? The others use 3.

nit: rename d to days. Fine to merge without it.
```

| Label | Meaning | Author must |
|---|---|---|
| `blocking` | Wrong or unsafe to merge | Fix it, or show why it is fine |
| `question` | I do not understand yet | Answer, often with a code comment |
| `nit` | Small, a matter of taste | Nothing |

A useful blocking comment has three parts: **what** happens, **when** it
happens, and **an idea** for the fix.

## 9.3 Approve, Comment or Request Changes?

``` mermaid
stateDiagram-v2
    [*] --> InReview
    InReview --> ChangesRequested: blocking comment
    InReview --> Approved: only nits left
    ChangesRequested --> InReview: author pushes a fix
    Approved --> Merged: CI green
    Merged --> [*]
```

-   Only nits left? Approve. Do not hold a PR for another round.
-   If you request changes, come back quickly. Depending on the branch
    rules, your review can block the merge until you do.
-   After two rounds on the same thread, have a call. Then write the
    decision in the PR so others can find it.
-   If you do not know an area, say so: "I checked the API part, someone
    else should look at the migration."

## 9.4 The Second Round

When the author force-pushes, you want to see only what changed since your
last look:

``` sh
git tag reviewed                     # when you finish round 1
# ... the author amends and force-pushes, you fetch ...
git range-diff main reviewed feat    # compares the two versions
```

In the test it marked the three untouched commits with `=` and showed only
the rewritten one. Many teams simply ask authors not to force-push while a
review is open, and squash at merge time.

## 9.5 If You Are the Author

-   Review your own diff first. You will find the leftover `console.log`.
-   Answer every blocking comment, with a commit or with a reason.
-   Put the explanation in the code when a reviewer was confused. The next
    reader will not see the PR thread.
-   A comment about the code is not a comment about you.

------------------------------------------------------------------------

# 10. Reviewing AI-Written Code

The same 8 steps apply. A few things need extra attention, because the
code usually looks tidy:

-   **Does it exist?** Check new package names and API options in the real
    documentation. An invented package name can be registered by an
    attacker.
-   **Do the tests repeat the code?** Tests written from the code confirm
    what it does, not what it should do. Compare them with the ticket.
-   **Is it more than was asked?** Ask for the extra parts to be removed.
-   **Can the author explain it?** Whoever opens the PR owns the code.

An AI reviewer is a useful first pass. It does not know what your team
agreed last week, so it does not replace the approval.

------------------------------------------------------------------------

# 11. The PR Review Checklist

Copy this into your team's docs.

**Before the code**
- [ ] I can say in one line what problem this PR solves
- [ ] It has one purpose. If not, I asked for a split
- [ ] CI is green, so I am skipping style

**The code**
- [ ] I ran it, or I know why this change does not need it
- [ ] I tried zero, one and many
- [ ] For every `await`: what if it fails, is slow, or runs twice?
- [ ] No async callback inside `forEach`
- [ ] Outgoing calls have a timeout
- [ ] Every route that takes an id checks the owner too
- [ ] The owner comes from the session, not from the request
- [ ] No text is joined into SQL
- [ ] No secrets in the diff, no personal data in new logs
- [ ] Old code still works while a migration is running

**The tests**
- [ ] The test goes red when I break the code
- [ ] There is a failure case, not only the happy path
- [ ] A bug fix has a test that fails on the old code
- [ ] No old assert was changed without a reason

**The comments**
- [ ] Each one says blocking, question or nit
- [ ] Each blocking one says what, when and an idea
- [ ] I replied within one working day
- [ ] Only nits left, so I approved

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. How do you review a pull request?** I read the ticket first so I
know what correct means. Then I check the size, wait for CI, and run the
branch if behaviour changed. In the code I look at failures, access and
tests. I label each comment so the author knows what must change.

**Q2. You get a PR with 2,000 changed lines. What do you do?** I ask for a
split by purpose: renames, refactors and behaviour in separate PRs. If it
cannot be split, I ask for clean commits and review them one by one, or we
walk through it together.

**Q3. Why is `forEach` with an async callback a bug?** `forEach` ignores
the returned promises. The next line runs before the work is done, and an
error becomes an unhandled rejection instead of reaching the `catch`. Use
`for...of` with `await`, or `Promise.all` with `map`.

**Q4. All tests pass. How do you know they are good?** I break the code on
purpose. If I remove the check and the test stays green, it proves
nothing. For a bug fix, the new test must fail on the old code.

**Q5. How do you stop a double refund?** Not with a check before the
insert, because two requests can both pass the check. I use a unique
request key in the database, created once per user action. The second
insert finds a conflict and does nothing.

**Q6. You and the author disagree. What now?** I separate facts from
taste. If I can show an input that breaks it, it is blocking. If it is
taste, the author decides. If it is a design question and two rounds did
not settle it, we talk and write the decision in the PR.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Goal                 say it in one line before reading code
Size of a branch     git diff --shortstat main...feat   (three dots)
Hide re-indents      git diff -w main...feat
Get a PR locally     git fetch origin pull/482/head:pr-482
Second round         git range-diff main reviewed feat
Style                formatter and linter in CI, required check
Try                  zero, one, many, double click
Every await          fails? slow? runs twice?
Async loop           for...of + await, never forEach
Timeout              fetch(url, { signal: AbortSignal.timeout(3000) })
Runs twice           UNIQUE request_key + ON CONFLICT DO NOTHING
Access               WHERE id = ? AND org_id = ?   (org from session)
Good test            red when you break the code
Labels               blocking / question / nit
Only nits left       approve
```

> **Know the goal, run the change, ask what can fail and who can call it,
> then say clearly what must be fixed.**
