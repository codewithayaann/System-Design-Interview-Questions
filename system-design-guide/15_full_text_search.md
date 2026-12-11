<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Full-Text Search --- Step-by-Step Deep Dive

A practical guide to building a real search box on top of Postgres:
fast, ranked by relevance, safe against strange user input, forgiving
of typos, and showing the user why each result matched.

All SQL here is Postgres syntax and was run on Postgres 16 against a
`products` table with about 300,000 rows. The app example is Node.js
with the `pg` driver. MySQL, SQLite, Meilisearch and OpenSearch are
noted where they differ. The full Postgres setup is in Section 10.

The key principle:

> **Search matches words, not substrings. Parse the text once when you
> write it, index the words, and rank the matches, instead of scanning
> every row on every keystroke.**

``` mermaid
flowchart LR
    U["User types<br/>iphone case"] --> API["Search API<br/>trim + cap length"]
    API --> P["websearch_to_tsquery<br/>never throws"]
    P --> G[("GIN index<br/>on tsvector")]
    G --> R["ts_rank<br/>title A, body C"]
    R --> E{"Any results?"}
    E -->|yes| H["ts_headline<br/>top 20 only"]
    E -->|no| T["pg_trgm fallback<br/>typo match"]
    H --> OUT["JSON results"]
    T --> OUT
```

The 8 steps covered here:

``` text
1. Stop using LIKE '%x%'
2. Store a tsvector
3. Add a GIN index
4. Weight the fields
5. Rank the results
6. Parse user input safely
7. Handle typos
8. Highlight the matches
```

------------------------------------------------------------------------

# 1. Step 1 --- Stop Using LIKE '%x%'

`LIKE` and `ILIKE` compare characters. A search box needs to compare
words. That difference is the whole reason full-text search exists.

## 1.1 The Wrong Way

``` sql
SELECT id, title FROM products
WHERE title ILIKE '%phone%';
```

On 300,000 rows with no special index this was the plan:

``` text
Gather
  Workers Planned: 2
  ->  Parallel Seq Scan on products
        Filter: (title ~~* '%phone%'::text)
-- 87 ms on my laptop, and it grows with the table
```

Why it is slow: a normal B-tree index is sorted from the first
character. With a leading `%` Postgres does not know where to start,
so it reads every row.

Why it is wrong, even when it is fast enough:

-   No stemming: `'%phone%'` does not find "Phones" if you searched for
    "phones" and the row says "phone".
-   No ranking: every match is equal.
-   Substring noise: `'%cat%'` matches "education" and "category".
-   One field at a time: searching title and body means `OR`, which is
    slower again.

## 1.2 The Right Way

``` sql
SELECT id, title FROM products
WHERE search @@ websearch_to_tsquery('english', 'phone');
```

`search` is a `tsvector` column (Step 2) with a GIN index (Step 3). It
matches "phone", "phones" and "Phone" because both sides are reduced to
the same root word, `'phone'`.

One thing that surprises people: full-text search matched "Phone stand"
and a blog post that says "phones", but **not** "iPhone 15 case". The
word in that row is `iphone`, not `phone`. That is correct behaviour
for word search, and it is why Step 7 (trigrams) exists for partial and
misspelled words.

## 1.3 What Each Approach Is Good At

``` mermaid
flowchart TD
    Q{"What does the user<br/>type into the box?"} -->|"whole words<br/>(products, articles)"| FTS["Full-text search<br/>tsvector + GIN"]
    Q -->|"part of a code<br/>(SKU, email, order no.)"| TRG["pg_trgm<br/>ILIKE with GIN index"]
    Q -->|"exact value"| BT["B-tree<br/>WHERE sku = $1"]
    Q -->|"meaning, not words"| VEC["Vector search<br/>pgvector"]
    FTS --> SCALE{"Millions of docs,<br/>facets, many languages?"}
    SCALE -->|no| PG["Stay on Postgres"]
    SCALE -->|yes| ES["Meilisearch / OpenSearch"]
```

  Tool              Good for                               Cost
  ----------------- -------------------------------------- ---------------------------
  Postgres FTS      Up to a few million rows, one database No new system to run
  Meilisearch       Instant, typo-tolerant product search  A second store to sync
  OpenSearch        Huge data, facets, analytics           A cluster to operate
  pgvector          "Means the same" search                Embeddings for every row

