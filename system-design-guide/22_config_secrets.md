<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Config and Secrets --- Step-by-Step Deep Dive

A practical guide to handling configuration and secrets in a backend:
where they live, how they reach the app, how to change them without an
outage, and what to do when one leaks.

The Node code was run on Node 24, the SQL on a local Postgres 16, and the
git commands on a throwaway repository. Anything that was not run (secret
managers, Kubernetes, Docker, gitleaks, `git filter-repo`) is marked.

The key principle:

> **The build is the same everywhere. Only the config changes. A bad
> config must stop the deploy, and a leaked secret must be replaceable in
> minutes.**

``` mermaid
flowchart LR
    G["Git repo<br/>code and .env.example"] --> B["One build"]
    B --> D["dev"]
    B --> S["staging"]
    B --> P["prod"]
    M["Secret manager"] --> P
    M --> S
    E["Local .env<br/>never committed"] --> D
```

The 8 steps covered here:

``` text
1. Move config out of code
2. Validate at startup
3. Parse the types
4. Keep .env out of git
5. Use a secret manager
6. One key per service
7. Rotate with two keys
8. Leaked? Revoke first
```

------------------------------------------------------------------------

# 1. Code, Config or Secret?

Sort every value into one of three groups first. Each group has a
different home.

| | Code | Config | Secret |
|---|---|---|---|
| Example | Tax formula, routes | Timeout, log level, API URL | DB password, signing key |
| Changes per environment? | No | Yes | Yes |
| Can the whole team see it? | Yes | Yes | No |
| Lives in | Git | Env vars, or per-environment files in git | Secret manager |
| If it becomes public | Usually fine | Usually fine | Replace it now |

Two quick tests:

-   **Is it config?** Would dev and prod need different values? If not,
    keep it as a constant in the code. Too many settings are a problem
    too, because every one is a value that can be wrong.
-   **Is it a secret?** If a stranger had it, could they do something you
    would have to undo? A connection string with a password in it is a
    secret, even though it looks like a URL.

**The frontend has no secrets.** Vite puts `VITE_*` variables and Next.js
puts `NEXT_PUBLIC_*` variables into the JavaScript that every visitor
downloads. Only put public values there.

------------------------------------------------------------------------

# 2. Step 1 --- Move Config Out of Code

## 2.1 The Wrong Way

``` js
// db.js
const url = 'postgres://app:pw@prod-db/shop';
const db = new Pool({ url });
```

Someone runs a cleanup script on a laptop and it deletes rows in
production. The password is also in every clone of the repository.

This is the same mistake in a different shape:

``` js
const url = process.env.DATABASE_URL || 'postgres://app:pw@prod-db/shop';
```

Forget the variable once and you are on production. A fallback should be
harmless, or there should be no fallback.

## 2.2 The Right Way

``` js
// db.js
const { loadConfig } = require('./config');
const config = loadConfig();
const db = new Pool({ connectionString: config.databaseUrl.reveal() });
```

One file reads `process.env`. Everything else imports the parsed config.
The full `config.js` is in Section 10.

## 2.3 Avoid `if (env === 'prod')`

``` js
// Wrong: behaviour is spread over the code
if (process.env.NODE_ENV === 'production') sendRealEmail();

// Right: one setting per behaviour
if (config.emailEnabled) sendRealEmail();
```

With the first version, staging can never behave like production, so the
production path is first tested by your customers. Also keep `NODE_ENV`
for libraries (`development`, `production`, `test`) and use your own
`APP_ENV` for `dev`, `staging` and `prod`.

## 2.4 Which Value Wins?

In Node, a variable that already exists in the environment wins over the
`.env` file. In the test, the shell had `A=shell` and the file had
`A=file`:

``` text
$ A=shell node --env-file=x.env -p 'process.env.A'
shell
```

So if your `.env` change "does nothing", check whether your shell already
exports that name.

------------------------------------------------------------------------

# 3. Step 2 --- Validate at Startup

## 3.1 The Wrong Way

``` js
app.listen(3000);
// 6 hours later, on the first login:
jwt.sign(user, process.env.JWT_SECRET); // undefined
```

The deploy looked green because the health check never touched the
missing value.

