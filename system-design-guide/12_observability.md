<p align="center">
  <a href="https://topmate.io/codewithayaann/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Logs, Metrics and Traces --- Step-by-Step Deep Dive

A practical guide to making a backend observable: when something breaks
at 3 AM, you should be able to answer "who is affected, since when, and
where is the time going" in minutes, not hours.

Code samples are Node (Express, pino, prom-client, OpenTelemetry).
Section 11 has a complete server that puts the logging and metrics
rules together. It was run on Node 24 with pino 9, prom-client 15 and
Express 4, and the output shown there was captured from that run.
Python, Java and Go notes are added where the tooling differs.

The key principle:

> **Logs tell you what happened to one request. Metrics tell you how
> many requests it happened to. Traces tell you where the time went.
> You need all three, joined by one ID.**

``` mermaid
flowchart LR
    U[User request] --> APP[Your service]
    APP -->|"JSON lines + reqId"| L[(Log store)]
    APP -->|"counters + histograms"| M[(Metrics DB)]
    APP -->|"spans + traceId"| T[(Trace backend)]
    M --> A[Alerts]
    A --> O[On-call engineer]
    O -->|"jump by reqId / traceId"| L
    O --> T
```

The 8 steps covered here:

``` text
1. Structured logs
2. Request ID everywhere
3. Levels and no secrets
4. The golden signals
5. Watch cardinality
6. Trace every hop
7. Sample smartly
8. Alert on symptoms
```

------------------------------------------------------------------------

# 1. Why "We Have Logs" Is Not Enough

Most teams have some logs. Outages still take hours because of three
gaps:

-   **Logs you cannot query:** free-text sentences, different on every
    line, so the only tool is `grep`.
-   **No way to count:** a log line tells you one checkout failed. It
    cannot tell you 2% of checkouts have failed since 10:42.
-   **No view across services:** each service logs on its own, so
    nobody can see that 2.4 s of a 3 s request was spent in one
    downstream call.

| Signal | Answers | Cost driver | Keep for |
|---|---|---|---|
| Logs | What happened to this request? | Bytes per line x lines | Days to weeks |
| Metrics | How many, how fast, how often? | Number of series | Months |
| Traces | Where did the time go across hops? | Spans stored | Days |

A useful first question for every new feature:

> **If this breaks in production, which log field, which metric and
> which span will tell me?**

------------------------------------------------------------------------

# 2. Structured Logs

## 2.1 The Wrong Way

``` js
console.log('payment failed for ' + user.id + ' ' + err.message);
```

Problems:

-   You cannot filter by user, by error code or by order without a
    regex.
-   Every line has a different shape, so log tools cannot index the
    values.
-   Multi-line stack traces get split into many separate "events".

## 2.2 The Right Way

Log one JSON object per line. Put every value in its own field and keep
the message short and fixed.

``` js
const pino = require('pino');
const log = pino();

log.error(
  { userId: user.id, orderId: order.id, code: err.code },
  'payment failed'
);
```

Output (one line):

``` json
{"level":50,"time":1796704591666,"userId":"u_81","orderId":"o_9","code":"card_declined","msg":"payment failed"}
```

Now the log store can answer `code = "card_declined"` and group or chart
by `userId` without any parsing.

``` mermaid
flowchart LR
    A[App writes JSON<br/>to stdout] --> B[Agent on the node<br/>Fluent Bit / Vector]
    B --> C[Log store<br/>Loki / Elastic / CloudWatch]
    C --> D[Query by field<br/>code, userId, reqId]
```

## 2.3 Rules for Good Log Events

| Rule | Why |
|---|---|
| Fixed message, variable fields | `'payment failed'` groups cleanly; IDs go in fields |
| Write to stdout, not files | The platform ships it; no log rotation in the app |
| One event per line | Stack traces stay one event (pino puts `err.stack` in a field) |
| Same field names everywhere | `userId` in one service and `user_id` in another breaks joins |
| Log the error object, not just the message | Keeps `type`, `stack` and `code` |

For errors, pass the error under the `err` key so the serializer keeps
the stack:

``` js
log.error({ err, orderId: order.id }, 'payment failed');
```

## 2.4 By Language

| Language | Structured logger |
|---|---|
| Node | pino (fast, JSON by default), winston with JSON format |
| Java | Logback or Log4j2 with a JSON encoder, plus MDC for context |
| Python | structlog, or `logging` with a JSON formatter |
| Go | `log/slog` (standard library since Go 1.21), zap, zerolog |

