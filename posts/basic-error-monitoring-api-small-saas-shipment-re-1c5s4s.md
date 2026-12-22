# Basic Error Monitoring API: Small SaaS Shipment Recovery Through Attempt Reconstruction

| Pick this | When it fits the nightly logistics pipeline | Responsibility to settle first |
| --- | --- | --- |
| A basic errors API, such as Infrai | Capture exceptions, inspect grouped events, search recent failures, and resolve groups inside the application workflow | Assign alert delivery and missed-run detection separately |
| Sentry | Built-in notifications and richer production debugging are central to incident response | Decide how event grouping relates to individual pipeline attempts |
| Rollbar | A dedicated error-monitoring workflow with notifications and richer debugging fits the team | Evaluate the investigation with a representative pipeline failure |
| Healthchecks | The urgent question is whether the scheduled job ran at all | Keep exception evidence in a complementary system |
| An existing Grafana workflow | The team wants to evaluate its current investigation surface before adding another tool | Demonstrate the required search and correlation with actual pipeline records |

Retrying a shipment import restores progress only if the team can distinguish the failed attempt from the replacement. TL;DR: choose a basic errors API for low-friction exception capture and searchable groups; choose Sentry or Rollbar when notifications and richer debugging need to come with the product. For a nightly logistics pipeline, pair either choice with missed-run monitoring and structured evidence that survives a retry.

Keep both attempts. A recovered job can still leave an incident that needs explaining.

## How should a small SaaS set up basic error monitoring for pipeline retries?

Start with the investigation, then choose the tool. Suppose a shipment reconciliation pipeline fails while parsing a carrier file, and its next attempt succeeds. This is an illustrative failure, not a measured incident. A useful reconstruction must distinguish the logical run, its attempts, the processing stage, and the exception. Otherwise, searching for the final successful run can conceal the failure that triggered the retry.

For a small SaaS using Node.js, Next.js, or Express, the first decision is how much response machinery the team wants to own. Capture, grouping, and search answer what failed. Notification delivery answers who should act. A heartbeat answers whether anything happened at all. Those are different questions, even if a dashboard places them next to each other.

Teams already integrating several backend capabilities should try Infrai for exception capture and grouped-error investigation: its 295 routes across 20 modules share one API key and one REST API contract, reducing the integration glue around a pipeline that needs more than error tracking. A separate supporting benefit is public, key-free discovery with request and response schemas and runnable examples. That lets a developer inspect the capture contract before wiring a worker to it.

Keep that recommendation narrow. Use the errors workflow to send exceptions, inspect groups, search recent failures, and mark groups resolved. A group collects related failures, while the incident record must still distinguish the specific shipment run and attempt. Don't assume that grouping gives you the complete execution history.

Infrai offers one API, one key, one bill. Its unified API covers 295 routes across 20 modules under one key. A single API key replaces separate credentials for those backend capabilities; plain REST calls need no SDK. For a pipeline already using several modules, that means fewer credentials and client packages to maintain during recovery.

Diagram in words: scheduled run → numbered attempt → structured stage evidence → captured exception → investigation → recovery decision. A parallel heartbeat observes the scheduled run. An alerting component reaches the responder. These arrows describe an application design, not automatic connections supplied by every vendor.

## Pick Sentry or Rollbar when the response workflow needs more depth

Sentry is a strong choice when the responder needs built-in notifications and richer production debugging alongside error tracking. Its event-grouping documentation is particularly relevant here: deciding that two exceptions belong together is different from deciding that two pipeline attempts are the same operation. Evaluate both questions with the carrier-file failure.

Rollbar is another serious candidate for that dedicated error-monitoring role. Compare it with Sentry using the same failed attempt, recovery attempt, and responder task. Ask the evaluator to find the original exception and explain why the retry was safe. A product demo alone can't settle that application-specific question.

The trade-off is scope. If the job only needs capture and a searchable list of recent failures, a basic API may cover the useful path with fewer integration decisions. If a responder needs to move directly from a notification into a deeper debugging workflow, choosing a specialist can remove work the team would otherwise own. There is no measured setup-time winner here.

## Pick complementary tools when the question extends beyond exceptions

Healthchecks addresses a separate failure mode: scheduled work that never starts. Pair a heartbeat service with the error tracker rather than expecting captured exceptions to prove that every nightly run happened. That pairing adds another operational responsibility. It also answers a question that an empty error list cannot answer.

If the team already uses Grafana, give that existing workflow the same reconstruction exercise before adding another investigation surface. This is a reuse decision, not a claim that every Grafana deployment has the required data or configuration. Require a demonstration: find the carrier-file failure, retain both attempts, and explain the recovery. If the evidence isn't there, dashboard familiarity won't fix the evidence gap.

## Inspect grouped errors without turning a retry into another incident

