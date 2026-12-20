<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Dockerizing a Backend for Production --- Step-by-Step Deep Dive

A practical guide to turning a Node.js API into a production Docker
image that is small, rebuilds fast, carries no secrets, never runs as
root, shuts down cleanly and tells the platform when it is stuck.

Examples use Node.js 22 on Alpine, Express, npm and Docker with
BuildKit. The same ideas apply to Python, Go, Java and any other
backend; per-language notes are in Section 9.

What was actually run for this guide (20 Dec 2026, Docker Engine 28.5.1,
BuildKit / buildx 0.29):

- Both Dockerfiles below were built and run. The bad one was
  **1.84 GB** in `docker images`, the good one **240 MB** (pull size
  about 447 MB vs 62 MB).
- `cat .env` inside the bad image printed the database password.
  `docker history --no-trunc` printed `ENV DB_PASSWORD=supersecret`.
- `node:latest` gave **Node v26.15.1**; `node:22-alpine` gave v22.24.0.
- `whoami` returned `root` in the bad image and `node` in the good one.
- `docker stop` on the bad container waited the full 10 seconds and
  ended with **exit 137**. The good one printed "SIGTERM received,
  closing" and ended with **exit 0** in about 0.1 s.
- The good container reached `Up 40 seconds (healthy)`. A container
  with a failing check showed `(unhealthy)` and was **not** restarted,
  even with `--restart unless-stopped`.
- A one-line code change rebuilt the good image with `npm ci` CACHED;
  the bad image ran `npm install` again.
- Build-arg secret: visible in `docker history`. BuildKit secret mount:
  not visible.
- The JS snippets passed `node --check`. The Node `fetch` healthcheck
  one-liner in Section 8.2 was run inside the container: exit 0 when
  healthy, exit 1 on a wrong port.

Kubernetes, ECS and the distroless / Python / Go Dockerfiles in Section
9 were not built or run for this guide.

The key principle:

> **An image is a file you hand to strangers. Put in only what has to
> run, and nothing you would not print on a screen.**

``` mermaid
flowchart LR
    SRC["Source code<br/>+ package-lock.json"] --> B["Build stage<br/>npm ci, compile,<br/>prune dev deps"]
    B -->|"COPY --from=build<br/>dist + node_modules"| R["Runtime stage<br/>node:22-alpine<br/>USER node"]
    R --> REG[("Registry<br/>api:1.4.0")]
    REG --> RUN["Container<br/>secrets from env<br/>HEALTHCHECK"]
    SEC["Secret manager"] -.->|"at start, not at build"| RUN
```

The 8 steps covered here:

``` text
1. Use multi-stage builds
2. Order the layers
3. Ignore local files
4. Pin the base image
5. Run as non-root
6. Pass secrets at runtime
7. Use the exec form CMD
8. Add a healthcheck
```

------------------------------------------------------------------------

# 1. Step 1 --- Use Multi-Stage Builds

Everything you need to **build** an app (compilers, TypeScript, dev
dependencies, a full OS with package managers) is not needed to **run**
it. A single-stage Dockerfile ships all of it to production.

## 1.1 The Wrong Way

``` dockerfile
FROM node:latest
WORKDIR /app
COPY . .
RUN npm install
ENV DB_PASSWORD=supersecret
EXPOSE 3000
CMD npm start
```

This one file has six of the eight problems in this guide. Built and
measured:

``` text
docker images
g30-bad    1.84GB
g30-good   240MB
```

Why it is so big: `node:latest` is the full Debian image (compilers,
Python, git, hundreds of OS packages) and `npm install` keeps every dev
dependency. Every deploy, every autoscaled node and every CI job pulls
all of it.

## 1.2 The Right Way: Two Stages

``` dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY src ./src
RUN npm run build && npm prune --omit=dev

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
USER node
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://127.0.0.1:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

Only the last `FROM` becomes the image you ship. The build stage is
thrown away, along with TypeScript and every dev dependency. We checked
what is left:

``` text
docker run --rm g30-good ls -a /app
.  ..  dist  node_modules
```

``` mermaid
flowchart TB
    subgraph S1["Stage 1: build (thrown away)"]
        A1["node:22-alpine"] --> A2["npm ci<br/>all deps incl. dev"]
        A2 --> A3["npm run build<br/>src -> dist"]
        A3 --> A4["npm prune --omit=dev"]
    end
    subgraph S2["Stage 2: runtime (shipped)"]
        B1["node:22-alpine"] --> B2["dist/"]
        B1 --> B3["node_modules/<br/>prod only"]
    end
    A4 -->|"COPY --from=build"| B2
    A4 -->|"COPY --from=build"| B3
```

## 1.3 Why Prune in the Build Stage

`npm prune --omit=dev` removes dev dependencies after the build used
them. The alternative is a third stage that runs `npm ci --omit=dev` on
a clean copy of `package*.json`; it is cleaner when your build leaves
junk in `node_modules`, at the cost of a second install.

Native modules (bcrypt, sharp, better-sqlite3) compile against the C
library of the stage they were installed in. Build and run on the
**same** base (both Alpine, or both Debian slim). Building on Debian and
copying `node_modules` into Alpine gives "Error loading shared library"
at runtime.

## 1.4 Base Images Compared

| Base              | Approx. size | Shell | C library | Good for                         |
|-------------------|--------------|-------|-----------|----------------------------------|
| `node:22`         | ~1 GB+       | yes   | glibc     | build stages only                |
| `node:22-slim`    | ~200 MB      | yes   | glibc     | native modules, fewer surprises  |
| `node:22-alpine`  | ~150 MB      | yes   | musl      | small images, most pure-JS apps  |
| distroless nodejs | ~120 MB      | no    | glibc     | hardened prod, no shell to abuse |

Sizes are rough and change by version. The trade-off of Alpine is musl:
a few native packages and DNS edge cases behave differently. If you hit
one, switch both stages to `-slim` rather than fighting it.

------------------------------------------------------------------------

# 2. Step 2 --- Order the Layers

Each Dockerfile instruction makes a layer. Docker reuses a cached layer
only if that instruction **and every layer above it** are unchanged.
The first changed layer, and everything below it, is rebuilt.

## 2.1 The Wrong Way

``` dockerfile
COPY . .
RUN npm install
```

Any change to any file changes the `COPY . .` layer, so `npm install`
runs again. We edited one line of `server.js` and rebuilt:

``` text
#8 [4/4] RUN npm install      <- ran again
```

Our test app has one dependency so that took a second. A real API with
800 packages spends minutes on it in every CI build.

## 2.2 The Right Way: Dependencies First

``` dockerfile
COPY package*.json ./
RUN npm ci
COPY src ./src
RUN npm run build
```

Same one-line edit, rebuilt:

``` text
#8 [build 4/6] RUN npm ci
#8 CACHED                     <- reused
```

``` mermaid
flowchart TB
    L1["FROM node:22-alpine<br/>changes: rarely"] --> L2["COPY package*.json<br/>changes: when deps change"]
    L2 --> L3["RUN npm ci<br/>cached unless L2 changed"]
    L3 --> L4["COPY src<br/>changes: every commit"]
    L4 --> L5["RUN npm run build<br/>reruns every commit"]
    style L4 fill:#fde2e2,color:#111
    style L5 fill:#fde2e2,color:#111