You probably do not need a separate search engine yet. Move when
Postgres search is measurably too slow or you need features it lacks
(facets over many fields, per-language analyzers at scale, synonyms
managed by non-engineers).

------------------------------------------------------------------------

# 2. Step 2 --- Store a tsvector

A `tsvector` is the document already split into normalised words with
their positions. Make it once, when the row is written, not on every
search.

## 2.1 The Wrong Way

``` sql
SELECT id FROM products
WHERE to_tsvector('english', title || ' ' || body)
      @@ to_tsquery('english', 'phone');
```

Two problems:

1.  Every search re-parses every row's text. The CPU cost is paid on
    reads, which happen far more often than writes.
2.  `title || ' ' || body` is `NULL` when `body` is `NULL`. I tested a
    row with `body = NULL`: the joined text and its tsvector were both
    `NULL`, so that row can never be found, even by its title.

## 2.2 The Right Way

``` sql
ALTER TABLE products
  ADD COLUMN search tsvector
  GENERATED ALWAYS AS (
    to_tsvector('english', title || ' ' || coalesce(body, ''))
  ) STORED;
```

-   `GENERATED ... STORED` means Postgres computes it on every insert
    and update. It can never be out of date, and your app never writes
    it.
-   `coalesce(body, '')` keeps rows with no body searchable.
-   Adding a stored generated column rewrites the whole table under an
    `ACCESS EXCLUSIVE` lock. On a big, busy table, add a normal column,
    keep it in sync with a trigger, backfill in batches, then index.
    (See the zero-downtime migrations guide in this folder.)

What Postgres actually stores for the first test row:

``` text
'15':2A,9C 'case':3A,6C 'drop':10C 'iphon':1A,8C
'silicon':5C 'slim':4C 'test':11C
```

Words are lower-cased, stemmed ("iphone" becomes `iphon`, "tested"
becomes `test`), stop words like "for" are dropped, and each word keeps
its positions (and weight letters, see Step 4).

## 2.3 The Config Must Be Written Out

``` sql
-- ERROR: generation expression is not immutable
CREATE TABLE t1 (
  body text,
  s tsvector GENERATED ALWAYS AS (to_tsvector(body)) STORED
);
```

`to_tsvector(body)` uses the server's `default_text_search_config`,
which can change, so Postgres refuses it in a generated column or an
expression index. Always pass the config: `to_tsvector('english', ...)`.
The same rule applies to the query side: use the same config there, or
the stemmed words will not line up.

## 2.4 Choosing a Config

``` sql
SELECT to_tsvector('english', 'Running runners ran');
-- 'ran':3 'run':1 'runner':2
SELECT to_tsvector('simple',  'Running runners ran');
-- 'ran':3 'runners':2 'running':1
```

  Config              Use for
  ------------------- ------------------------------------------------
  `english` (etc.)    Normal prose in one language: stems and drops stop words
  `simple`            Names, codes, tags, mixed languages: lower-case only
  per-row language    Multilingual sites: store a `regconfig` column per row

Accents: `unaccent()` is not marked immutable, so this also fails with
"generation expression is not immutable":

``` sql
to_tsvector('english', unaccent(body))   -- ERROR in a generated column
```

The usual fix is a small immutable wrapper that names the dictionary.
I tested this, and both "cafe" and "café" then match "Café latte mug":

``` sql
CREATE EXTENSION IF NOT EXISTS unaccent;

CREATE FUNCTION immutable_unaccent(text) RETURNS text
LANGUAGE sql IMMUTABLE PARALLEL SAFE STRICT
RETURN public.unaccent('public.unaccent'::regdictionary, $1);

-- use immutable_unaccent(...) on both the document and the query
```

## 2.5 Tokenizer Surprises

The parser recognises some shapes as one token. `Node.js` is parsed as
a host name and stored as the single word `node.js`:

``` sql
SELECT to_tsvector('english', 'Node.js in Action');
-- 'action':3 'node.js':1
```

So a search for "node js" will not match the title "Node.js in Action"
by itself (in my test it matched only because the body said "node js").
If your catalogue is full of names like this, add the split form to the
document (for example a `keywords` column with "node js nodejs"), or
use the `simple` config for that field.

------------------------------------------------------------------------

# 3. Step 3 --- Add a GIN Index

A `tsvector` column without an index still makes `@@` read every row.

## 3.1 The Wrong Way

``` text
EXPLAIN SELECT id FROM products
WHERE search @@ to_tsquery('english', 'phone');

Gather
  Workers Planned: 2
  ->  Parallel Seq Scan on products
        Filter: (search @@ '''phone'''::tsquery)
```

## 3.2 The Right Way

``` sql
CREATE INDEX CONCURRENTLY products_search_idx
  ON products USING gin (search);
```

``` text
Bitmap Heap Scan on products
  Recheck Cond: (search @@ '''phone'''::tsquery)
  ->  Bitmap Index Scan on products_search_idx
        Index Cond: (search @@ '''phone'''::tsquery)
```

-   `CONCURRENTLY` builds without blocking writes. It cannot run inside
    a transaction block, and if it fails it leaves an `INVALID` index
    you must drop and build again.
-   Measure the size. On my 300k-row test table: table 117 MB, GIN on
    the tsvector 46 MB, trigram GIN on the title 13 MB.

## 3.3 How a GIN Index Finds Rows

GIN is an inverted index: for every word it keeps the list of rows that
contain it. A search looks up each word and combines the lists.

``` mermaid
flowchart LR
    subgraph IDX["GIN index: word -> row ids"]
        W1["case -> 1, 3"]
        W2["iphon -> 1, 3"]
        W3["phone -> 2, 3"]
        W4["lamp -> 14, 22, 30 ..."]
    end
    Q["iphone & case"] --> W1
    Q --> W2
    W1 --> AND["AND the two lists<br/>rows 1, 3"]
    W2 --> AND
    AND --> HEAP["Read only rows 1, 3<br/>from the table"]
```

## 3.4 GIN vs GiST

  Index     Lookup       Build and update     Notes
  --------- ------------ -------------------- -----------------------------
  GIN       Fast         Slower to update     The default for search
  GiST      Slower       Faster, smaller      Lossy: rechecks many rows

GIN collects new entries in a "pending list" (`fastupdate`) and merges
them later, so write-heavy tables need autovacuum to keep up. If
searches get slower after bulk inserts, check `gin_pending_list_limit`
and run `VACUUM` on the table.

## 3.5 The Common Word Trap

An index does not make every query cheap. A word that appears in a
large share of rows returns a huge list:

``` text
-- 'lamp' is in 37,500 of 300,000 rows
count(*) with @@             75 ms
ranked top 20 (ts_rank)      51 ms
```

Ranking has to score every match before it can pick the top 20. Ways
out: require at least one more word, show "too many results, add a
word", cache popular queries, or move to a search engine that ranks
inside the index (OpenSearch, Meilisearch).

------------------------------------------------------------------------

# 4. Step 4 --- Weight the Fields

A word in the title says much more about a row than the same word deep
in a description.

## 4.1 The Wrong Way

``` sql
to_tsvector('english', title || ' ' || body)
-- title and body count the same
```

A long blog post that mentions "iphone case" once competes with the
product actually called "iPhone 15 case".

## 4.2 The Right Way

``` sql
search tsvector GENERATED ALWAYS AS (
  setweight(to_tsvector('english', title), 'A') ||
  setweight(to_tsvector('english', coalesce(body, '')), 'C')
) STORED
```

Every word now carries a letter (`'case':3A,6C`). The ranking
functions use those letters, and the index is still one column.

  Weight   Default multiplier   Typical field
  -------- -------------------- -------------------------------
  A        1.0                  title, product name
  B        0.4                  tags, brand, category
  C        0.2                  body, description
  D        0.1                  comments, reviews, everything else