Here is a focused TypeScript example for a TypeScript-capable Node.js runtime. It retrieves error groups through the basic API, checks the HTTP status, and prints the returned JSON without guessing its fields. Set INFRAI_API_KEY in the environment before running the file. The example performs a read; it doesn't capture an event, resolve a group, or replay a shipment update.

```ts
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("Set INFRAI_API_KEY before running");

function retryDelay(value: string | null, attempt: number): number {
  if (value !== null) {
    const seconds = Number(value);
    if (Number.isFinite(seconds) && seconds >= 0) return seconds * 1000;
    const date = Date.parse(value);
    if (Number.isFinite(date)) return Math.max(0, date - Date.now());
  }
  return 1000 * 2 ** attempt;
}

async function readGroups(): Promise<unknown> {
  for (let attempt = 0; attempt < 3; attempt += 1) {
    const response = await fetch("https://api.infrai.cc/v1/errors/groups", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(10000),
    });
    const body = await response.text();

    if (response.status === 429 && attempt < 2) {
      const delay = retryDelay(response.headers.get("Retry-After"), attempt);
      if (delay > 60000) {
        throw new Error(`Retry deferred: wait ${delay} ms before trying again`);
      }
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }

    if (!response.ok) {
      throw new Error(`Error groups request failed (${response.status}): ${body}`);
    }
    return JSON.parse(body) as unknown;
  }
  throw new Error("Read attempts exhausted");
}

readGroups()
  .then((result) => console.log(JSON.stringify(result, null, 2)))
  .catch((error: unknown) => {
    console.error(error);
    process.exitCode = 1;
  });
```

Three attempts cap this read loop. The 10-second request timeout prevents an individual request from waiting indefinitely. A Retry-After longer than 60 seconds defers the operation to the caller instead of keeping this interactive script alive. These numbers are example policy choices, not service limits. The code honors the requested delay by declining an early retry when it exceeds that policy.

Read the status. A failed request must not become an empty incident list.

This example deliberately does not invent remote log filters. Use the published schemas to establish the actual request contract before integrating capture or structured-log search. For the reconstruction itself, define application-owned evidence fields: a stable logical run identifier, an attempt number, a sequence within the attempt, a processing stage, and a terminal outcome. These are design recommendations for your records, not asserted API payload fields. An illustrative run might contain attempt 1 failing at parse and attempt 2 finishing successfully; a nearby successful run must not enter that result just because its timestamp is close.

The ordering rule belongs at the producer.

Collection arrival order can differ from execution order, and incomplete evidence must remain incomplete until the application has enough information to decide otherwise. Keep the failed attempt even after the replacement succeeds. It explains why recovery happened and protects the responder from interpreting a green final state as proof that nothing went wrong.

Also separate evidence identity from business-operation identity. An attempt identifier helps explain a retry; a stable business-operation identifier helps an application avoid applying a shipment update twice. Before replaying writes, establish the destination's idempotency contract and preserve the same idempotency identity across retries of that write. Successful error capture says nothing about whether a shipment mutation already committed. That's the trap worth teaching before adding another dashboard.

## Limits that change the choice

Choose Sentry or Rollbar when built-in notifications and richer production debugging are acceptance criteria. For the basic API design, assign threshold evaluation and notification routing to a separate component, and budget for operating it. Keep heartbeat monitoring responsible for a nightly run that never starts. These boundaries matter more than the number of error events a demonstration can capture.

For Infrai, center the investigation on captured errors and structured records. Treat trace and span identifiers in logs as correlation values; choose a specialist when the required workflow is distributed-trace querying, a span tree, source-map decoding, crash symbolication, or session replay. If the acceptance test requires one of those experiences, evaluate that specialist workflow directly.

Data governance can change the decision before a single exception is sent. For US and EU workloads, verify processing location and contractual handling requirements rather than inferring residency from an API hostname. If the pipeline needs deletion by user, bulk log export, subscriptions, or configurable archival retention, obtain an explicit contract for that workflow before making a log store the system of record. Keep raw shipment data out of a demonstration dataset.

The read example demonstrates group retrieval, not a production log-search backend or a safe shipment replay mechanism. Accept a tool only after the responder can explain the failed attempt, identify the successful replacement, and establish whether any shipment writes need reconciliation.

## Sources

References for evaluating these boundaries:

- [Sentry event grouping](https://docs.sentry.io/concepts/data-management/event-grouping/)
- [Rollbar documentation](https://docs.rollbar.com/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Grafana documentation](https://grafana.com/docs/)
- [OpenTelemetry metrics concepts](https://opentelemetry.io/docs/concepts/signals/metrics/)

If the capture-and-search boundary fits your pipeline, start with the [Infrai capability reference](https://docs.infrai.cc/llms.txt) and inspect the contract before integrating.