```

## 2.3 npm ci, Not npm install

| | `npm install` | `npm ci` |
|---|---|---|
| Reads | package.json, may update the lock | package-lock.json exactly |
| Missing lock file | creates one | fails |
| Lock out of sync | rewrites the lock | fails |
| Existing node_modules | keeps | deletes first |
| In Docker | non-repeatable | repeatable |

`npm ci` needs `package-lock.json` in the build context. Commit it.

## 2.4 Faster Still: a Cache Mount

BuildKit can keep npm's download cache between builds, even when the
`npm ci` layer does rerun:

``` dockerfile
RUN --mount=type=cache,target=/root/.npm npm ci
```

The cache lives on the build machine, not in the image. On CI runners
that start empty each time, use your CI's layer cache (for example
`docker buildx build --cache-to type=gha --cache-from type=gha` on
GitHub Actions) instead. Not run for this guide.

------------------------------------------------------------------------

# 3. Step 3 --- Ignore Local Files

`docker build .` sends the whole folder (the **build context**) to the
builder. `COPY . .` then copies all of it into the image, including
files that should never leave your laptop.

## 3.1 The Wrong Way

No `.dockerignore`, a `.env` in the folder, and `COPY . .`:

``` text
docker run --rm g30-bad cat .env
DB_PASSWORD=supersecret
```

Anyone who can pull the image can read that. It also sends local junk:
we added a 50 MB folder and the context upload grew to match:

``` text
transferring context: 52.44MB
```

## 3.2 The Right Way: .dockerignore

``` text
node_modules
.env
.git
*.log
Dockerfile*
```

Recommended extras for real projects:

``` text
.env.*
!.env.example
coverage
dist
.vscode
.idea
*.pem
*.key
docker-compose*.yml
```

| Entry | Why |
|---|---|
| `.env`, `*.pem`, `*.key` | secrets |
| `.git` | history can contain old secrets; also large |
| `node_modules` | built for your OS, not the image's; rebuilt inside anyway |
| `dist`, `coverage` | rebuilt inside; stale copies cause confusion |
| `Dockerfile*` | changing the Dockerfile shouldn't bust `COPY . .` |

The `Dockerfile` is still read by `docker build` when it is listed in
`.dockerignore`; it just is not copied into the image.

## 3.3 Belt and Braces: Copy Folders, Not Dots

Even with a good ignore file, prefer `COPY src ./src` over `COPY . .`.
A new secret file someone adds next year will not slip in by default.

## 3.4 Check What Got In

``` bash
docker run --rm --entrypoint sh api:1.4.0 -c 'ls -la /app'
docker run --rm --entrypoint sh api:1.4.0 -c 'find / -name ".env*" 2>/dev/null'
```

If a secret ever reached a pushed image, deleting the tag is not enough:
anyone may already have pulled it. **Rotate the secret.**

------------------------------------------------------------------------

# 4. Step 4 --- Pin the Base Image

A tag like `node:latest` is a moving pointer. It is rebuilt and moved
by the publisher, so the same Dockerfile gives a different image next
week.

## 4.1 The Wrong Way

``` dockerfile
FROM node:latest
```

Built today:

``` text
docker run --rm g30-bad node -v
v26.15.1
```

Our code was tested on Node 22. Nobody changed a line; the rebuild did.

## 4.2 The Right Way

``` dockerfile
FROM node:22-alpine
```

``` text
docker run --rm g30-good node -v
v22.24.0
```

For strict, byte-for-byte repeatable builds, pin the digest too:

``` bash
docker buildx imagetools inspect node:22-alpine
# Digest: sha256:83d923b3c7447fd998cbada9d918d67f64efc7375a104f4ce681f0e8cd496400
```

``` dockerfile
FROM node:22-alpine@sha256:83d923b3c7447fd998cbada9d918d67f64efc7375a104f4ce681f0e8cd496400
```

That digest is what `node:22-alpine` pointed to on 20 Dec 2026. It will
move; look up the current one when you pin.

## 4.3 Tag Levels

| Tag | Moves when | Use |
|---|---|---|
| `latest` | any new release, even majors | never in production |
| `22` | every 22.x release and OS patch | OK for dev |
| `22-alpine` | 22.x patches + Alpine patches | good default |
| `22.24.0-alpine3.22` | OS patches only | tighter control |
| `@sha256:...` | never | strict / regulated builds |

## 4.4 Pinned Doesn't Mean Frozen

A pinned digest never gets security patches. Let a bot open PRs:

``` mermaid
flowchart LR
    BOT["Renovate or<br/>Dependabot"] -->|"new digest found"| PR["PR: bump<br/>node:22-alpine@sha256"]
    PR --> CI["CI builds image<br/>runs tests + scan"]
    CI -->|"green"| MERGE["Merge + deploy"]
    CI -->|"red"| FIX["Fix before upgrade"]