## 4.3 What Changed in My Test

Searching "iphone case" with normalisation 1 (Step 5):

  Row                       Unweighted   Weighted (A title, C body)
  ------------------------- ------------ ----------------------------
  iPhone 15 case            0.095        0.288
  Blog: choosing a case     0.061        0.142

The product was already first, but the gap doubled, which matters once
popularity or freshness boosts are mixed in.

## 4.4 More Things Weights Can Do

``` sql
-- Only match words in the title (weight A)
SELECT id, title FROM products
WHERE search @@ to_tsquery('english', 'case:A');

-- Use your own multipliers, in the order {D, C, B, A}
SELECT id, ts_rank('{0.1, 0.2, 0.4, 1.0}', search, q)
FROM products, websearch_to_tsquery('english', 'iphone case') q
WHERE search @@ q;
```

Tune the weights with a list of real queries from your logs and the
result you expected for each, not by feel.

------------------------------------------------------------------------

# 5. Step 5 --- Rank the Results

## 5.1 The Wrong Way

``` sql
SELECT id, title FROM products
WHERE search @@ q
ORDER BY id
LIMIT 20;
```

Oldest rows first. The best match can be on page 4.

## 5.2 The Right Way

``` sql
SELECT id, title, ts_rank(search, q, 1) AS r
FROM products,
     websearch_to_tsquery('english', 'iphone case') q
WHERE search @@ q
ORDER BY r DESC, id
LIMIT 20;
```

-   `ts_rank(search, q, 1)`: the `1` divides by `1 + log(length)`, so a
    huge document cannot win just by repeating words.
-   `id` as a tiebreaker gives a stable order, so the same row does not
    jump between pages.
-   For deep pages prefer keyset pagination on `(r, id)` over large
    `OFFSET`s.

## 5.3 ts_rank vs ts_rank_cd

  Function       Scores by                         Needs positions
  -------------- --------------------------------- -----------------
  `ts_rank`      How often the words appear        No
  `ts_rank_cd`   How close together they appear    Yes

In my test both put "iPhone 15 case" first (`ts_rank` 0.996 vs 0.602,
`ts_rank_cd` 0.6 vs 0.3). Use `ts_rank_cd` when phrase-like closeness
matters, for example article search.

Normalisation flags can be added together: `0` none, `1` log length,
`2` length, `4` mean distance between extents (only `ts_rank_cd`), `8`
unique words, `16` log unique words, `32` rank / (rank + 1).

## 5.4 Business Boosts

Text relevance is rarely the only signal. Multiply it by something you
trust, and keep the boost bounded so one viral item cannot drown out
relevance:

``` sql
ORDER BY ts_rank(search, q, 1)
         * (1 + ln(1 + sales_30d) / 10)
         * CASE WHEN in_stock THEN 1 ELSE 0.5 END DESC,
         id
```

## 5.5 How a Search Request Flows

``` mermaid
sequenceDiagram
    participant U as Browser
    participant A as Search API
    participant P as Postgres
    U->>A: GET /search?q=iphone case
    A->>A: trim, cap 200 chars, debounce on client
    A->>P: websearch_to_tsquery + @@ + ts_rank LIMIT 20
    P-->>A: 2 rows, ranked
    alt no rows
        A->>P: title % q (pg_trgm) LIMIT 20
        P-->>A: typo matches
    end
    A->>P: ts_headline on these rows only
    P-->>A: snippets with markers
    A->>A: escape HTML, turn markers into mark tags
    A-->>U: JSON results
```

------------------------------------------------------------------------

# 6. Step 6 --- Parse User Input Safely

People type spaces, quotes, ampersands, emoji and half a bracket.
None of it should become a 500.

## 6.1 The Wrong Way

``` sql
SELECT to_tsquery('english', 'node js');
-- ERROR:  syntax error in tsquery: "node js"
```

`to_tsquery` expects operators between words (`node & js`). Raw user
text with a space breaks it, and the search page returns 500.

## 6.2 The Right Way

