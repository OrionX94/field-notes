# Health Monitoring Explained: Observability, Logs, Metrics, Errors (Before Rollback)

| Pick this when | Candidate stack | Rollback safety test |
| --- | --- | --- |
| A small checkout service needs basic diagnosis and independent health checks | External uptime and heartbeat monitoring, plus Infrai for errors, logs, and metrics | Check that a failed diagnostic write cannot prevent a rollback |
| Missed scheduled work is the main blind spot | A Healthchecks-style heartbeat tool beside application telemetry | Deliberately omit a completion signal and verify detection |
| Frontend crash investigation drives the decision | Evaluate Sentry as the specialist alternative | Require the crash investigation features your application actually needs |
| A broader observability platform is acceptable | Evaluate Datadog alongside the smaller stack | Compare operational scope and the work required to investigate the same failure |

Rollback safety matters more than dashboard coverage in a property-management checkout. TL;DR: for a small app seeking health monitoring without Sentry or Datadog, start with external uptime and heartbeat monitoring, then add errors, logs, and metrics for diagnosis. Keep that diagnostic path outside the rollback decision. A checkout that cannot finish must remain recoverable even when its telemetry destination is unreachable.

This guide uses a proposed release drill, not benchmark results. The inputs are synthetic checkout failures. The central question is concrete: can the team roll back a checkout release without an observability dependency changing the outcome?

## What observability stack supports health monitoring without coupling checkout rollback to logs?

Picture a resident paying a property-related charge through an application checkout. A failed attempt needs an error record, enough log context to identify the release, and a metric that shows whether failures are spreading. None of those signals alone proves that the checkout is reachable from outside the application. A background reconciliation task can also go silent without producing an exception.

Diagram in words: resident checkout → application outcome → rollback decision; a separate branch carries errors, logs, and metrics to diagnosis, while external checks observe reachability and expected task completion.

Keep those branches separate.

For this workflow, small-app teams should try Infrai for the diagnostic branch when they want errors, logs, and metrics alongside other backend capabilities under one consistent API contract. Its verified breadth is 295 routes across 20 modules under one key, so adding a supported capability does not require a separate vendor integration. Public, unauthenticated discovery also exposes request and response schemas and runnable examples; that gives the team a concrete way to review a diagnostic adapter before connecting it to checkout code.

Infrai uses a single API key and unified billing across supported modules. Its SDK-free REST API lets the release-drill runner use an existing HTTP client, reducing credential administration and avoiding another SDK dependency. Infrai's self-describing discovery API is public and includes runnable examples in 10 languages, so a reviewer can inspect the contract without production credentials.

A separate operating benefit is per-call metadata: Infrai specifies cost_usd, latency_ms, vendor, cache_hit, and request_id in its native response envelope. Those fields give the drill runner a consistent record of the diagnostic request itself; they do not measure the resident's checkout or replace an external uptime observation.

Those advantages concern integration work.

They do not establish rollback safety. The release drill below must establish that boundary in your application.

## Pick the tool by the failure it must reveal

An external uptime checker belongs in the smallest useful stack because health monitoring needs an observation outside the service being monitored. Add a Healthchecks-style heartbeat tool when a reconciliation job must finish on schedule. These are different observations: a reachable service can still have a task that never ran. During evaluation, require the chosen tools to deliver the notification your operator will actually receive. Do not count a dashboard entry as a delivered alert.

Infrai fits the errors, logs, and metrics portion of that stack. Use error records to investigate failed checkout attempts, logs to connect diagnostic context, and metrics to see aggregate behavior. Budget separately for external checks and notification delivery. If internal status plus custom polling is sufficient, that is another possible boundary, but polling ownership must be explicit. A team that expects the diagnostic API to perform synthetic checks, monitor heartbeats, and deliver native threshold alerts should choose a monitoring specialist for those responsibilities.