```

Also tag **your own** images with a version or git SHA
(`api:1.4.0`, `api:3f9c2e1`), never only `api:latest`, so a rollback is
one command.

------------------------------------------------------------------------

# 5. Step 5 --- Run as Non-Root

By default, the process in a container runs as root (uid 0). Containers
are isolated, but root inside a container can still write anywhere in
its filesystem, install tools, read every mounted secret, and is one
kernel or misconfiguration bug away from root on the host.

## 5.1 The Wrong Way

``` text
docker run --rm g30-bad whoami
root
```

## 5.2 The Right Way

``` dockerfile
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
USER node
```

``` text
docker run --rm g30-good id
uid=1000(node) gid=1000(node) groups=1000(node)
```

The official `node` images already include a `node` user with uid
1000. Other bases need one created:

``` dockerfile
# Alpine
RUN addgroup -S app && adduser -S app -G app
# Debian / Ubuntu
RUN groupadd -r app && useradd -r -g app app
USER app
```

## 5.3 Things That Break After USER

| Symptom | Cause | Fix |
|---|---|---|
| `EACCES` writing a file | files owned by root | `COPY --chown=node:node`, or write to a volume / `/tmp` |
| `EACCES` on `listen(80)` | ports below 1024 need privilege | listen on 3000, map `-p 80:3000` |
| npm cache errors at runtime | `npm` writing to `~/.npm` | don't run `npm` in production; run `node` directly |

Note in our image `/app` itself is owned by root (WORKDIR creates it as
root) and only `/app/dist` and `node_modules` belong to `node`. The app
can't overwrite its own folder, which is what you want.

## 5.4 Harden Further at Run Time

We ran the good image with all three of these and it still served
`/health`:

``` bash
docker run -d -p 3000:3000 \
  --read-only \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  api:1.4.0
```

``` text
touch /app/x  ->  Read-only file system
touch /tmp/x  ->  Read-only file system
```

If your app needs scratch space, add `--tmpfs /tmp`. In Kubernetes the
same settings live in `securityContext`:

``` yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
```

(YAML shown for reference; not applied to a cluster for this guide.)

------------------------------------------------------------------------

# 6. Step 6 --- Pass Secrets at Runtime

Every `ENV` and `ARG` value is written into the image's config and
history. Anyone with the image can read them.

## 6.1 The Wrong Way: ENV

``` dockerfile
ENV DB_PASSWORD=supersecret
```

``` text
docker history --no-trunc g30-bad --format '{{.CreatedBy}}' | grep -i password
ENV DB_PASSWORD=supersecret
```

## 6.2 Also Wrong: ARG

Build args feel temporary but they are not:

``` dockerfile
FROM alpine:3.20
ARG NPM_TOKEN
RUN echo "token length ${#NPM_TOKEN}" > /built.txt
```

``` text
docker build --build-arg NPM_TOKEN=abc123secret ...
docker history --no-trunc
RUN |1 NPM_TOKEN=abc123secret /bin/sh -c echo ...
ARG NPM_TOKEN=abc123secret
```

## 6.3 The Right Way at Run Time

The image has no secrets; the platform injects them when the container
starts:

``` bash
docker run --env-file prod.env api:1.4.0
```

Tested: the app read `DB_PASSWORD` from the file, and the image's own
config only had `PATH`, `NODE_VERSION`, `YARN_VERSION`, `NODE_ENV`.

## 6.4 The Right Way at Build Time: Secret Mounts

When the build itself needs a secret (a private npm registry token),
use a BuildKit secret mount. It exists only during that one `RUN`:

``` dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=npm_token,env=NPM_TOKEN \
    npm ci
```

``` bash
docker build --secret id=npm_token,src=./npm_token.txt -t api .
```

We ran the same pattern with `alpine` and `echo`: the build saw the
12-character token, and `docker history` showed only
`RUN /bin/sh -c echo ...`, no token. Make sure the command does not
write the secret into a file in the image (for example an `.npmrc`
that stays behind).

``` mermaid
sequenceDiagram
    participant Dev as CI / developer
    participant BK as BuildKit
    participant Img as Image
    participant P as Platform
    participant SM as Secret manager
    Dev->>BK: build --secret id=npm_token
    BK->>BK: RUN npm ci (token mounted)
    BK->>Img: layers, no token
    P->>Img: pull api:1.4.0
    P->>SM: fetch DB_PASSWORD
    SM-->>P: value
    P->>P: start container with env / file