------------------------------------------------------------------------

# 3. Request ID Everywhere

## 3.1 The Wrong Way

``` js
log.info('order created');
```

With 40 pods writing 1,000 lines a second, nobody can tell which of
those lines belong to the request a customer is complaining about.

## 3.2 The Right Way

Give every request an ID at the edge, attach it to every log line with a
child logger, pass it to downstream calls, and send it back to the
client.

``` js
const { randomUUID } = require('node:crypto');

app.use((req, res, next) => {
  req.id = req.get('x-request-id') ?? randomUUID();
  req.log = log.child({ reqId: req.id });
  res.set('x-request-id', req.id);
  next();
});

app.get('/orders/:id', (req, res) => {
  req.log.info({ orderId: req.params.id }, 'order loaded');
  res.json({ id: req.params.id });
});
```

Every line written through `req.log` now carries `reqId`. One search
returns the whole story of that request. This middleware is part of the
tested server in section 11.

``` mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant A as Orders API
    participant P as Payments
    C->>G: POST /checkout
    G->>A: x-request-id: abc-123
    A->>A: log {reqId: abc-123, ...}
    A->>P: x-request-id: abc-123
    P->>P: log {reqId: abc-123, ...}
    P-->>A: 200
    A-->>C: 201 + x-request-id: abc-123
```

## 3.3 Edge Cases

-   **Trust at the edge:** a client can send any `x-request-id`.
    Accept it from your own gateway, but cap its length (for example
    128 characters) and allowed characters so nobody can inject huge or
    odd values into your logs.
-   **Background jobs:** a queue consumer has no HTTP request. Put the
    ID in the message when you publish it, and create a child logger
    from it when you consume it.
-   **Async code:** passing `req.log` around works but is easy to
    forget. Node's `AsyncLocalStorage`, Java's MDC and Python's
    `contextvars` carry the ID through async calls automatically.
-   **With tracing:** once you add OpenTelemetry (step 6), log the
    `traceId` too, so you can jump from a log line straight to its
    trace.

## 3.4 Headers

| Header | Purpose |
|---|---|
| `x-request-id` | Common convention, set by many load balancers and gateways |
| `traceparent` | W3C Trace Context: trace ID, parent span ID, sampled flag |
| Response header | Return the ID so support can ask the user for it |

------------------------------------------------------------------------

# 4. Levels and No Secrets

## 4.1 The Wrong Way

``` js
log.info({ body: req.body }, 'login');
// password and OTP are now in your log store
```

Logs are copied to many places: the log store, backups, exports, the
laptop of whoever downloaded them. A password written once is very hard
to fully remove.

## 4.2 The Right Way

Set the level from config and redact sensitive paths in the logger
itself, so a careless log call cannot leak them.

``` js
const log = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: ['body.password', 'body.otp', 'req.headers.authorization'],
});

log.info({ body: req.body }, 'login attempt');
```

Real output from the tested server (section 11), with `time`, `pid` and
`hostname` removed for space:

``` json
{"level":30,"reqId":"ffdcf482-...","body":{"email":"a@b.c","password":"[Redacted]","otp":"[Redacted]"},"msg":"login attempt"}
```

Note the email was still logged. Redaction only covers the paths you
list. Personal data like email and phone number also needs a decision:
redact it, hash it, or keep it with a short retention.

The safest rule is still: **do not log whole request bodies**. Log the
few fields you need.

## 4.3 What Each Level Means

| Level | Use it when | Example |
|---|---|---|
| `fatal` | The process is about to exit | Cannot connect to DB at start |
| `error` | A user or job is affected | Payment failed, 500 returned |
| `warn` | Something went wrong but was handled | Retried, used fallback, slow call |
| `info` | Normal, important business events | Order created, user signed up |
| `debug` | Detail for development | Query params, cache hit or miss |

Keep `debug` off in production by default. Many teams allow changing the
level at runtime (an admin endpoint or a config flag) so they can turn
on debug for a few minutes during an incident without a deploy.

## 4.4 Never Log

``` text
Passwords, OTPs, PINs
Authorization headers, session cookies, API keys, JWTs
Full card numbers, CVV, bank account numbers
Government IDs
Full request or response bodies of auth and payment routes
```

------------------------------------------------------------------------

# 5. The Golden Signals