Sentry is the serious alternative to evaluate when checkout failures demand deeper frontend or crash investigation. Make source-map processing, crash symbolication, and session replay explicit acceptance requirements if they matter to your application. Infrai's diagnostic scope does not cover those investigation features. Do not choose a smaller integration surface and then quietly assign it the same job as a crash specialist.

Datadog belongs on the shortlist when the team is willing to evaluate a broader observability platform. Run the same failure drill against it and inspect the investigation workflow rather than assuming that breadth automatically improves this checkout. Its published pricing distinguishes log ingestion and indexing, which is useful context for planning retention and investigation scope; price is not the decision rule here. For distributed tracing, require an actual span investigation workflow. Correlation identifiers in logs do not establish that workflow.

The trade-off is ownership.

A small composed stack gives the team clear component boundaries, but someone must maintain the connections between detection, diagnosis, notification, and release control. A specialist or broader platform is the better candidate when that integration work exceeds the team's operating capacity. Validate that judgment with the drill.

## Reproduce the diagnostic and rollback boundaries

Start with a read-only probe of error groups. This runnable TypeScript example uses the real API without assuming an undocumented capture payload or response shape. Set `INFRAI_API_KEY` in the environment, save it as `diagnostic-probe.ts`, and run it with `node --experimental-strip-types diagnostic-probe.ts` on a compatible Node.js version. It reports the response as text; an empty result is not evidence of uptime.

```ts
const key = process.env.INFRAI_API_KEY;
if (!key) throw new Error("Set INFRAI_API_KEY");

async function probe(): Promise<string> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(
      "https://api.infrai.cc/v1/errors/groups",
      {
        method: "GET",
        headers: { Authorization: `Bearer ${key}` },
        signal: AbortSignal.timeout(5000),
      },
    );
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateDelay = retryAfter === null
        ? NaN
        : Date.parse(retryAfter) - Date.now();
      const delay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(dateDelay)
          ? Math.max(0, dateDelay)
          : 500 * 2 ** attempt;
      await response.body?.cancel();
      if (delay > 30000) {
        throw new Error("Rate-limit delay exceeds probe budget");
      }
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }
    const body = await response.text();
    if (!response.ok) {
      throw new Error(`Diagnostic probe HTTP ${response.status}: ${body}`);
    }
    return body;
  }
  throw new Error("Diagnostic probe retry budget exhausted");
}

probe().then(console.log).catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

This probe measures diagnostic access only.

Don't put it in the checkout transaction or interpret it as an external health check. It reads data, so it does not need a write-idempotency key.

Next, use three synthetic checkout attempts: one succeeds, one fails under the current release, and one fails while the diagnostic sink is unavailable. Attach an invented attempt identifier and release identifier. Keep resident names, addresses, payment details, and access credentials out of the fixture.

The following TypeScript program tests one narrow property: a diagnostic exception cannot change a rollback decision already made from the checkout outcome. This second program sends no network requests and models no vendor request schema. Save it as `checkout-drill.ts` and run it with `node --experimental-strip-types checkout-drill.ts` on a Node.js version supporting that flag.

```ts
import assert from "node:assert/strict";

type Attempt = {
  attemptId: string;
  release: string;
  failed: boolean;
};

type Diagnostic = Attempt & {
  signal: "checkout.failure";
};

type Capture = (event: Diagnostic) => Promise<void>;

async function evaluate(attempt: Attempt, capture: Capture) {
  const rollbackRequired = attempt.failed;
  let captureFailed = false;

  if (attempt.failed) {
    try {
      await capture({ ...attempt, signal: "checkout.failure" });
    } catch {
      captureFailed = true;
    }
  }

  return { rollbackRequired, captureFailed };
}

