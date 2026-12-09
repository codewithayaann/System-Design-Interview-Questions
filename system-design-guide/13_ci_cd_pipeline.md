<p align="center">
  <a href="https://topmate.io/codewithayaann/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# CI/CD Pipeline with GitHub Actions --- Step-by-Step Deep Dive

A practical guide to a pipeline that checks every pull request, tests
against a real database, builds one image per commit, and ships it to
staging and then production behind an approval.

Examples use GitHub Actions and a Node.js + Postgres service. GitLab CI,
Python and other stacks are noted where they differ. The complete
workflow file is in Section 10.

The key principle:

> **The commit you tested is exactly the commit you ship, and nothing
> reaches main or production without passing the same checks.**

``` mermaid
flowchart LR
    PR["Pull request"] --> C["checks<br/>lint + types"]
    C --> T["test<br/>4 shards + real Postgres"]
    T --> M{"Merged<br/>to main?"}
    M -- no --> R["Report status<br/>on the PR"]
    M -- yes --> B["build<br/>image tagged by SHA"]
    B --> S["deploy-staging<br/>+ smoke test"]
    S --> A{"Approval"}
    A --> P["deploy-prod<br/>same image"]
```

The 8 steps covered here:

``` text
1. Run CI on every pull request
2. Lock your packages
3. Fail fast
4. Test with a real database
5. Keep secrets out of the repo
6. Build once, tag by commit SHA
7. Gate production
8. Cut the wait time
```

------------------------------------------------------------------------

# 1. Step 1 --- Run CI on Every Pull Request

A check that depends on someone remembering to run it will be skipped
on the day it matters. CI makes the check automatic, runs it on a clean
machine, and shows the result on the PR before anyone can merge.

## 1.1 The Wrong Way

``` text
# README.md
# 1. pull main
# 2. run npm test locally
# 3. please don't forget
```

"Works on my machine" usually means a local `.env`, a global tool, or a
stale `node_modules` folder that CI does not have.

## 1.2 The Right Way

``` yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test
```

Why both triggers:

| Trigger | What it checks | Why you need it |
|---|---|---|
| `pull_request` | The PR merged into the current base | Blocks a bad change before merge |
| `push` to `main` | The real commit on main | Two green PRs can still break when combined |

## 1.3 Make It Blocking

CI that only reports is a suggestion. Turn it into a rule:

-   Settings → Branches (or Rules → Rulesets) → protect `main`.
-   Require a pull request before merging.
-   Require status checks to pass, and pick the job names (for a matrix
    they look like `test (1)`, `test (2)` ...).
-   Require branches to be up to date before merging, or use a merge
    queue, so the combined result is tested.

``` mermaid
sequenceDiagram
    participant Dev
    participant GH as GitHub
    participant CI as Actions runner
    Dev->>GH: Open pull request
    GH->>CI: pull_request event
    CI->>CI: checkout, npm ci, lint, test
    CI-->>GH: status: success / failure
    alt checks failed
        GH-->>Dev: Merge button blocked
    else checks passed + review
        Dev->>GH: Merge
        GH->>CI: push event on main
    end
```

## 1.4 Edge Cases

-   **Forks:** on `pull_request` from a fork, repository secrets are not
    passed and `GITHUB_TOKEN` is read-only. That is a safety feature.
    Do not "fix" it with `pull_request_target` plus a checkout of the
    PR code: that runs untrusted code with your secrets.
-   **`GITHUB_SHA` on pull requests** is the temporary merge commit, not
    the head of the branch. Use `github.event.pull_request.head.sha` if
    you need the branch commit.
-   **Path filters** (`paths:`) save minutes, but a required check that
    never runs stays "pending" and blocks the merge. Keep required jobs
    unfiltered, or add a small job that always reports.

------------------------------------------------------------------------

# 2. Step 2 --- Lock Your Packages

The same commit must install the same dependency versions every time.
Otherwise a minor release published overnight changes your build
without any change in your repo.

## 2.1 The Wrong Way

``` yaml
- run: npm install
# ^4.2.0 in package.json can resolve to 4.9.1 tomorrow
```

`npm install` can rewrite `package-lock.json` to satisfy `package.json`.
The run passes or fails depending on what the registry served that day.

## 2.2 The Right Way

``` yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: npm
- run: npm ci
```

What `npm ci` does differently:

| | `npm install` | `npm ci` |
|---|---|---|
| Needs a lockfile | No | **Yes**, fails without one |
| Lockfile out of sync with package.json | Updates the lockfile | **Fails** |
| Existing `node_modules` | Reuses | Deletes and installs fresh |
| Writes to the lockfile | Yes | Never |

`cache: npm` caches the npm download cache (`~/.npm`), keyed on the
lockfile hash. It does not cache `node_modules`, which is the right
choice: `npm ci` still builds a clean tree, just without re-downloading.

## 2.3 Frozen Installs in Other Ecosystems

| Ecosystem | Lockfile | Install command in CI |
|---|---|---|
| npm | `package-lock.json` | `npm ci` |
| pnpm | `pnpm-lock.yaml` | `pnpm install --frozen-lockfile` |
| Yarn 2+ | `yarn.lock` | `yarn install --immutable` |
| Python (uv) | `uv.lock` | `uv sync --locked` |
| Python (pip) | `requirements.txt` with hashes | `pip install --require-hashes -r requirements.txt` |
| Go | `go.sum` | `go mod download` (checksums verified) |
| Rust | `Cargo.lock` | `cargo build --locked` |

Also pin the runtime itself (`node-version: 20`, or an `.nvmrc` with
`node-version-file`) and pin third-party actions to a version tag or,
for stricter supply-chain safety, to a full commit SHA.

------------------------------------------------------------------------

# 3. Step 3 --- Fail Fast

Order checks by cost. A typo should fail in one minute, not after a
25-minute end-to-end suite.

## 3.1 The Wrong Way

``` yaml
steps:
  - run: npm run e2e   # 25 min
  - run: npm run lint  # fails here, 25 min later
```

## 3.2 The Right Way

Inside one job, steps run in order and the job stops at the first
failing step:

``` yaml
steps:
  - run: npm run lint
  - run: npx tsc --noEmit
  - run: npm test
  - run: npm run e2e
```

Across jobs, put cheap checks in their own job and make the expensive
jobs depend on it with `needs`:

``` mermaid
flowchart LR
    L["checks<br/>lint + types<br/>~1 min"] -->|pass| U["test x4 shards<br/>~5 min"]
    U -->|pass| E["build + deploy"]
    L -->|fail| X["Stop. Report in ~1 min"]
    U -->|fail| X2["Stop. Skip build"]
```

Why a separate `checks` job instead of putting lint inside the test
job: with a 4-shard matrix, lint inside the test job would run 4 times.

## 3.3 Other Fail-Fast Settings

| Setting | Default | What it does |
|---|---|---|
| `strategy.fail-fast` | `true` | One failed matrix shard cancels the others |
| `timeout-minutes` (job) | 360 | Kill a hung job early, set it to ~2x the normal time |
| `needs:` | none | Skip downstream jobs when an upstream job fails |
| `continue-on-error` | `false` | Only for checks you are still rolling out |

------------------------------------------------------------------------

# 4. Step 4 --- Test With a Real Database

Mocks prove your code calls the database. They do not prove the SQL is
valid, that migrations apply, or that a constraint will accept the row.

## 4.1 The Wrong Way

``` js
db.query = jest.fn().mockResolvedValue([]);
// the INSERT below is never sent to a database
await createUser({ email: 'a@b.com' });
```

The test passes even if the table has a `NOT NULL name` column the code
forgot to fill. Against real Postgres, the same insert fails at once:

``` sql
CREATE TABLE users (
  id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE,
  name  text NOT NULL
);
INSERT INTO users (email) VALUES ('a@b.com');
-- ERROR:  null value in column "name" of relation "users"
--         violates not-null constraint
```

A mocked test never sees this. A real database fails on the first run.

## 4.2 The Right Way

``` yaml
test:
  runs-on: ubuntu-latest
  services:
    postgres:
      image: postgres:16
      env:
        POSTGRES_PASSWORD: test
      ports: ['5432:5432']
      options: >-
        --health-cmd pg_isready
        --health-interval 5s
        --health-timeout 5s
        --health-retries 10
  env:
    DATABASE_URL: postgres://postgres:test@localhost:5432/postgres
  steps:
    - uses: actions/checkout@v4
    - run: npm ci
    - run: npm run migrate
    - run: npm test
```

Details that bite people:

-   **The health check.** Without `options: --health-cmd pg_isready`,
    the steps can start before Postgres accepts connections, and the
    first test fails with `ECONNREFUSED` once in a while.
-   **`localhost` vs `postgres`.** When the job runs directly on the
    runner (as above), connect to `localhost` on the mapped port. When
    the job itself runs in a `container:`, use the service name
    `postgres` as the host and no port mapping is needed.
-   **Run your real migrations**, not a hand-written test schema. That
    also tests the migrations.
-   **Isolation between tests:** wrap each test in a transaction and
    roll back, or truncate tables between tests. Each matrix shard gets
    its own fresh service container, so shards never share data.

``` mermaid
sequenceDiagram
    participant R as Runner
    participant PG as postgres:16 service
    R->>PG: start container
    loop health check
        R->>PG: pg_isready
        PG-->>R: accepting connections
    end
    R->>PG: npm run migrate
    R->>PG: npm test (real INSERT / SELECT)
    R->>PG: job ends, container removed
```

## 4.3 Options by Stack

| Need | GitHub Actions | GitLab CI | Locally / any CI |
|---|---|---|---|
| Postgres / MySQL | `services:` | `services:` | Testcontainers |
| Redis | `services: redis` | `services: redis` | Testcontainers |
| Several services wired together | `docker compose up -d` in a step | same | same |

Keep pure unit tests with mocks too. They are fast and pinpoint logic
bugs. The rule is that **at least one layer of tests talks to the real
database** before code merges.

------------------------------------------------------------------------

# 5. Step 5 --- Keep Secrets Out of the Repo

Anything committed to git is permanent: deleting it in a later commit
leaves it in history, in forks, and in clones. Bots scan public GitHub
for cloud keys within minutes of a push.

## 5.1 The Wrong Way

``` yaml
env:
  AWS_SECRET_ACCESS_KEY: AKIA3X9Q...   # pushed to GitHub
```

## 5.2 The Right Way, Level 1: CI Secrets

``` yaml
steps:
  - run: ./deploy.sh
    env:
      TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Secrets are encrypted at rest, masked in logs (`***`), not passed to
fork PRs, and can be scoped to an environment so only the prod job can
read the prod key.

## 5.3 The Right Way, Level 2: OIDC (No Stored Cloud Keys)

A long-lived cloud key in CI secrets still leaks if a step prints it in
a transformed form or a malicious dependency reads the environment.
With OIDC the job asks GitHub for a short-lived signed token, and the
cloud exchanges it for credentials that expire in about an hour.

``` yaml
deploy-staging:
  runs-on: ubuntu-latest
  environment: staging
  permissions:
    contents: read
    id-token: write          # allows requesting the OIDC token
  steps:
    - uses: aws-actions/configure-aws-credentials@v4
      with:
        role-to-assume: arn:aws:iam::123456789012:role/deploy-staging
        aws-region: ap-south-1
    - run: aws sts get-caller-identity
```

``` mermaid
sequenceDiagram
    participant J as Job (deploy-staging)
    participant G as GitHub OIDC provider
    participant C as Cloud (AWS STS)
    J->>G: Request token (id-token: write)
    G-->>J: Signed JWT: repo, branch, environment
    J->>C: AssumeRoleWithWebIdentity(JWT)
    C->>C: Check trust policy: repo + environment match?
    C-->>J: Temporary credentials (~1 hour)
    J->>C: Deploy with temporary credentials