```

## 6.5 Where Secrets Live in Production

| Platform | How |
|---|---|
| Local / Compose | `--env-file`, Compose `secrets:` (mounted as files) |
| Kubernetes | `Secret` -> env var or mounted file; External Secrets for cloud stores |
| AWS ECS | task definition `secrets` from Secrets Manager / SSM |
| GCP Cloud Run | Secret Manager mounted as env or volume |

Files are slightly safer than env vars: env vars show in `docker inspect`
and crash dumps, and child processes inherit them. Either is far better
than baking them in.

------------------------------------------------------------------------

# 7. Step 7 --- Use the Exec Form CMD

On `docker stop`, Docker sends **SIGTERM** to PID 1 in the container,
waits (10 s by default) and then sends **SIGKILL**. Your app only gets a
chance to finish requests and close DB connections if SIGTERM actually
reaches it.

## 7.1 The Wrong Way: Shell Form

``` dockerfile
CMD npm start
```

Shell form is wrapped in `/bin/sh -c`. The process tree we saw:

``` text
PID COMMAND
  1 /bin/sh -c npm start
  8 npm start
 19 sh -c node server.js
 20 node server.js
```

PID 1 is a shell. A process running as PID 1 ignores signals it has no
handler for, and the shell did not pass SIGTERM down to node. Result:

``` text
docker stop        -> took 10.1 s
exit code          -> 137   (128 + 9 = SIGKILL)
"SIGTERM received" -> never printed
```

## 7.2 The Right Way: Exec Form

``` dockerfile
CMD ["node", "dist/server.js"]
```

``` text
PID 1: node dist/server.js
docker stop        -> about 0.1 s
logs               -> up / SIGTERM received, closing
exit code          -> 0
```

``` mermaid
sequenceDiagram
    participant D as docker stop
    participant P1 as PID 1
    participant N as node app
    Note over D,N: Shell form
    D->>P1: SIGTERM (to /bin/sh)
    P1--xN: not forwarded
    D->>D: wait 10 s
    D->>P1: SIGKILL
    Note over N: killed mid-request, exit 137
    Note over D,N: Exec form
    D->>N: SIGTERM (node is PID 1)
    N->>N: server.close(), finish requests
    N-->>D: exit 0
```

## 7.3 The App Must Handle SIGTERM Too

Exec form gets the signal to node; your code still has to act on it:

``` js
const server = app.listen(3000);

let shuttingDown = false;
function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`${signal} received, closing`);
  server.close(async () => {        // stop accepting, finish in-flight
    await db.end();                 // close the DB pool
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 8000).unref(); // before Docker's 10 s
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

Keep-alive connections can hold `server.close()` open. On Node 18.2+,
call `server.closeIdleConnections()` after `close()`, and set the
shutdown timeout below the platform's grace period (Docker 10 s,
Kubernetes `terminationGracePeriodSeconds` 30 s by default).

## 7.4 What About --init?

`docker run --init` puts tini as PID 1, which forwards signals and
reaps zombie processes. We tried it with the bad `CMD npm start` image:
it stopped quickly with exit **143** (128 + 15), but our "SIGTERM
received" line still never printed. The signal ended the process chain
instead of reaching our handler. `--init` is useful, especially if your
app spawns child processes, but it does not replace exec form plus a
handler.

## 7.5 Exit Codes Cheat Sheet

| Code | Meaning |
|---|---|
| 0 | clean exit |
| 1 | app error / uncaught exception |
| 137 | SIGKILL: killed by `docker stop` timeout or OOM killer |
| 143 | SIGTERM ended the process without a handler exiting cleanly |

If 137 shows up without anyone stopping the container, check
`docker inspect --format '{{.State.OOMKilled}}'`.

------------------------------------------------------------------------

# 8. Step 8 --- Add a Healthcheck

"Running" only means the process exists. A Node app stuck on a dead DB
pool or an infinite loop is still running.

## 8.1 The Wrong Way

``` text
docker ps
STATUS: Up 3 hours
```

and every request times out.

## 8.2 The Right Way

A cheap endpoint:

``` js
app.get('/health', (req, res) => res.json({ ok: true }));
```

And in the Dockerfile:

``` dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1
```

Measured:

``` text
docker ps
Up 40 seconds (healthy)
```

`node:22-alpine` has `wget` (busybox) but not `curl`. On a distroless
image there is neither; use a tiny Node script instead:

``` dockerfile
HEALTHCHECK CMD ["node", "-e", "fetch('http://127.0.0.1:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
```

## 8.3 Healthy Does Not Mean Restarted

This surprises most people. We ran a container whose check always
fails, with a restart policy:

``` bash
docker run -d --health-cmd 'exit 1' --health-interval 2s \
  --health-retries 2 --restart unless-stopped api:1.4.0
```

``` text
Health: unhealthy   RestartCount: 0
```

Plain Docker only **reports** health. Restart policies react to the
process exiting, not to `unhealthy`. Something else has to act on it:

| Platform | Who acts on health |
|---|---|
| Plain Docker | nobody (use the platform, or an autoheal sidecar) |
| Docker Swarm | replaces unhealthy tasks |
| Docker Compose | `depends_on: condition: service_healthy` for start order only |
| Kubernetes | ignores HEALTHCHECK; uses its own probes |
| AWS ECS | container `healthCheck` in the task definition |

## 8.4 Liveness vs Readiness

``` mermaid
flowchart TD
    P["Probe"] --> Q{"Which kind?"}
    Q -->|"liveness<br/>/health/live"| L{"Process can<br/>answer at all?"}
    L -->|"no"| K["Restart container"]
    L -->|"yes"| OK1["Leave it"]
    Q -->|"readiness<br/>/health/ready"| R{"DB + deps<br/>reachable?"}
    R -->|"no"| T["Stop sending traffic<br/>(no restart)"]
    R -->|"yes"| OK2["Send traffic"]
```

Don't put the database check in **liveness**: if the DB blips, every
replica restarts at once and makes the outage worse. Check the DB in
**readiness** so traffic moves away, and keep liveness to "the event
loop answers". A readiness check that pings the DB should have its own
short timeout so a slow DB doesn't hang the check.

``` js
app.get('/health/live', (req, res) => res.send('ok'));
app.get('/health/ready', async (req, res) => {
  try {
    await Promise.race([
      db.query('SELECT 1'),
      new Promise((_, rej) => setTimeout(() => rej(new Error('timeout')), 1000)),
    ]);
    res.send('ok');
  } catch {
    res.status(503).send('db down');
  }
});
```

------------------------------------------------------------------------

# 9. Same Rules in Other Languages

These are reference patterns, not built for this guide.

**Python (FastAPI / Django)**

``` dockerfile
FROM python:3.12-slim AS build
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=build /install /usr/local
COPY app ./app
RUN useradd -r app
USER app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Set `PYTHONUNBUFFERED=1` so logs appear immediately. Gunicorn handles
SIGTERM; with exec form it receives it.

**Go**

``` dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /api ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /api /api
USER nonroot
ENTRYPOINT ["/api"]
```

A static Go binary on distroless is often under 30 MB with no shell.

**Java (Spring Boot)**: build with Maven or Gradle in a JDK stage, run
on a JRE-only image, use layered jars so dependencies are their own
cached layer, and set `-XX:MaxRAMPercentage=75` so the JVM respects the
container memory limit.

| Rule | Node | Python | Go | Java |
|---|---|---|---|---|
| Lock file first | package-lock.json | requirements.txt / poetry.lock | go.sum | pom.xml / gradle lock |
| Runtime base | node:22-alpine / slim | python:3.12-slim | distroless/static | eclipse-temurin JRE |
| Non-root | `USER node` | `useradd` | `:nonroot` image | `useradd` |
| PID 1 | `node` directly | `uvicorn` / `gunicorn` | the binary | `java` directly |

------------------------------------------------------------------------

# 10. Common Docker Bugs and Their Fix

| Bug | Symptom | Fix |
|---|---|---|
| `COPY . .` before deps | every build reinstalls | copy lock files first (Step 2) |
| No `.dockerignore` | `.env` in image, slow context | add one (Step 3) |
| `node:latest` | surprise major upgrade | pin `22-alpine` or digest (Step 4) |
| Runs as root | exploit owns the container | `USER node` (Step 5) |
| `ENV PASSWORD=` / `ARG TOKEN` | visible in `docker history` | runtime env, secret mounts (Step 6) |
| `CMD npm start` | exit 137, dropped requests | exec form + SIGTERM handler (Step 7) |
| No healthcheck | "Up" but frozen | HEALTHCHECK + platform probes (Step 8) |
| `npm` in CMD | extra process, signal issues | `node dist/server.js` |
| Listening on `localhost` | works locally, unreachable in container | listen on `0.0.0.0` (Express default) |
| Debian build, Alpine run | "Error loading shared library" | same base in both stages |
| Only `:latest` tag on your image | no clean rollback | tag with version + git SHA |
| Container exits 137 alone | OOM killed | check `OOMKilled`, raise limit, fix leak |

``` mermaid
flowchart TD
    S["Container problem"] --> A{"Exit code?"}
    A -->|"137"| B{"OOMKilled true?"}
    B -->|"yes"| B1["Raise memory limit<br/>or fix the leak"]
    B -->|"no"| B2["SIGTERM not handled<br/>use exec form CMD"]
    A -->|"143"| C["Signal ended it<br/>add a SIGTERM handler"]
    A -->|"1"| D["App error<br/>docker logs"]
    A -->|"still Up"| E{"Health status?"}
    E -->|"unhealthy"| E1["Check /health,<br/>platform must restart"]
    E -->|"none"| E2["Add a HEALTHCHECK"]