## 3.2 The Right Way

Check everything before opening the port, and report **all** problems at
once. Otherwise you fix one variable per deploy.

``` text
Bad config:
- APP_ENV is missing
- DATABASE_URL is missing
- JWT_SECRET: must be at least 32 characters
- TIMEOUT_MS: must be a whole number from 1 to 60000
- DEBUG: must be true or false
```

That is real output from the code in Section 10. It names each variable
and never prints the value, because startup errors end up in log tools
that many people can read.

``` mermaid
sequenceDiagram
    participant D as Deploy
    participant N as New version
    participant O as Old version
    D->>N: start
    N->>N: load and check config
    alt config is valid
        N->>D: ready
        D->>O: stop
    else something is missing
        N->>D: exit code 1
        Note over O: keeps serving users
    end
```

This only protects you if the platform waits for the new version to be
ready before it stops the old one. In Kubernetes that is a rolling update
with a readiness probe.

## 3.3 What to Check at Boot

| Check at boot | Leave to the readiness probe |
|---|---|
| Is it present and not empty? | Can I reach the database? |
| Right type and range? | Is the cache up? |
| Is the key long enough? | Is the payment provider answering? |
| Do two settings contradict each other? | |

Do not exit because another service is briefly down. If you do, one short
database restart turns into a crash loop across every app that uses it.

## 3.4 Libraries

| Library | Language | Note |
|---|---|---|
| Zod | TypeScript, Node | Good if you already validate requests with it |
| envalid | Node | Small, made for env vars |
| pydantic-settings | Python | A separate package since Pydantic v2 |
| `@ConfigurationProperties` with `@Validated` | Java, Spring Boot | Checked while the app starts |

**Zod trap:** `z.coerce.boolean()` uses JavaScript truthiness, so the text
`"false"` becomes `true`. Compare the text yourself, or use
`z.stringbool()` in Zod 4. (Not run here.)

------------------------------------------------------------------------

# 4. Step 3 --- Parse the Types

## 4.1 The Wrong Way

``` js
// DEBUG=false
if (process.env.DEBUG) showErrors(); // runs, 'false' is a non-empty string
```

## 4.2 What JavaScript Really Does

Every line here was checked in Node 24:

| Env value | Code | Result |
|---|---|---|
| `false` | `Boolean('false')` | `true` |
| `0` | `Boolean('0')` | `true` |
| empty | `Number('')` | `0` |
| not set | `Number(undefined)` | `NaN` |
| `5s` | `Number('5s')` | `NaN` |
| `5s` | `parseInt('5s')` | `5`, the unit is silently dropped |

The empty one is easy to miss. `TIMEOUT_MS=` in a file is **not** the same
as leaving it out, and `Number('')` turns it into a timeout of 0.

A bad number is worse in a timer. `setTimeout(fn, NaN)` and
`setTimeout(fn, 2 ** 31)` both fire after 1 ms, with only a warning. A
"retry every 30 days" job becomes a tight loop.

## 4.3 The Right Way

``` js
function bool(raw) {
  if (raw === 'true') return true;
  if (raw === 'false') return false;
  throw new Error('must be true or false');
}
```

A typo like `flase` now stops the boot, instead of quietly picking a side.

## 4.4 Rules That Save Time

-   Put the unit in the name: `TIMEOUT_MS`, `MAX_UPLOAD_MB`.
-   Give numbers a minimum and a maximum.
-   Use positive names. `CACHE_ENABLED=false` is easier to read than
    `DISABLE_CACHE=false`.
-   Use a fixed list for modes such as `APP_ENV`.
-   Trim values read from files. Most editors add a newline at the end,
    and a password with a newline fails with a confusing login error.

Other languages have the same trap. In Python, `bool("false")` is `True`.
In Go, `os.Getenv` returns an empty string for a missing variable, so use
`os.LookupEnv` when you must tell the two apart.

------------------------------------------------------------------------

# 5. Step 4 --- Keep .env Out of Git

## 5.1 The Wrong Way

``` sh
echo .env >> .gitignore
git ls-files .env
# .env      <- still tracked
```

`.gitignore` only affects files that git is not tracking yet. If `.env`
was committed once, every later edit is committed too.