``` sql
websearch_to_tsquery('english', $1)
```

What it produced in my tests:

  User typed              Query
  ----------------------- --------------------------------
  `node js`               `'node' & 'js'`
  `"node js" -java`       `'node' <-> 'js' & !'java'`
  `cat or dog`            `'cat' | 'dog'`
  `a & b | (c`            `'b' & 'c'` (junk ignored, no error)
  `the`                   empty, with a NOTICE, matches nothing

It never raises a syntax error, and it gives users the syntax they
already know from Google: quotes for a phrase, `or`, and `-word`.

## 6.3 The Four Parsers

  Function                  Input style          Throws on bad input
  ------------------------- -------------------- ---------------------
  `to_tsquery`              `node & js:*`        Yes
  `plainto_tsquery`         all words, AND       No
  `phraseto_tsquery`        exact phrase (`<->`) No
  `websearch_to_tsquery`    quotes, or, -not     No

Use `to_tsquery` only for queries your own code builds, such as prefix
search for autocomplete:

``` sql
-- 'iph' typed so far -> prefix match
SELECT id, title FROM products
WHERE search @@ to_tsquery('english', 'iph:*');
-- iPhone 15 case, Blog: choosing a case
```

If you build that string from user input, strip everything except
letters and digits first, then add `:*` yourself.

## 6.4 Input Edge Cases

``` mermaid
flowchart TD
    IN["raw q"] --> TR["trim, collapse spaces"]
    TR --> LEN{"length 0?"}
    LEN -->|yes| EMPTY["return empty list<br/>no DB call"]
    LEN -->|no| CAP["cut to 200 chars"]
    CAP --> PARSE["websearch_to_tsquery"]
    PARSE --> SW{"only stop words?<br/>(the, a, of)"}
    SW -->|yes| FB["trigram fallback<br/>or show a hint"]
    SW -->|no| RUN["run the search"]
```

-   Always pass the text as a bind parameter (`$1`). The parsers are
    safe, string building is not.
-   Cap the length. Very long queries make big trees and slow plans.
-   A query of only stop words ("the", "to be") becomes empty and
    matches nothing. Decide what to show instead.
-   Debounce on the client (250-300 ms) and cancel in-flight requests,
    or every keystroke becomes a query.
-   Add a `statement_timeout` for the search role so one bad query
    cannot hold a connection forever.

------------------------------------------------------------------------

# 7. Step 7 --- Handle Typos

## 7.1 The Wrong Way

``` sql
SELECT count(*) FROM products
WHERE search @@ websearch_to_tsquery('english', 'iphne case');
-- 0
```

One missing letter and the page says "no results". Users think the
item is out of stock.

## 7.2 The Right Way

``` sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX products_title_trgm
  ON products USING gin (title gin_trgm_ops);

SELECT title, similarity(title, 'iphne case') AS s
FROM products
WHERE title % 'iphne case'
ORDER BY s DESC
LIMIT 20;
-- iPhone 15 case | 0.53
```

A trigram is a run of three characters. `pg_trgm` compares how many
trigrams two strings share. "iphne case" shares enough with "iPhone 15
case" (0.53) to pass the default `%` threshold of 0.3, while "Phone
stand" scored only 0.045. The plan used the trigram index:

``` text
Bitmap Heap Scan on products
  Recheck Cond: (title % 'iphne case'::text)
  ->  Bitmap Index Scan on products_title_trgm
```

## 7.3 FTS First, Trigram Only When Empty

``` mermaid
flowchart LR
    Q["query"] --> F["Full-text search"]
    F --> C{"rows > 0?"}
    C -->|yes| SHOW["show FTS results"]
    C -->|no| T["title % query<br/>trigram index"]
    T --> D{"rows > 0?"}
    D -->|yes| DYM["show results +<br/>did you mean"]
    D -->|no| NONE["no results page<br/>suggest popular items"]
```

Why not always merge both? Trigram scores and `ts_rank` scores are on
different scales, and fuzzy matches add noise to good queries. Fall
back only when exact word search finds nothing (the full setup in
Section 10 does this in one SQL function).