```

------------------------------------------------------------------------

# 11. The Full Production Setup

These are the exact files built and run for this guide (only the
`server.js` shutdown is expanded in Section 7.3).

`Dockerfile`

``` dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY src ./src
RUN npm run build && npm prune --omit=dev

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
USER node
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://127.0.0.1:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

`.dockerignore`

``` text
node_modules
.env
.git
*.log
Dockerfile*
```

`src/server.js`

``` js
const express = require('express');
const app = express();
app.get('/health', (req, res) => res.json({ ok: true }));
app.get('/', (req, res) => res.send('hi'));
const server = app.listen(3000, () => console.log('up'));
process.on('SIGTERM', () => {
  console.log('SIGTERM received, closing');
  server.close(() => process.exit(0));
});
```

Build, run and check:

``` bash
docker build -t api:1.4.0 .
docker images api:1.4.0                       # ~240 MB
docker run -d --name api -p 3000:3000 \
  --env-file prod.env \
  --read-only --cap-drop ALL --security-opt no-new-privileges \
  api:1.4.0
docker exec api whoami                        # node
docker history --no-trunc api:1.4.0 | grep -i pass   # nothing
sleep 35 && docker ps --filter name=api       # Up ... (healthy)
docker stop api && docker inspect api --format '{{.State.ExitCode}}'   # 0
```

A `docker-compose.yml` for local use:

``` yaml
services:
  api:
    build: .
    image: api:dev
    ports: ["3000:3000"]
    env_file: .env          # read at run time, not copied in
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: devonly
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10
```

(Compose file shown for reference; not run for this guide.)

------------------------------------------------------------------------

# 12. Production Dockerfile Checklist

- [ ] Multi-stage: build tools only in the build stage
- [ ] Same base family (alpine / slim) in build and runtime stages
- [ ] `package*.json` copied and `npm ci` run before source code
- [ ] `package-lock.json` committed
- [ ] `.dockerignore` excludes `.env`, `.git`, `node_modules`, keys
- [ ] `COPY src ./src`, not `COPY . .`, in the final steps
- [ ] Base image pinned (`22-alpine`, or digest), never `latest`
- [ ] A bot opens PRs for base image updates
- [ ] Your image tagged with a version and git SHA
- [ ] `USER node` (or another non-root user), files `--chown`ed
- [ ] App listens on a port above 1024, on `0.0.0.0`
- [ ] No secrets in `ENV`, `ARG` or copied files; `docker history` checked
- [ ] Build-time secrets use `RUN --mount=type=secret`
- [ ] Runtime secrets come from the platform / secret manager
- [ ] `CMD ["node", "dist/server.js"]` in exec form, no `npm start`
- [ ] SIGTERM handler closes the server and DB pool, with a timeout
- [ ] `HEALTHCHECK` (or platform probes) on a `/health` endpoint
- [ ] Liveness doesn't depend on the DB; readiness does
- [ ] Run with `--read-only`, `--cap-drop ALL`, `no-new-privileges` where possible
- [ ] Image scanned in CI (Docker Scout, Trivy or Grype)