## 5.2 The Right Way

``` sh
git rm --cached .env          # stop tracking, keep the local file
git commit -m "Stop tracking .env"
git ls-files .env             # empty
```

When teammates pull this commit, git deletes **their** `.env`, because for
git the file was removed. Tell them to copy it first.

And the old value is still in the history:

``` sh
git log -p --all -S supersecret -- .env
# -DB_PASSWORD=supersecret
# +DB_PASSWORD=supersecret
```

So if it was ever pushed, go to Step 8 and treat it as leaked.

## 5.3 A Better .gitignore

``` text
.env
.env.*
!.env.example
```

Checked with `git check-ignore`: `.env` and `.env.production` are ignored
and `.env.example` is not.

Commit `.env.example` with names and safe local values only:

``` sh
APP_ENV=dev
DATABASE_URL=            # ask for access in the secret manager
JWT_SECRET=              # openssl rand -hex 32
TIMEOUT_MS=5000
DEBUG=false
```

## 5.4 Block It Before It Is Pushed

``` mermaid
flowchart LR
    A["git commit"] --> B{"Pre-commit scan"}
    B -->|"secret found"| X["Blocked on the laptop"]
    B -->|"clean"| C["git push"]
    C --> D{"Push protection"}
    D -->|"known key format"| Y["Blocked by the host"]
    D -->|"clean"| E["CI scan"]
    E --> F["Merge"]
```

| Layer | Catches | Misses |
|---|---|---|
| Pre-commit hook (gitleaks) | Most mistakes, earliest | Anyone who skips the hook |
| Host push protection | Known key formats | A plain password |
| CI scan | People without the hook | It is already pushed, so rotate |

## 5.5 Git Is Not the Only Place

-   **Docker images:** `COPY . .` copies `.env` into the image unless
    `.dockerignore` excludes it. Values passed with `ARG` or `ENV` can be
    read from the image history or its config. For a build-time token use
    `RUN --mount=type=secret`.
-   **CI logs:** `set -x` or a debug `env` step can print secrets.
-   **Error trackers:** some attach environment variables or local
    variables to a crash report. Check the scrubbing settings.

------------------------------------------------------------------------

# 6. Step 5 --- Use a Secret Manager

## 6.1 The Wrong Way

``` text
# Slack, #backend, 10:42 AM
prod.env (1 KB)
DB_PASSWORD=supersecret
```

You cannot take a copy back, and nobody can say who has one.

## 6.2 The Right Way

``` js
const { readFileSync } = require('node:fs');
const password = readFileSync('/run/secrets/db_password', 'utf8').trim();
```

The platform puts the secret in a file and the app reads it at startup.
`config.js` in Section 10 supports this with the `_FILE` convention: set
`JWT_SECRET_FILE=/run/secrets/jwt` instead of `JWT_SECRET`.

``` mermaid
sequenceDiagram
    participant A as App
    participant I as Platform identity
    participant S as Secret manager
    participant L as Access log
    A->>I: who am I?
    I-->>A: short-lived token
    A->>S: read prod/api/db_password
    S->>S: is this app allowed?
    S->>L: api read db_password
    S-->>A: the value
```

**"What protects the password to the secret manager?"** On a cloud
platform, nothing you store. The machine or pod gets an identity from the
platform (an IAM role or a workload identity) and uses that to ask. If
your setup needs a long-lived key to fetch the other keys, you moved the
problem instead of solving it.

## 6.3 Env Var, File or API Call?

| | Env var | Mounted file | API call from the app |
|---|---|---|---|
| Setup | Easiest | Easy | SDK and permissions |
| Child processes get it | Yes, by default | Only if they can read the file | No |
| Changes without a restart | No | Yes, if the app reads it again | Yes, with a refresh |
| Shows up in a full env dump | Yes | No | No |
| If the manager is down | Running apps are fine | Running apps are fine | Needs a cache |

Env vars are a fair choice for many teams. Files are a better default for
the most sensitive values.

## 6.4 Kubernetes Notes

These come from how Kubernetes works and were not run here.

-   A `Secret` is base64, which is encoding and not encryption. Turn on
    encryption at rest and restrict who can read Secrets.