## 5.1 The Wrong Way

``` js
log.info({ ms: Date.now() - t0 }, 'request done');
// p99? error rate? grep + awk every time
```

Logs can hold durations, but every question ("what is p99 for checkout
right now?") becomes a slow full-text query over gigabytes.

## 5.2 The Right Way

Measure every request with one histogram, labelled by method, route and
status. From that single metric you get traffic, errors and latency.

``` js
const client = require('prom-client');

const dur = new client.Histogram({
  name: 'http_request_seconds',
  help: 'HTTP request duration in seconds',
  labelNames: ['method', 'route', 'status'],
  buckets: [0.01, 0.05, 0.1, 0.25, 0.5, 1, 2.5],
});

app.use((req, res, next) => {
  const end = dur.startTimer({ method: req.method });
  res.on('finish', () => {
    const route = req.route ? req.baseUrl + req.route.path : 'unmatched';
    end({ route, status: res.statusCode });
  });
  next();
});

app.get('/metrics', async (req, res) => {
  res.set('Content-Type', client.register.contentType);
  res.end(await client.register.metrics());
});
```

Real `/metrics` output from the tested server after 3 order reads, 1
failed login and 1 unknown URL:

``` text
http_request_seconds_count{method="GET",route="/orders/:id",status="200"} 3
http_request_seconds_count{method="POST",route="/login",status="401"} 1
http_request_seconds_count{method="GET",route="unmatched",status="404"} 1
```

Notice `/orders/:id`, not `/orders/42`. That is step 5.

## 5.3 The Four Signals

| Signal | Question | PromQL |
|---|---|---|
| Traffic | How busy are we? | `sum by (route) (rate(http_request_seconds_count[5m]))` |
| Errors | How many fail? | `sum(rate(http_request_seconds_count{status=~"5.."}[5m]))` |
| Latency | How slow for most users? | `histogram_quantile(0.99, sum by (le, route) (rate(http_request_seconds_bucket[5m])))` |
| Saturation | How close to full? | DB pool in use, queue depth, CPU, memory |

``` mermaid
flowchart TB
    H[http_request_seconds<br/>histogram] --> T[Traffic<br/>rate of _count]
    H --> E[Errors<br/>rate of _count where status is 5xx]
    H --> L[Latency<br/>histogram_quantile on _bucket]
    S[Pool, queue and CPU gauges] --> SA[Saturation]
```

## 5.4 Why Histograms, Not Averages

-   An average hides the tail. If 99 requests take 50 ms and 1 takes
    5 s, the average is about 100 ms and looks fine.
-   p99 tells you what the slowest 1% feel. Those are often your
    biggest customers with the most data.
-   Histograms can be summed across pods before computing a percentile.
    Client-side "summary" quantiles cannot be averaged across pods
    correctly.
-   Pick buckets around your targets. If your SLO is 300 ms, have
    buckets near it (0.25, 0.5) so the estimate is accurate there.

## 5.5 RED and USE

| Method | For | Signals |
|---|---|---|
| RED | Request-driven services | Rate, Errors, Duration |
| USE | Resources (DB, disk, pool) | Utilization, Saturation, Errors |

------------------------------------------------------------------------

# 6. Watch Cardinality

## 6.1 The Wrong Way

``` js
dur.labels({ userId: req.user.id, url: req.originalUrl });
```

In Prometheus-style systems, **every unique combination of label values
is a separate time series**, stored in memory. One label with 2 million
possible values creates up to 2 million series, multiplied by every
other label.

## 6.2 The Right Way

``` js
dur.labels({ route: req.route.path, method: req.method, status: res.statusCode });
// /orders/:id is one series, whatever the id
```

I measured this with prom-client 15: one counter incremented for 20,000
different users.

``` js
for (let i = 0; i < 20000; i++) {
  byUser.inc({ userId: 'u' + i });
  byRoute.inc({ route: routes[i % 3] });
}
```

``` text
by_user_total series = 20000
by_route_total series = 3
```

Same traffic, same counter type: 20,000 series versus 3.

``` mermaid
flowchart LR
    R[20,000 requests] --> U["label: userId"]
    R --> P["label: route"]
    U --> U2[20,000 series<br/>memory grows with users]
    P --> P2[3 series<br/>fixed size]
```

## 6.3 Series Math

Total series for one metric is roughly the product of the number of
values of each label:

``` text
http_request_seconds (histogram, 7 buckets + inf + sum + count = 10 series per combo)
  route    30 values
  method    4 values
  status    8 values
  = 30 x 4 x 8 x 10 = 9,600 series per pod

Add userId with 100,000 values
  = 960,000,000 series   (will not fit)
```

## 6.4 Label Rules

| Good labels | Bad labels |
|---|---|
| `route` (template, e.g. `/orders/:id`) | Full URL with IDs or query strings |
| `method`, `status` or status class | `userId`, `email`, `orderId`, `sessionId` |
| `region`, `service`, `version` | Timestamps, request IDs |
| Error code from a fixed list | Raw error messages |

High-cardinality values still matter for debugging. Put them in **logs
and trace attributes**, which are built to store per-request detail.

Unmatched routes are a common leak: a scanner hitting 50,000 random
URLs creates 50,000 series if you label by path. The tested server maps
them to `route="unmatched"`.

------------------------------------------------------------------------

# 7. Trace Every Hop

## 7.1 The Wrong Way

``` text
api:       POST /checkout 3,100 ms
cart:      ok
payments:  ok
fraud:     ok
```

Every service says "ok" and the request still took 3 s. Without a trace
you guess, and teams spend hours pointing at each other.

## 7.2 The Right Way

Use OpenTelemetry. Start the SDK before your app code loads so the
auto-instrumentation can patch HTTP, Express, database and Redis
clients.

``` js
// tracing.js   run with: node -r ./tracing.js app.js
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-http');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');

const sdk = new NodeSDK({
  serviceName: 'orders-api',
  traceExporter: new OTLPTraceExporter(),
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();

process.on('SIGTERM', () => {
  sdk.shutdown().finally(() => process.exit(0));
});
```

This file was syntax-checked with `node --check`; the OpenTelemetry
packages themselves were not run for this guide. The exporter sends to
`http://localhost:4318/v1/traces` by default, or to
`OTEL_EXPORTER_OTLP_ENDPOINT` if set.

What you get: one trace per request, made of spans. Each outgoing HTTP
call carries a `traceparent` header, so the next service adds its spans
to the same trace.

``` mermaid
sequenceDiagram
    participant API as api (POST /checkout)
    participant CART as cart
    participant PAY as payments
    participant FR as fraud
    API->>CART: GET /cart (120 ms)
    CART-->>API: 200
    API->>PAY: POST /charge
    PAY->>FR: POST /score (2,400 ms)
    FR-->>PAY: 200
    PAY-->>API: 200 (2,700 ms)
    Note over API,FR: One traceId across all spans. The waterfall shows fraud took 2.4 s of 3.1 s
```

## 7.3 Anatomy of a Trace

``` text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             |  |                                |                |
          version  trace-id (32 hex)       parent span id     flags (01 = sampled)
```

| Term | Meaning |
|---|---|
| Trace | The whole journey of one request |
| Span | One unit of work: an HTTP call, a query, a function |
| Attributes | Key-value detail on a span (`http.route`, `db.system`, `order.id`) |
| Context propagation | Passing trace ID and parent span ID to the next hop |

## 7.4 Add Your Own Spans for Business Steps

``` js
const { trace } = require('@opentelemetry/api');
const tracer = trace.getTracer('checkout');

async function priceCart(cart) {
  return tracer.startActiveSpan('price-cart', async (span) => {
    try {
      span.setAttribute('cart.items', cart.items.length);
      return await computePrice(cart);
    } catch (err) {
      span.recordException(err);
      span.setStatus({ code: 2 }); // SpanStatusCode.ERROR
      throw err;
    } finally {
      span.end();
    }
  });
}
```

Always call `span.end()` in `finally`, or the span never gets exported.

## 7.5 By Language and Backend

| Language | Setup |
|---|---|
| Node | `@opentelemetry/sdk-node` + auto-instrumentations, loaded with `-r` |
| Java | OpenTelemetry Java agent: `java -javaagent:opentelemetry-javaagent.jar` |
| Python | `opentelemetry-instrument python app.py` |
| Go | Manual: `otelhttp` wrappers and the OTel SDK |

| Backend | Type |
|---|---|
| Jaeger, Grafana Tempo, Zipkin | Open source |
| Datadog, Honeycomb, New Relic, AWS X-Ray | Hosted |

Because OpenTelemetry uses OTLP, you can switch backends by changing the
exporter endpoint, not your code.

------------------------------------------------------------------------

# 8. Sample Smartly

## 8.1 The Wrong Way

``` js
const { AlwaysOnSampler } = require('@opentelemetry/sdk-trace-base');
const sdk = new NodeSDK({ sampler: new AlwaysOnSampler() });
// 5,000 rps x 20 spans each = 100,000 spans per second stored
```

At high traffic, storing every span can cost more than the service you
are watching, and 99% of those traces are fast, successful and
identical.

## 8.2 The Right Way

Sample a fixed share of new traces at the first hop, and let every
downstream service follow the parent's decision so traces stay whole.

``` js
const {
  ParentBasedSampler,
  TraceIdRatioBasedSampler,
} = require('@opentelemetry/sdk-trace-base');

const sdk = new NodeSDK({
  sampler: new ParentBasedSampler({
    root: new TraceIdRatioBasedSampler(0.1), // keep 10% of new traces
  }),
  // ...exporter and instrumentations as before
});
```

The same can be set without code:

``` text
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

## 8.3 Head vs Tail Sampling

``` mermaid
flowchart TB
    subgraph Head["Head sampling (in the app)"]
        H1[Request starts] --> H2{Keep 10%?}
        H2 -->|yes| H3[Record all spans]
        H2 -->|no| H4[Record nothing]
    end
    subgraph Tail["Tail sampling (in the collector)"]
        T1[All spans sent to collector] --> T2[Wait for trace to finish]
        T2 --> T3{Error or slow?}
        T3 -->|yes| T4[Keep 100%]
        T3 -->|no| T5[Keep 5%]
    end
```

| | Head sampling | Tail sampling |
|---|---|---|
| Decided | At the first span | After the trace finishes |
| Keeps all errors? | No, decided before the error happens | Yes |
| Cost in the app | Lowest | Apps send everything to the collector |
| Where | SDK sampler | OpenTelemetry Collector `tail_sampling` processor |

Head sampling alone can drop the one trace you need, because the
decision is made before anyone knows the request will fail. To **keep
the errors**, use tail sampling in the Collector with policies like
"status is ERROR" and "latency over 1 s", plus a small probability for
everything else. All spans of one trace must reach the same collector
instance for this to work (use a load-balancing exporter by trace ID).

## 8.4 Rules

-   Never sample logs of errors or metrics. Sampling is for traces.
-   Metrics are already cheap aggregates; they count 100% of traffic.
-   Start with 10% (or less at high volume) and tune by cost.
-   Low-traffic services can keep 100%.

------------------------------------------------------------------------

# 9. Alert on Symptoms

## 9.1 The Wrong Way

``` yaml
- alert: HighCPU
  expr: avg(rate(process_cpu_seconds_total[1m])) > 0.8
  for: 1m
```

High CPU is a cause, not a symptom. A batch job or a GC spike can push
CPU to 85% while every user is fine, and the on-call gets paged at 3 AM.
Worse, a real outage (a bad config returning 500s fast) can have low
CPU and fire nothing.

## 9.2 The Right Way

Page on what users feel: error rate and latency, held for a few minutes.

``` yaml
groups:
  - name: checkout
    rules:
      - alert: CheckoutErrorRateHigh
        expr: |
          sum(rate(http_request_seconds_count{route="/checkout",status=~"5.."}[5m]))
            /
          sum(rate(http_request_seconds_count{route="/checkout"}[5m]))
            > 0.02
        for: 5m
        labels:
          severity: page
        annotations:
          summary: "Checkout 5xx above 2% for 5 minutes"
          runbook_url: "https://wiki.example.com/runbooks/checkout-errors"

      - alert: CheckoutLatencyHigh
        expr: |
          histogram_quantile(0.99,
            sum by (le) (rate(http_request_seconds_bucket{route="/checkout"}[5m]))
          ) > 1
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "Checkout p99 above 1 s for 10 minutes"
          runbook_url: "https://wiki.example.com/runbooks/checkout-latency"
```

Note the `sum(...)` on both sides of the division: without it,
Prometheus divides series one label set at a time, and you get one
noisy ratio per pod and status instead of one number.

``` mermaid
flowchart LR
    M[Metrics] --> R{Rule true<br/>for 5 minutes?}
    R -->|no| X[Nothing]
    R -->|yes| S{Severity}
    S -->|page| P[Phone call<br/>users hurting now]
    S -->|ticket| T[Ticket<br/>fix this week]
    P --> RB[Runbook link<br/>first steps]
```

## 9.3 Page vs Ticket

| Page (wake someone up) | Ticket (business hours) |
|---|---|
| Error rate above SLO | CPU or memory trending up |
| p99 latency above SLO | Disk 80% full |
| Zero successful orders in 10 min | Certificate expires in 14 days |
| Queue age growing (jobs not processed) | One pod restarting now and then |

## 9.4 SLOs and Burn Rate

An SLO turns "fast enough" into a number:

``` text
SLO: 99.9% of checkout requests succeed over 30 days
Error budget: 0.1% = about 43 minutes of full outage per 30 days
```

Instead of a fixed threshold, mature teams alert on **burn rate**: how
fast you are spending the error budget. A common pair from the Google
SRE workbook: page if you are burning 14.4x faster than allowed over
1 hour (and 5 minutes), ticket if 1x over 3 days. This catches big
outages fast and slow leaks eventually, with few false pages.

## 9.5 Every Alert Needs

-   A clear summary a half-awake person can understand.
-   A runbook link: what to check first, how to roll back, who to call.
-   An owner. An alert nobody owns gets muted.
-   A review: if an alert fired and nobody needed to act, fix or delete
    it.

------------------------------------------------------------------------

# 10. How the Three Signals Work Together in an Incident

``` mermaid
sequenceDiagram
    participant AL as Alert
    participant OC as On-call
    participant MD as Metrics dashboard
    participant TR as Traces
    participant LG as Logs
    AL->>OC: Checkout 5xx above 2% since 10:42
    OC->>MD: Which route, which status, which version?
    MD-->>OC: /checkout, 502, only version 1.8.3
    OC->>TR: Error traces for /checkout after 10:42
    TR-->>OC: payments span fails, 30 s timeout to fraud
    OC->>LG: Search traceId of one failed trace
    LG-->>OC: "fraud client: TLS handshake failed"
    OC->>OC: Roll back 1.8.3, write a follow-up ticket
```

Metrics found **that** it broke and **when**. Traces found **where**.
Logs found **why**.

------------------------------------------------------------------------

# 11. Full Working Example (Tested)

A small Express server with structured logs, a request ID, redaction,
and a route-labelled histogram. Run on Node 24 with `pino@9`,
`prom-client@15` and `express@4`.

``` js
// server.js  ->  npm i express@4 pino@9 prom-client@15 && node server.js
const express = require('express');
const pino = require('pino');
const { randomUUID } = require('node:crypto');
const client = require('prom-client');

const log = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: ['body.password', 'body.otp', 'req.headers.authorization'],
});