```

The cloud role's trust policy is where the security lives. Restrict
the `sub` claim to your repo and environment, for example
`repo:acme/api:environment:production`. A trust policy that accepts
`repo:acme/*` lets any branch of any repo in the org deploy.

| Cloud | OIDC login action |
|---|---|
| AWS | `aws-actions/configure-aws-credentials` |
| Google Cloud | `google-github-actions/auth` (Workload Identity Federation) |
| Azure | `azure/login` (federated credential) |

## 5.4 Least Privilege for `GITHUB_TOKEN`

Set read-only at the top of the workflow and grant more per job:

``` yaml
permissions:
  contents: read
jobs:
  build:
    permissions:
      contents: read
      packages: write   # only this job can push images
```

When a job sets `permissions`, it replaces the workflow-level set for
that job; it does not add to it.

## 5.5 If a Secret Leaks

1.  **Revoke and rotate first.** Removing the commit is not enough.
2.  Check the provider's audit log for use of the key.
3.  Then clean history if you must, and add scanning so it does not
    happen again: GitHub push protection or `gitleaks` in a pre-commit
    hook and in CI.

------------------------------------------------------------------------

# 6. Step 6 --- Build Once, Tag by Commit SHA

If staging and production each build their own image, production runs
an artifact nobody tested. Base images, `latest` tags and dependency
caches can all differ between the two builds.

## 6.1 The Wrong Way

``` bash
docker build -t api:latest .
docker push api:latest
# later, the prod job builds again and pushes latest again
```

`latest` is a moving pointer. You cannot tell which code is running,
and "roll back to the previous latest" is a guess.

## 6.2 The Right Way

``` yaml
build:
  needs: [test]
  runs-on: ubuntu-latest
  permissions:
    contents: read
    packages: write
  env:
    IMG: ghcr.io/acme/api     # must be lowercase for GHCR
  steps:
    - uses: actions/checkout@v4
    - uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    - run: |
        docker build -t "$IMG:$GITHUB_SHA" .
        docker push "$IMG:$GITHUB_SHA"
```

``` mermaid
flowchart LR
    C["Commit a1b2c3"] --> B["build job<br/>docker build once"]
    B --> R[("Registry<br/>api:a1b2c3")]
    R --> S["staging pulls<br/>api:a1b2c3"]
    R --> P["prod pulls<br/>api:a1b2c3"]
    P -. "rollback" .-> O["api:9f8e7d<br/>previous SHA"]
```

## 6.3 Going Further

-   **Digest pinning:** a tag can be overwritten; a digest
    (`api@sha256:...`) cannot. Deploy by digest for strict immutability.
-   **Config is not in the image.** The same image runs everywhere;
    environment variables and secrets differ per environment. If you
    bake `API_URL=staging...` into the build, you need two builds and
    you are back to the wrong way.
-   **Layer cache:** `docker/build-push-action` with
    `cache-from: type=gha` and `cache-to: type=gha,mode=max` reuses
    layers across runs.
-   **Non-Docker artifacts** follow the same rule: upload the built
    bundle once with `actions/upload-artifact` and download it in the
    deploy jobs.

| Registry | Host |
|---|---|
| GitHub | `ghcr.io` |
| AWS | `<account>.dkr.ecr.<region>.amazonaws.com` |
| Google Cloud | `<region>-docker.pkg.dev` (Artifact Registry) |
| Docker Hub | `docker.io` |

------------------------------------------------------------------------

# 7. Step 7 --- Gate Production

Every merge should reach staging automatically. Production should need
two things: a successful staging deploy and a human decision.

## 7.1 The Wrong Way

``` yaml
on: push
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh prod
```

Any push from any branch goes straight to users.

## 7.2 The Right Way

``` yaml
deploy-staging:
  needs: [build]
  environment: staging
  steps:
    - run: ./deploy.sh staging "$IMG:$GITHUB_SHA"
    - run: curl --fail --retry 5 --retry-delay 5 https://staging.example.com/health

deploy-prod:
  needs: [deploy-staging]
  environment: production
  concurrency: deploy-prod     # never two prod deploys at once
  steps:
    - run: ./deploy.sh prod "$IMG:$GITHUB_SHA"
```

Then in Settings → Environments → `production`:

-   **Required reviewers:** the job pauses until one of them approves.
-   **Deployment branches:** only `main` can deploy to production.
-   **Environment secrets:** the prod key lives here, so no other job
    can read it.

Environment protection rules are free on public repos. On private
repos, check your plan, because some rules need a paid GitHub plan.

``` mermaid
stateDiagram-v2
    [*] --> Built: image pushed
    Built --> Staging: auto deploy
    Staging --> SmokeFailed: curl /health fails
    SmokeFailed --> [*]: pipeline stops
    Staging --> Waiting: smoke passes
    Waiting --> Production: reviewer approves
    Waiting --> Rejected: reviewer rejects
    Production --> [*]
    Rejected --> [*]
```

## 7.3 The Gates, Layer by Layer

| Gate | Where | Stops |
|---|---|---|
| Required checks | Branch protection | Merging red code |
| Code review | Branch protection | Merging unreviewed code |
| Smoke test | Staging job | Shipping a build that does not start |
| Required reviewer | `production` environment | Shipping at the wrong time |
| Deployment branches | `production` environment | Shipping from a feature branch |

Approval is a safety net, not a substitute for a rollback plan. Keep
the previous SHA handy and make `./deploy.sh prod <old-sha>` a
one-line rollback.

------------------------------------------------------------------------

# 8. Step 8 --- Cut the Wait Time

A 40-minute pipeline gets bypassed: people stack pushes, merge without
waiting, and rerun flaky jobs until green. Speed is a correctness
feature.

## 8.1 The Wrong Way

``` yaml
jobs:
  all:
    runs-on: ubuntu-latest
    steps:
      - run: npm test   # 40 minutes, every push, old pushes too
```

## 8.2 The Right Way

``` yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    steps:
      - run: node --test --test-shard=${{ matrix.shard }}/4
```

Two details people get wrong:

-   **Do not cancel deploys.** `cancel-in-progress: true` on every
    branch would let a new push to `main` kill a half-finished
    production deploy. The expression above cancels only PR runs.
-   **Sharding splits files, not time.** Shards finish when their
    slowest file finishes. Split huge test files, and use runners that
    balance by timing data when you have it.

I checked the split with Node's built-in test runner (Node 24): 8 test
files with `--test-shard=1/4` through `4/4` ran 2 files per shard, 8 in
total, with no file run twice.

``` mermaid
gantt
    title Same 20 minutes of tests, one job vs 4 shards (minutes)
    dateFormat X
    axisFormat %s
    section One job
    all tests        :a1, 0, 20
    section 4 shards
    shard 1          :b1, 0, 5
    shard 2          :b2, 0, 5
    shard 3          :b3, 0, 5
    shard 4          :b4, 0, 5
```

## 8.3 Sharding Flags by Test Runner

| Runner | Flag |
|---|---|
| Node test runner | `node --test --test-shard=1/4` |
| Jest 28+ | `jest --shard=1/4` |
| Vitest | `vitest run --shard=1/4` |
| Playwright | `npx playwright test --shard=1/4` |
| pytest | plugin needed: `pytest-split`, or `pytest-xdist` to parallelise |

## 8.4 Other Speed-Ups

| Technique | Typical saving |
|---|---|
| `cache: npm` (dependency cache) | 30-90 s per job |
| Docker layer cache (`type=gha`) | Minutes on large images |
| Cancel superseded PR runs | All minutes of stale runs |
| `paths-ignore` for docs-only changes | Whole pipeline (careful with required checks) |
| Track p50 / p95 pipeline time weekly | Catches slow creep |

------------------------------------------------------------------------

# 9. Common Pipeline Failures and Their Fix

| Symptom | Likely cause | Fix |
|---|---|---|
| `npm ci` fails: lockfile out of sync | `package.json` edited without reinstalling | Run `npm install` locally and commit the lockfile |
| First DB test fails with `ECONNREFUSED` | No service health check | Add `--health-cmd pg_isready` |
| Secret is empty in a PR run | PR comes from a fork | Expected. Run secret-needing jobs only on `push` |
| `denied` pushing to GHCR | Missing `packages: write`, or uppercase image name | Grant the permission, lowercase the name |
| Required check stuck "pending" | Job skipped by `paths` or `if` | Keep required jobs unfiltered |
| Prod runs different code than staging | Each job rebuilt the image | Build once, deploy by SHA |
| Matrix shard 3 fails, others cancelled | `fail-fast: true` default | That is intended; set `false` to see every failure |

------------------------------------------------------------------------

# 10. The Complete Workflow

All eight steps in one file, `.github/workflows/ci.yml`. It parses as
valid YAML (checked with PyYAML). Replace the image name, role ARN,
region and URLs with your own.

``` yaml
name: ci

on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

env:
  IMG: ghcr.io/acme/api

jobs:
  checks:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npx tsc --noEmit

  test:
    needs: [checks]
    runs-on: ubuntu-latest
    timeout-minutes: 20
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test
        ports: ['5432:5432']
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
    env:
      DATABASE_URL: postgres://postgres:test@localhost:5432/postgres
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run migrate
      - run: node --test --test-shard=${{ matrix.shard }}/4

  build:
    needs: [test]
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - run: |
          docker build -t "$IMG:$GITHUB_SHA" .
          docker push "$IMG:$GITHUB_SHA"

  deploy-staging:
    needs: [build]
    runs-on: ubuntu-latest
    environment: staging
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/deploy-staging
          aws-region: ap-south-1
      - run: ./deploy.sh staging "$IMG:$GITHUB_SHA"
      - run: curl --fail --retry 5 --retry-delay 5 https://staging.example.com/health

  deploy-prod:
    needs: [deploy-staging]
    runs-on: ubuntu-latest
    environment: production
    concurrency: deploy-prod
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/deploy-prod
          aws-region: ap-south-1
      - run: ./deploy.sh prod "$IMG:$GITHUB_SHA"
      - run: curl --fail --retry 5 --retry-delay 5 https://example.com/health
```

How the jobs connect for each event:

| Event | checks | test | build | deploy-staging | deploy-prod |
|---|---|---|---|---|---|
| Pull request | Runs | Runs | Skipped (`if`) | Skipped | Skipped |
| Push to main | Runs | Runs | Runs | Runs | Waits for approval |

The `deploy.sh` script is yours: for Kubernetes it might be
`kubectl set image deployment/api api="$2"`, for ECS an
`aws ecs update-service`, for a VM an `ssh ... docker pull && docker run`.

------------------------------------------------------------------------

# 11. Pipeline Checklist

-   [ ] CI runs on every PR and on every push to `main`.
-   [ ] Branch protection requires the CI checks and a review.
-   [ ] Lockfile committed; CI uses `npm ci` (or the frozen equivalent).
-   [ ] Runtime version and actions are pinned.
-   [ ] Lint and type checks run before slow tests.
-   [ ] Every job has a `timeout-minutes`.
-   [ ] At least one test layer uses a real database, with migrations.
-   [ ] No secrets in the repo; `gitleaks` or push protection is on.
-   [ ] Cloud access uses OIDC with a trust policy scoped to repo and
    environment.
-   [ ] `GITHUB_TOKEN` is read-only by default, widened per job.
-   [ ] One image per commit, tagged by SHA, used by every environment.
-   [ ] Staging deploys automatically and runs a smoke test.
-   [ ] Production needs approval and only deploys from `main`.
-   [ ] Rollback is one command with a previous SHA.
-   [ ] PR runs cancel when superseded; deploys never do.
-   [ ] Tests are sharded and pipeline time is tracked.

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. What is the difference between continuous integration,
continuous delivery and continuous deployment?** Integration: every
change is built and tested automatically on merge. Delivery: every
green build is deployable and reaches staging, with a human pressing
the button for prod. Deployment: every green build goes to prod
automatically, with no manual gate.

**Q2. Why build the image once instead of in each environment?** So the
artifact that passed staging is byte-for-byte what runs in production.
Rebuilding can pull a different base image or dependency, and makes
rollback a guess. Tag by commit SHA and promote the same tag.

**Q3. How do you give CI access to the cloud without storing keys?**
OIDC. The job gets a short-lived signed token from GitHub, the cloud
verifies it against a trust policy (repo, branch, environment) and
returns temporary credentials. Nothing long-lived to leak or rotate.

**Q4. Mocks or a real database in CI?** Both. Mocks for fast unit tests
of logic. A real database (service container or Testcontainers) for
repository and integration tests, because only a real database checks
SQL syntax, constraints and migrations.

**Q5. Your pipeline takes 40 minutes. How do you speed it up?** Measure
which job dominates first. Then: fail fast with cheap checks first,
cache dependencies and Docker layers, run independent jobs in
parallel, shard tests, cancel superseded PR runs, and skip work for
docs-only changes.

**Q6. A secret was committed to a public repo. What do you do?** Revoke
and rotate it immediately, check the provider's logs for misuse, then
clean history if needed, and add push protection or `gitleaks` so it
cannot happen again. Deleting the commit alone does nothing, since the
key is already in clones, forks and scanners' databases.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Run on every PR          pull_request + push to main, required checks
Lock your packages       npm ci, committed lockfile, pinned runtime
Fail fast                lint + types job first, then tests (needs:)
Real database            services: postgres + health check + migrate
Secrets out              CI secrets, OIDC, read-only GITHUB_TOKEN
Build once               one image, tagged by $GITHUB_SHA
Gate production          staging + smoke test, then approval
Cut the wait             cancel PR runs, shard tests, cache
```

> **A good pipeline is boring: every commit takes the same path, the
> tested artifact is the shipped artifact, and nobody has to remember
> anything.**