-   Anyone who can create a pod in a namespace can mount that namespace's
    Secrets.
-   A Secret used as an env var does not change until the pod restarts. A
    mounted volume updates after a short delay, but a `subPath` mount does
    not.
-   Do not commit a plain `Secret` manifest. Use External Secrets, Sealed
    Secrets or SOPS.

## 6.5 Which One?

| Option | Good fit |
|---|---|
| AWS, GCP or Azure's own service | You already run on that cloud |
| HashiCorp Vault | Several clouds, or short-lived database users |
| Doppler, Infisical, 1Password | Small teams, fast setup |
| SOPS with a cloud KMS key | You want encrypted files in git |

Do not call the manager on every request. Read at startup, cache in
memory, and refresh every few minutes if you need live rotation.

------------------------------------------------------------------------

# 7. Step 6 --- One Key Per Service

## 7.1 The Wrong Way

``` sh
# api, worker and reports all use:
DB_USER=postgres
DB_PASSWORD=supersecret
```

A bug in the reports service can now drop every table, and changing the
password breaks three services at once.

## 7.2 The Right Way

``` mermaid
flowchart LR
    A["api"] -->|"api_a"| O[("orders")]
    A -->|"api_a"| U[("users")]
    W["worker"] -->|"worker_a"| O
    R["reports"] -->|"reports_a<br/>read only"| O
    R -.->|"permission denied"| U
```

Put the permissions on a group role that cannot log in, then give that
group to **two** logins. You will need the second one in Step 7.

``` sql
-- The permissions live on a group role that cannot log in
CREATE ROLE reports_read NOLOGIN;
GRANT USAGE ON SCHEMA public TO reports_read;
GRANT SELECT ON orders TO reports_read;

-- Two logins share it, so one can be replaced while the other works
CREATE ROLE reports_a LOGIN IN ROLE reports_read CONNECTION LIMIT 10;
CREATE ROLE reports_b LOGIN IN ROLE reports_read CONNECTION LIMIT 10;
```

Result on Postgres 16, logged in as `reports_a`:

| Statement | Result |
|---|---|
| `SELECT * FROM orders` | works |
| `SELECT * FROM users` | `permission denied for table users` |
| `DELETE FROM orders` | `permission denied for table orders` |
| `DROP TABLE orders` | `must be owner of table orders` |
| `CREATE TABLE z (i int)` | `permission denied for schema public` |

## 7.3 Edge Cases

-   **New tables are not included.** A table created after the grant gave
    `permission denied` in the test. Add the grant in the same migration,
    or use `ALTER DEFAULT PRIVILEGES`.
-   **Postgres 14 and older:** every user can create tables in the
    `public` schema. Run `REVOKE CREATE ON SCHEMA public FROM PUBLIC`.
-   **Migrations need more rights** than the app. Use a separate user for
    them, so the app never owns its tables.
-   **MySQL** has roles since 8.0:
    `GRANT SELECT ON shop.orders TO 'reports_read'`. (Not run here.)
-   **API keys:** use restricted keys where the provider has them, and
    separate keys for test and live.

------------------------------------------------------------------------

# 8. Step 7 --- Rotate With Two Keys

## 8.1 The Wrong Way

``` js
// JWT_SECRET changed from old to new, then deployed
verify(token, process.env.JWT_SECRET); // every old token: invalid signature
```

Everyone is logged out at once. After that happens, nobody wants to
rotate again.

## 8.2 The Right Way, in Three Deploys

"Sign with new, accept both" has a gap that is easy to miss. During a
rolling deploy, some servers still run the old config. If a new server
signs with the new key, an old server rejects that token. So first teach
**every** server to accept the new key, and only then sign with it.

``` mermaid
flowchart LR
    S0["Start<br/>sign k1<br/>accept k1"] --> S1["Deploy 1<br/>sign k1<br/>accept k1, k2"]
    S1 --> S2["Deploy 2<br/>sign k2<br/>accept k1, k2"]
    S2 --> W["Wait for the longest<br/>token lifetime"]
    W --> S3["Deploy 3<br/>sign k2<br/>accept k2"]
```

The test covered each pair of neighbours in this chain:

| Token signed by | Checked by | Result |
|---|---|---|
| Deploy 2 (k2) | Start (k1 only) | rejected, this is the gap |
| Deploy 2 (k2) | Deploy 1 (k1, k2) | accepted |
| Deploy 1 (k1) | Deploy 2 (k1, k2) | accepted |
| Deploy 1 (k1) | Deploy 3 (k2 only) | rejected, so wait first |

``` js
// Deploy 1
createKeyring({ k1: OLD, k2: NEW }, 'k1');
// Deploy 2
createKeyring({ k1: OLD, k2: NEW }, 'k2');
// Deploy 3
createKeyring({ k2: NEW }, 'k2');
```

Each signature carries a key id (`k1` or `k2`), so the server picks the
right key directly. JWT has a standard header for this, called `kid`.
Treat `kid` as untrusted input: look it up in your own fixed list, and
never use it as a file path or in a query.

In real apps use a maintained JWT library and pin the algorithm. The code
here shows the idea with a plain HMAC.

## 8.3 Rotating a Database Password

A Postgres role has one password, so "accept both" does not work with one
user. That is why Step 6 created two logins:

``` text
1. The app runs as reports_a
2. Set a new password on reports_b
3. Switch the app to reports_b and deploy
4. Check that reports_a has no connections left
5. Disable reports_a until the next rotation
```

**Disabling a login does not end its open sessions.** In the test,
`ALTER ROLE reports_a NOLOGIN` blocked new logins, but a session that was
already open kept running queries. After a leak, end those too:

``` sql
ALTER ROLE reports_a NOLOGIN;

SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE usename = 'reports_a';
```

Set passwords with `\password reports_b` in psql, not with a typed
`ALTER ROLE ... PASSWORD '...'`. The typed version can end up in the
server log and in your psql history.

MySQL 8.0.14 and newer can keep two passwords on one user with
`ALTER USER ... RETAIN CURRENT PASSWORD`. (Not run here.)

## 8.4 When to Rotate

| Event | How fast |
|---|---|
| Leak, or you suspect one | Now |
| Someone with access leaves | Same day |
| Normal schedule | For example every 90 days, automated |

Better than rotating is having nothing to rotate. Short-lived
credentials, such as IAM database logins or Vault's dynamic users, expire
by themselves.

**Encryption keys are different.** If you delete an old encryption key,
the data it protected is gone. Keep old keys for reading until all data
has been encrypted again.

------------------------------------------------------------------------

# 9. Step 8 --- Leaked? Revoke First

## 9.1 The Wrong Way

``` sh
git rm .env
git commit -m "remove env"
git push
```

The key is still in the history, and it still works. Bots watch public
repositories all the time, so assume that it was copied.

## 9.2 The Right Way

``` mermaid
flowchart TD
    A["Secret found in a public place"] --> B{"Will revoking it<br/>stop production?"}
    B -->|"No"| C["Revoke now"]
    B -->|"Yes"| D["Create and deploy<br/>a new key at once"]
    D --> C
    C --> E["End open sessions"]
    E --> F["Read the access logs"]
    F --> G{"Was it used?"}
    G -->|"Yes"| H["Security incident:<br/>find what was touched"]
    G -->|"No sign of it"| I["Clean up the history"]
    H --> I
    I --> J["Fix how it leaked"]
```

| When | Do | Why |
|---|---|---|
| Minute 0 | Revoke, or replace and then revoke | The copy becomes useless |
| Next | Deploy the new key everywhere | Bring the service back |
| Then | Read access logs from the first exposure until now | Know whether it was used |
| Then | Look for new users, keys or servers | Attackers create a second way in |
| Last | Clean the history, if it is worth it | Tidy, but not the fix |

If revoking stops payments, that is still often the right call for an
admin key. Decide who may make that decision **before** it happens.

## 9.3 Is Rewriting History Worth It?

`git filter-repo` can remove the file from every commit (not run here).
But commit ids change, everyone has to clone again, and forks, clones and
cached pages keep the old copy. Once the key is revoked, the text in the
history is harmless. Rewrite it for personal data or a file that cannot be
revoked.