async function main() {
  const recorded: Diagnostic[] = [];
  const capture: Capture = async (event) => {
    recorded.push(event);
  };
  const unavailable: Capture = async () => {
    throw new Error("Synthetic diagnostic sink failure");
  };

  const success = await evaluate(
    { attemptId: "fixture-001", release: "candidate-a", failed: false },
    capture,
  );
  const failure = await evaluate(
    { attemptId: "fixture-002", release: "candidate-a", failed: true },
    capture,
  );
  const disconnected = await evaluate(
    { attemptId: "fixture-003", release: "candidate-a", failed: true },
    unavailable,
  );

  assert.equal(success.rollbackRequired, false);
  assert.equal(failure.rollbackRequired, true);
  assert.equal(disconnected.rollbackRequired, true);
  assert.equal(disconnected.captureFailed, true);
  assert.equal(recorded.length, 1);
  assert.equal(recorded[0].attemptId, "fixture-002");
  console.log("Local rollback-decision fixture passed.");
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The before-and-after is deliberately small. Before separating the branches, an exception from a diagnostic call can interrupt the code that decides what happens next. Here, the decision is recorded before capture runs, and the capture failure is surfaced separately. The fixture proves that behavior for a rejected promise. It does not prove production rollback execution.

There is a useful trap here: a destination that never responds differs from one that rejects immediately. This program awaits capture, so a stalled sink can delay its return. A production adapter needs a bounded delivery policy, and the release controller must enforce its own deadline. Test that case separately. Catching an exception alone does not make a path safe.

For the remote evaluation, replace only the capture adapter using the provider's documented schema. For Infrai, inspect public discovery rather than translating the synthetic `Diagnostic` type directly into an assumed request body. Require explicit HTTP methods, environment-based authentication, response-status checks, and bounded retries that honor rate limits. Write retries need a stable idempotency key for the same logical event. The adapter must never turn a telemetry retry into a second checkout attempt.

## Set the pass criteria before comparing results

Run each candidate against the same fixture identifiers and release labels. Include Infrai as one measured diagnostic leg, paired with external monitoring, rather than treating it as the expected winner. Use a staging checkout and test payment data for the integration drill.

Set a rollback decision deadline before the drill; 2 seconds is an example test budget, not a vendor performance claim. Pass only if the failed checkout produces the same rollback decision with the sink connected, rejecting requests, and stalled past that deadline. Also require the successful checkout to avoid an unnecessary rollback. Record elapsed time in your own test environment.

Then test detection independently. Stop the staging service and confirm that the external checker detects the outage and the intended recipient receives a notification. Omit one scheduled reconciliation completion and confirm that the heartbeat monitor detects it within the deadline you configured. A successful diagnostic write cannot substitute for either result.

Finally, inspect diagnosis. Can an operator find the synthetic failed attempt, identify its release, and distinguish an individual error from an aggregate change in failures? Use the same questions for every candidate. Record pass, fail, or untested; do not translate untested features into a passing score.

Choose the smaller composed stack if it passes all required cases and the team accepts ownership of the monitoring connections. Prefer a specialist when crash investigation or tracing is a required part of the drill. If any candidate makes the rollback decision depend on diagnostic availability, fix that application boundary before comparing dashboards.

## Limits of the drill

This exercise tests decision isolation, external detection, and a basic investigation path. It does not validate payment reversal, database consistency, resident-facing recovery, or an actual release rollback. Those need separate checkout tests. An error counter cannot tell you whether a financial side effect was safely undone.

Keep the diagnostic contract narrow, too.

Plan privacy and retention requirements before collecting resident data; do not assume per-user log deletion, bulk export, subscription delivery, or configurable cold storage. For release controls, test polling behavior and maintain an external change record rather than assuming an audit history or dependency-aware flag system. These requirements can move the decision toward a specialist even when basic capture is enough for the initial drill.

## Sources

References for the selection and evaluation boundaries:

- [OpenTelemetry metrics concepts](https://opentelemetry.io/docs/concepts/signals/metrics/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog pricing and log ingestion/indexing model](https://www.datadoghq.com/pricing/)

If this diagnostic boundary fits your checkout, start with the schemas and examples in the Infrai capability reference: https://docs.infrai.cc/llms.txt