const dur = new client.Histogram({
  name: 'http_request_seconds',
  help: 'HTTP request duration in seconds',
  labelNames: ['method', 'route', 'status'],
  buckets: [0.01, 0.05, 0.1, 0.25, 0.5, 1, 2.5],
});

const app = express();
app.use(express.json());

app.use((req, res, next) => {
  req.id = req.get('x-request-id') ?? randomUUID();
  req.log = log.child({ reqId: req.id });
  res.set('x-request-id', req.id);
  const end = dur.startTimer({ method: req.method });
  res.on('finish', () => {
    const route = req.route ? req.baseUrl + req.route.path : 'unmatched';
    end({ route, status: res.statusCode });
    req.log.info({ route, status: res.statusCode }, 'request done');
  });
  next();
});

app.get('/orders/:id', (req, res) => {
  req.log.info({ orderId: req.params.id }, 'order loaded');
  res.json({ id: req.params.id });
});

app.post('/login', (req, res) => {
  req.log.info({ body: req.body }, 'login attempt');
  res.status(401).json({ error: 'bad credentials' });
});

app.get('/metrics', async (req, res) => {
  res.set('Content-Type', client.register.contentType);
  res.end(await client.register.metrics());
});

app.listen(3099, () => log.info('listening on 3099'));
```

Requests sent:

``` bash
curl -i -H 'x-request-id: abc-123' localhost:3099/orders/42
curl localhost:3099/orders/43
curl localhost:3099/orders/44
curl -X POST -H 'content-type: application/json' \
  -d '{"email":"a@b.c","password":"hunter2","otp":"123456"}' localhost:3099/login