## 9.4 A Private Repo Is Still a Leak

Everyone with read access, every CI job and every old laptop has a copy.
Rotate it as well. You can plan it for today instead of this minute.

------------------------------------------------------------------------

# 10. Full Working Code

Run on Node 24 with `node --test`, 8 out of 8 tests passed. No packages
needed.

## 10.1 config.js

``` js
// config.js: the only file that reads process.env
const { readFileSync } = require('node:fs');
const { inspect } = require('node:util');

// Wraps a secret so logging the config by accident prints [redacted]
class Secret {
  #value;
  constructor(value) { this.#value = value; }
  reveal() { return this.#value; }
  toString() { return '[redacted]'; }
  toJSON() { return '[redacted]'; }
  [inspect.custom]() { return '[redacted]'; }
}

// NAME_FILE (a mounted file) or NAME. Setting both is an error.
function read(env, name) {
  const file = env[`${name}_FILE`];
  if (file && env[name]) throw new Error(`set ${name} or ${name}_FILE, not both`);
  if (!file) return env[name] || undefined; // '' counts as missing
  try {
    return readFileSync(file, 'utf8').trim() || undefined;
  } catch (err) {
    throw new Error(`${name}_FILE cannot be read (${err.code})`);
  }
}

const parse = {
  bool(raw) {
    if (raw === 'true') return true;
    if (raw === 'false') return false;
    throw new Error('must be true or false');
  },
  int: (min, max) => (raw) => {
    const n = Number(raw);
    if (!/^-?\d+$/.test(raw) || n < min || n > max) {
      throw new Error(`must be a whole number from ${min} to ${max}`);
    }
    return n;
  },
  oneOf: (...allowed) => (raw) => {
    if (!allowed.includes(raw)) throw new Error(`must be one of ${allowed.join(', ')}`);
    return raw;
  },
  secret: (minLength) => (raw) => {
    if (raw.length < minLength) throw new Error(`must be at least ${minLength} characters`);
    return new Secret(raw);
  },
};

const SCHEMA = {
  appEnv:      { name: 'APP_ENV',      parse: parse.oneOf('dev', 'staging', 'prod') },
  databaseUrl: { name: 'DATABASE_URL', parse: parse.secret(1) },
  jwtSecret:   { name: 'JWT_SECRET',   parse: parse.secret(32) },
  port:        { name: 'PORT',         parse: parse.int(1, 65535), fallback: 3000 },
  timeoutMs:   { name: 'TIMEOUT_MS',   parse: parse.int(1, 60000), fallback: 5000 },
  debug:       { name: 'DEBUG',        parse: parse.bool, fallback: false },
};

function loadConfig(env = process.env) {
  const config = {};
  const problems = [];
  for (const [key, field] of Object.entries(SCHEMA)) {
    try {
      const raw = read(env, field.name);
      if (raw !== undefined) config[key] = field.parse(raw);
      else if ('fallback' in field) config[key] = field.fallback;
      else problems.push(`${field.name} is missing`);
    } catch (err) {
      problems.push(`${field.name}: ${err.message}`); // the name, never the value
    }
  }
  if (problems.length) throw new Error('Bad config:\n- ' + problems.join('\n- '));
  return Object.freeze(config);
}

module.exports = { loadConfig, Secret };
```

The `Secret` wrapper means `console.log(config)` and
`JSON.stringify(config)` print `[redacted]`. You have to write `.reveal()`
to get the value, which is easy to spot in a code review. It stops
accidents, not an attacker who can already run code in your process.

## 10.2 server.js

``` js
const { loadConfig } = require('./config');

let config;
try {
  config = loadConfig();
} catch (err) {
  console.error(err.message); // names only, never values
  process.exit(1);
}
// connect to the database, then app.listen(config.port)
```

For local work, Node 20.6 and newer can load the file without a package:

``` sh
node --env-file=.env server.js
```

## 10.3 keyring.js