------------------------------------------------------------------------

# 13. Interview Questions

**Q1. Why does a multi-stage build make the image smaller, and is it
only about size?** Only the last stage is shipped. Compilers, dev
dependencies and the full OS from the build stage are dropped. In our
test that was 1.84 GB down to 240 MB. It is also security: fewer
packages means fewer CVEs and no compiler for an attacker to use, and
faster pulls mean faster deploys and autoscaling.

**Q2. Your CI build takes 6 minutes even for a one-line change. What do
you check?** Layer order: if source code is copied before
`npm ci`, every change invalidates the install layer. Copy the lock
file, install, then copy code. Then check the cache survives between CI
runs (`--cache-from` / `--cache-to`), add an npm cache mount, and make
sure `.dockerignore` keeps the context small.

**Q3. You removed a password from the Dockerfile in a later commit. Is
the image safe now?** Not the images already built. `ENV` and `ARG`
values live in image config and history; files copied in an earlier
layer stay in that layer even if a later `RUN rm` deletes them. Rotate
the password, rebuild without it, and delete the old tags. For the
future, use runtime env or secret files, and `--mount=type=secret` for
build-time secrets.

**Q4. A container always takes 10 seconds to stop and exits with 137.
Why?** The app never got SIGTERM, or ignored it. Usually the CMD is in
shell form (`CMD npm start`), so PID 1 is `/bin/sh`, which does not
forward the signal. Docker waits the grace period then sends SIGKILL
(128 + 9 = 137). Fix: exec form `CMD ["node", "server.js"]`, a SIGTERM
handler that closes the server, and optionally `--init`. If nobody ran
`docker stop`, check `OOMKilled`.

**Q5. Docker says the container is unhealthy. Why didn't it restart?**
Plain Docker only reports health; restart policies react to the process
exiting. We confirmed `RestartCount: 0` with `--restart unless-stopped`.
Swarm replaces unhealthy tasks, ECS uses its health check, and
Kubernetes ignores HEALTHCHECK entirely and uses liveness and readiness
probes.

**Q6. Is running as root inside a container really a problem if the
container is isolated?** Yes. Root in the container can modify the app,
read every mounted secret and install tools, and any container escape
bug or mistake like a mounted Docker socket turns it into root on the
host. `USER node`, a read-only filesystem, dropped capabilities and
`no-new-privileges` keep the damage of a compromised dependency small.
Kubernetes can enforce it with `runAsNonRoot: true`.

------------------------------------------------------------------------

# 14. Quick Reference

``` text
Stages      FROM node:22-alpine AS build ... FROM node:22-alpine ; COPY --from=build
Layers      COPY package*.json ./ -> RUN npm ci -> COPY src ./src -> build
Install     npm ci (lock exact), npm prune --omit=dev, cache: --mount=type=cache
Ignore      .dockerignore: node_modules .env .git *.log Dockerfile* keys
Pin         node:22-alpine or node:22-alpine@sha256:... ; never :latest
Own tags    api:1.4.0 + api:<git-sha>
User        COPY --chown=node:node ... ; USER node ; port > 1024
Harden      --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges
Secrets     runtime: --env-file / platform secrets ; build: --mount=type=secret
Check       docker history --no-trunc IMAGE | grep -i pass
CMD         CMD ["node", "dist/server.js"] + SIGTERM handler + timeout < grace
Exit codes  0 clean, 137 SIGKILL / OOM, 143 SIGTERM unhandled
Health      HEALTHCHECK CMD wget -qO- http://127.0.0.1:3000/health || exit 1
Restart     plain Docker does NOT restart unhealthy; platform probes do
Probes      liveness = process answers ; readiness = DB reachable
Scan        docker scout cves / trivy image in CI
```

> **Ship only what runs, as a user who can't do much, with secrets
> handed in at the door, and let the platform hear it when you stop or
> get stuck.**