curl localhost:3099/nope
curl localhost:3099/metrics
```

Results captured from that run (`time`, `pid` and `hostname` removed
from log lines for space):

``` text
Response header:  x-request-id: abc-123

{"level":30,"reqId":"abc-123","orderId":"42","msg":"order loaded"}
{"level":30,"reqId":"abc-123","route":"/orders/:id","status":200,"msg":"request done"}
{"level":30,"reqId":"7cf7595e-59d3-4fc3-a9d3-8a61e306c984","orderId":"43","msg":"order loaded"}
{"level":30,"reqId":"ffdcf482-99c4-4ef8-88b3-6a255bf4797f","body":{"email":"a@b.c","password":"[Redacted]","otp":"[Redacted]"},"msg":"login attempt"}
{"level":30,"reqId":"3547c9e9-8026-4f90-bdf6-c8b8d979c6b4","route":"unmatched","status":404,"msg":"request done"}

http_request_seconds_count{method="GET",route="/orders/:id",status="200"} 3
http_request_seconds_count{method="POST",route="/login",status="401"} 1
http_request_seconds_count{method="GET",route="unmatched",status="404"} 1
```

What it shows:

-   The client's request ID was reused and returned; others got a UUID.
-   Both log lines of one request share the same `reqId`.
-   Password and OTP were redacted; email was not (it was not listed).
-   Three different order IDs became **one** metric series.
-   The unknown URL went to `route="unmatched"`, not a new series.

------------------------------------------------------------------------

# 12. Checklist

``` text
Logs
[ ] JSON, one event per line, to stdout
[ ] Fixed messages, IDs in fields
[ ] reqId (and traceId) on every line
[ ] Levels mean something; debug off in prod
[ ] Passwords, tokens, cookies redacted in the logger config
[ ] No full request bodies on auth or payment routes