## 7.4 Trigram Settings and Edge Cases

  Setting / function                   Default   Meaning
  ------------------------------------ --------- -----------------------------
  `pg_trgm.similarity_threshold`       0.3       Cut-off for `%`
  `pg_trgm.word_similarity_threshold`  0.6       Cut-off for `<%`
  `similarity(a, b)`                   ---       Whole-string score 0 to 1
  `word_similarity(a, b)`              ---       Best match of `a` inside `b`

-   Short queries (1-2 letters) have almost no trigrams. Do not fuzzy
    match them.
-   A trigram GIN index also speeds up `ILIKE '%x%'`. In my test the
    same `ILIKE '%phone%'` switched from a sequential scan to a bitmap
    index scan once `products_title_trgm` existed. That is the right
    tool for SKU and email substring search.
-   Index only short fields (title, name). Trigram indexes on long
    bodies get large.
-   Other options: `fuzzystrmatch` (`levenshtein`, `soundex`), a
    spell-check table of known words, or a search engine with built-in
    typo tolerance (Meilisearch, OpenSearch `fuzziness: AUTO`).

------------------------------------------------------------------------

# 8. Step 8 --- Highlight the Matches

## 8.1 The Wrong Way

``` sql
SELECT title, left(body, 200)
FROM products
WHERE search @@ q;
```

The matching words may be at character 900. The user sees a snippet
that does not explain the result and skips it.

## 8.2 The Right Way

``` sql
SELECT ts_headline('english', body, q, 'MaxFragments=2')
FROM top_20, q;
-- Slim silicone <b>case</b> for <b>iPhone</b> 15. Drop tested
```

-   Run it only on the rows you return (top 20). `ts_headline` re-parses
    the full text and does not use the index, so it is expensive.
-   Options I used: `MaxFragments`, `MaxWords`, `MinWords`, `StartSel`,
    `StopSel`.

## 8.3 ts_headline Does Not Escape HTML

This is the edge case that turns a search page into an XSS bug. I
passed text containing HTML through `ts_headline`:

``` text
input:  Tom & Jerry <img src=x onerror=alert(1)> phone
output: Tom & Jerry <img src=x onerror=alert(1)> <b>phone</b>
```