``` js
// keyring.js: sign with one key, accept several
const { createHmac, timingSafeEqual } = require('node:crypto');

const hmac = (body, key) => createHmac('sha256', key).update(body).digest();

// keys: { k1: 'old secret', k2: 'new secret' }, signWith: 'k2'
function createKeyring(keys, signWith) {
  const ring = new Map(Object.entries(keys));
  if (!ring.has(signWith)) throw new Error(`no key named ${signWith}`);
  return {
    sign(body) {
      return `${signWith}.${hmac(body, ring.get(signWith)).toString('hex')}`;
    },
    verify(body, signature) {
      const [kid, hex = ''] = String(signature).split('.');
      const key = ring.get(kid);
      if (!key) return false; // unknown or retired key
      const given = Buffer.from(hex, 'hex');
      const want = hmac(body, key);
      return given.length === want.length && timingSafeEqual(given, want);
    },
  };
}

module.exports = { createKeyring };
```

`timingSafeEqual` compares in constant time, so an attacker cannot guess a
signature byte by byte from response times. It throws when the lengths
differ, so the length is checked first.

------------------------------------------------------------------------

# 11. Config and Secrets Checklist

- [ ] The same build runs in dev, staging and prod
- [ ] Only one file reads `process.env`
- [ ] No fallback value points to production
- [ ] The app checks all config before it opens the port
- [ ] All problems are listed at once, by name, without values
- [ ] Booleans and numbers are parsed, with a range for numbers
- [ ] An empty value counts as missing
- [ ] `.env` and `.env.*` are ignored, `.env.example` is committed
- [ ] A secret scan runs before commit and in CI
- [ ] `.dockerignore` excludes `.env`
- [ ] No secrets in `VITE_*` or `NEXT_PUBLIC_*` variables
- [ ] Production secrets live in a secret manager with an access log
- [ ] Apps use a platform identity, not a stored master key
- [ ] Each service has its own database user and API keys
- [ ] The app's database user does not own the tables
- [ ] Signing keys have ids, and the app accepts more than one
- [ ] Rotation has been practised, not only written down
- [ ] Everyone knows who may revoke a production key

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. Are environment variables safe for secrets?** They are far better
than secrets in code, and fine for many teams. The risks are that child
processes inherit them, crash reporters may dump them, and they do not
change without a restart. For the most sensitive values, use a mounted
file or a call to a secret manager.

**Q2. Your app needs a secret to reach the secret manager. Where do you
keep that one?** You avoid having it. The cloud platform gives the machine
or pod an identity, and the manager trusts that identity. The app gets a
short-lived token and nothing long-lived is stored.

**Q3. How do you rotate a JWT signing key with no logouts?** Three
deploys. First every server accepts both keys and still signs with the
old one. Then sign with the new one. After the longest token lifetime has
passed, remove the old one. Doing the first two together breaks tokens
during a rolling deploy.

**Q4. A developer pushed an AWS key to a public repo and deleted it a
minute later. What do you do?** Treat it as stolen. Deactivate the key,
deploy a replacement, then read CloudTrail for anything that key did and
look for new users or keys. Cleaning the git history comes last.

**Q5. Why validate config at startup and not where it is used?** A failure
at startup happens during the deploy, while the old version is still
serving. A failure at the point of use happens later, in front of a user,
and may be on a path that nobody tested.

**Q6. Should the app refuse to start if the database is down?** No. Check
that the config is present and valid, then report "not ready" until the
database answers. If every app exits, a short database restart becomes a
crash loop across the whole system.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Code / config / secret   git / env vars / secret manager
Read env                 one file, once, at startup
Missing value            list all names, exit 1, never print values
Boolean                  'true' or 'false', anything else is an error
Empty string             treat as missing ; Number('') is 0
Units                    in the name: TIMEOUT_MS
Untrack .env             git rm --cached .env   (history still has it)
Ignore rules             .env   .env.*   !.env.example
Generate a key           openssl rand -hex 32
Mounted secret           JWT_SECRET_FILE=/run/secrets/jwt , then trim()
DB access                group role with grants + two logins per service
Rotate signing key       accept both -> sign new -> wait -> drop old
Rotate DB password       switch between login a and login b
Disable a login          ALTER ROLE x NOLOGIN + pg_terminate_backend(pid)
Leak                     revoke -> replace -> read logs -> clean history
```

> **Keep it out of the code, check it at boot, give each service its own
> key, and practise the rotation before you need it.**