Metrics
[ ] One request histogram: method, route, status
[ ] Route templates, never raw URLs
[ ] No userId, email or other unbounded labels
[ ] Saturation gauges: DB pool, queue depth, memory
[ ] Buckets around your latency targets

Traces
[ ] OpenTelemetry loaded before app code
[ ] traceparent passed on every outgoing call
[ ] Custom spans for key business steps
[ ] Parent-based ratio sampling in the SDK
[ ] Tail sampling keeps errors and slow traces

Alerts
[ ] Page on error rate and latency, with for: 5m or more
[ ] Cause alerts (CPU, disk) go to tickets
[ ] Every alert has a runbook link and an owner
```

------------------------------------------------------------------------

# 13. Interview Questions

**Q1. What is the difference between logs, metrics and traces?**
Logs are detailed events for one request. Metrics are cheap numeric
aggregates over all requests (counts, histograms). Traces show the path
and timing of one request across services. Metrics alert you, traces
locate the problem, logs explain it.

**Q2. Why are structured logs better than plain text?**
Each value is a field, so the log store can filter, count and group by
it without regexes, and every line has the same shape. Stack traces stay
one event.

**Q3. What is metric cardinality and why does it matter?**
Each unique combination of label values is its own time series, held in
memory. A label like `userId` multiplies series by the number of users
and can crash Prometheus. Keep labels to small, fixed sets and put
per-request IDs in logs and traces.

**Q4. Why use p99 instead of average latency?**
The average hides the slow tail. p99 shows what the slowest 1% of
requests feel, often the heaviest users. Use histograms so percentiles
can be aggregated across instances.

**Q5. Head sampling vs tail sampling?**
Head sampling decides at the first span, is cheap, but can drop the
error trace you needed. Tail sampling decides in the collector after
the trace ends, so it can keep all errors and slow traces, at the cost
of sending all spans to the collector.

**Q6. Why alert on symptoms instead of causes?**
Users feel errors and latency, not CPU. Cause alerts fire when nothing
is wrong (alert fatigue) and miss outages that do not move the cause
metric. Page on symptoms tied to an SLO, ticket on causes.

------------------------------------------------------------------------

# 14. Quick Reference

``` text
Structured logs          JSON fields, not sentences
Request ID everywhere    one search, whole story
Levels, no secrets       redact in the logger
Golden signals           latency, traffic, errors, saturation
Watch cardinality        route, never userId
Trace every hop          OpenTelemetry + traceparent
Sample smartly           ratio at head, keep errors at tail
Alert on symptoms        user pain, not CPU
```

> **Good observability means the on-call can go from "alert fired" to
> "this line of this service" without guessing.**