The `<img onerror>` tag came back untouched. If the UI renders the
snippet with `innerHTML` (or React's `dangerouslySetInnerHTML`), any
seller who writes a product description can run script in your users'
browsers.

The safe pattern: ask for plain-text markers, escape everything, then
turn only your markers into `<mark>`:

``` sql
ts_headline('english', body, q,
  'StartSel=[[[, StopSel=]]], MaxFragments=2, MaxWords=20, MinWords=5')
-- Tom & Jerry <img src=x onerror=alert(1)> [[[phone]]] case
```

``` js
function escapeHtml(s) {
  return s
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');
}

function toSafeSnippet(raw) {
  return escapeHtml(raw)
    .replaceAll('[[[', '<mark>')
    .replaceAll(']]]', '</mark>');
}
```

Pick markers that cannot appear in your data, or strip them from the
text on write.

## 8.4 Equivalents by Engine

  Engine         Highlighting
  -------------- ---------------------------------------------
  Postgres       `ts_headline`
  MySQL          none built in, do it in the app
  SQLite FTS5    `highlight()` and `snippet()`
  Meilisearch    `_formatted` with `attributesToHighlight`
  OpenSearch     `highlight` block in the query

------------------------------------------------------------------------

# 9. Common Search Bugs and Their Fix

  Symptom                                  Cause                                 Fix
  ---------------------------------------- ------------------------------------- -------------------------------------------
  Search slows down every month            `ILIKE '%x%'` or no GIN index         tsvector + GIN, check EXPLAIN
  Some rows never appear                   `NULL` in `title || body`             `coalesce(body, '')`
  "generation expression is not immutable" Config not given, or `unaccent()`     `to_tsvector('english', ...)`, wrapper fn
  500 on "node js"                         `to_tsquery` with raw input           `websearch_to_tsquery`
  "running" does not find "run"            `simple` config on one side           Same config for document and query
  Best match on page 4                     `ORDER BY id`                         `ORDER BY ts_rank(...) DESC, id`
  One typo gives zero results              Exact word match only                 `pg_trgm` fallback
  Script runs in search results            `ts_headline` output used as HTML     Markers + escape in the app
  Common words are slow                    Ranking 30k+ matches                  Need more words, cache, or a search engine

------------------------------------------------------------------------

# 10. The Full Postgres Setup

Run as-is on Postgres 16 (I ran it on a throwaway database with about
300,000 rows plus a few hand-written products):

``` sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE TABLE products (
  id    bigserial PRIMARY KEY,
  title text NOT NULL,
  body  text,
  -- Steps 2 + 4: stored, weighted tsvector (title A, body C)
  search tsvector GENERATED ALWAYS AS (
    setweight(to_tsvector('english', title), 'A') ||
    setweight(to_tsvector('english', coalesce(body, '')), 'C')
  ) STORED
);

-- Step 3: GIN index on the tsvector
CREATE INDEX products_search_idx ON products USING gin (search);
-- Step 7: trigram index for typos
CREATE INDEX products_title_trgm ON products USING gin (title gin_trgm_ops);

-- Steps 5-8: ranked search with typo fallback and snippets
CREATE OR REPLACE FUNCTION search_products(p_query text, p_limit int DEFAULT 20)
RETURNS TABLE (id bigint, title text, snippet text, score real, source text)
LANGUAGE sql STABLE AS $$
  WITH q AS (
    SELECT websearch_to_tsquery('english', left(trim(p_query), 200)) AS tsq
  ),
  fts AS (
    SELECT p.id, p.title, p.body, ts_rank(p.search, q.tsq, 1) AS score
    FROM products p, q
    WHERE p.search @@ q.tsq
    ORDER BY score DESC, p.id
    LIMIT p_limit
  ),
  fuzzy AS (
    SELECT p.id, p.title, p.body, similarity(p.title, p_query) AS score
    FROM products p
    WHERE NOT EXISTS (SELECT 1 FROM fts)
      AND p.title % p_query
    ORDER BY score DESC, p.id
    LIMIT p_limit
  )
  SELECT f.id, f.title,
         ts_headline('english', coalesce(f.body, ''), q.tsq,
           'StartSel=[[[, StopSel=]]], MaxFragments=2, MaxWords=20, MinWords=5'),
         f.score, 'fts'
  FROM fts f, q
  UNION ALL
  SELECT z.id, z.title, left(coalesce(z.body, ''), 160), z.score, 'fuzzy'
  FROM fuzzy z
  ORDER BY 4 DESC, 1;
$$;
```

What the function returned in my test:

``` text
search_products('iphone case')
  1 | iPhone 15 case        | fts   | 0.288
  3 | Blog: choosing a case | fts   | 0.142
search_products('iphne case')
  1 | iPhone 15 case        | fuzzy | 0.529
search_products('"node js" -java')
  4 | Node.js in Action     | fts   | 0.066
search_products('')     -> 0 rows, no error
search_products('the')  -> 0 rows, no error
```

The Node.js route (passes `node --check`; needs `express` and `pg`):

``` js
const express = require('express');
const { Pool } = require('pg');

const pool = new Pool();
const app = express();

function escapeHtml(s) {
  return s
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');
}

function toSafeSnippet(raw) {
  return escapeHtml(raw || '')
    .replaceAll('[[[', '<mark>')
    .replaceAll(']]]', '</mark>');
}

app.get('/search', async (req, res) => {
  const q = String(req.query.q || '').trim().replace(/\s+/g, ' ').slice(0, 200);
  if (q.length === 0) return res.json({ results: [] });

  try {
    const { rows } = await pool.query(
      'SELECT id, title, snippet, score, source FROM search_products($1, 20)',
      [q]
    );
    res.json({
      didYouMean: rows.length > 0 && rows[0].source === 'fuzzy',
      results: rows.map((r) => ({
        id: r.id,
        title: escapeHtml(r.title),
        snippet: r.source === 'fts' ? toSafeSnippet(r.snippet) : escapeHtml(r.snippet),
        score: r.score,
      })),
    });
  } catch (err) {
    console.error({ msg: 'search failed', q, err: err.message });
    res.status(503).json({ error: 'search unavailable' });
  }
});

app.listen(3000);
```

------------------------------------------------------------------------

# 11. Full-Text Search Checklist

-   [ ] No `LIKE '%x%'` on large text columns (or it is backed by a
    trigram index on a short field).
-   [ ] A stored, generated `tsvector` column with the config written
    out.
-   [ ] `coalesce()` on every nullable field in the tsvector.
-   [ ] GIN index on the tsvector, built `CONCURRENTLY`, confirmed with
    `EXPLAIN`.
-   [ ] Fields weighted: title A, tags B, body C or D.
-   [ ] `ORDER BY ts_rank(search, q, 1) DESC, id` with a `LIMIT`.
-   [ ] User text only goes through `websearch_to_tsquery`, as a bind
    parameter, trimmed and capped.
-   [ ] Empty and stop-word-only queries return an empty list, not an
    error.
-   [ ] `pg_trgm` fallback for typos, with a similarity cut-off.
-   [ ] `ts_headline` runs only on returned rows, and its output is
    escaped before it reaches HTML.
-   [ ] Client debounces input and cancels old requests.
-   [ ] Search role has a `statement_timeout`.
-   [ ] A list of real queries with expected top results, re-run after
    every ranking change.

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. Why is `LIKE '%phone%'` slow and how do you fix it?** A B-tree
index is ordered from the first character, so a leading wildcard gives
the planner nowhere to start and it scans the table. For word search,
store a `tsvector` and index it with GIN. For substring search on short
codes, use a `pg_trgm` GIN index, which can serve `ILIKE '%x%'`.

**Q2. What are `tsvector` and `tsquery`?** A `tsvector` is a document
reduced to normalised words with positions and optional weights. A
`tsquery` is the search reduced to the same normalised words joined by
`&`, `|`, `!` and `<->`. `@@` checks if the query matches the document.
Both must use the same text search config.

**Q3. GIN or GiST for full-text search?** GIN for most cases: faster
lookups, at the cost of slower updates and a bigger index. GiST is
smaller and faster to update but lossy, so it rechecks more rows.
Write-heavy tables with GIN need autovacuum to clear the pending list.

**Q4. How do you make title matches rank higher than body matches?**
Build the tsvector with `setweight(..., 'A')` for the title and `'C'`
for the body, joined with `||`, then rank with `ts_rank`. You can pass
your own weight array `{D, C, B, A}` to `ts_rank`.

**Q5. A user searching "node js" gets a 500. Why?** The code passes raw
text to `to_tsquery`, which needs operators between words and throws a
syntax error. Use `websearch_to_tsquery` (or `plainto_tsquery`) for
user input. They never throw on input.

**Q6. When would you move from Postgres search to Elasticsearch,
OpenSearch or Meilisearch?** When measured latency is too high on
common queries (ranking tens of thousands of matches), when you need
facets, synonyms, many languages or typo tolerance as first-class
features, or when search traffic should not load the main database.
The cost is a second system to keep in sync, usually through an outbox
or change data capture.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Stop using LIKE       '%x%' = Seq Scan; use @@ on a tsvector
Store a tsvector      GENERATED ALWAYS AS (to_tsvector('english', ...)) STORED
                      coalesce() nullable fields, write the config out
Add a GIN index       CREATE INDEX CONCURRENTLY ... USING gin (search)
Weight the fields     setweight(title,'A') || setweight(body,'C')
Rank the results      ORDER BY ts_rank(search, q, 1) DESC, id LIMIT 20
Parse user input      websearch_to_tsquery('english', $1), trim, cap 200
Handle typos          pg_trgm, gin_trgm_ops, title % q when FTS is empty
Highlight matches     ts_headline on top 20, markers, escape HTML in app
```

> **Good search is words, an index and a ranking, not a bigger
> `LIKE`.**
