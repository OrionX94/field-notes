# Nightly Pipeline Error Tracking Setup for Backend Exceptions and API Capture

| Backend error tracking setup | Exceptions to capture | API dashboard attribution |
| --- | --- | --- |
| A pipeline request fails inside its handler | A structured request exception | Attach the pipeline owner and run ID at the request boundary |
| A job fails outside the request lifecycle | An explicit job failure record | Carry the same ownership fields into the job context |
| An exception escapes to the process boundary | A last-chance fatal record | Use process ownership; request attribution may be unavailable |

Choose the capture boundary before choosing an API dashboard. A backend error tracking setup for a fintech nightly data pipeline needs searchable exceptions with a stable run ID and an accountable owner. Otherwise, finding a stack trace still leaves the question of whose workload generated the telemetry unanswered.

TL;DR: Use request error middleware for handled backend exceptions, explicit capture around detached jobs, and a process monitor for uncaught exceptions. Emit one structured schema across those paths. Attribute records by pipeline owner, and reconcile them with usage evidence before assigning costs. A fatal event must preserve the runtime's termination behavior.

## How should backend error tracking capture exceptions from a nightly pipeline API?

Start with ownership.

Imagine a proposed log schema for a nightly settlement pipeline: `pipeline`, `run_id`, `owner`, `capture_boundary`, and `severity`, followed by an event name. These are design fields, not financial transaction attributes. Keep customer names, account numbers, request bodies, and payment details out of this example. Search should work without copying sensitive payloads into the error record.

The distinction matters when a backend API starts work that continues after the response. A request identifier describes that request. It does not automatically describe every subsequent job. Give the pipeline execution its own run ID, then carry that ID across the places where the work actually executes. OpenTelemetry's logs concepts describe how log records and execution context fit together; a JSON object written to standard error still needs collection and mapping before it becomes an interoperable telemetry record.

Diagram in words: request or scheduled trigger → validated execution context → pipeline work → structured failure record → collector → searchable store → ownership view. A separate usage feed supplies the evidence for any cost allocation. The arrows are responsibilities, not a promise that writing a log creates a dashboard.

The tempting shortcut is to call the count of error records a cost report. It is only a count. A team with verbose exception messages can generate more data per failure than a team with compact messages; retry behavior can also change the number of records without changing the number of affected runs. Define whether the report counts events, failed runs, or bytes before putting an owner next to a total.

## Pick request middleware for failures inside the API lifecycle

Use this path when the handler still owns the work. In Express 5, rejected promises returned by route handlers are forwarded to error handling middleware. Explicitly passing an error to `next` also enters that path. The four-argument middleware signature matters. Place it after the routes.

The example below uses a deliberately small service with a fixed pipeline owner. The run ID is supplied by the caller and validated for shape; production authorization must also establish whether that caller may operate on the named run. The synthetic failure exercises capture without requiring financial data or a real settlement system. It is an integration probe, not settlement logic.

```ts
import express, {
  type ErrorRequestHandler,
  type RequestHandler,
} from "express";
import { writeSync } from "node:fs";

const app = express();
const base = {
  service: "nightly-pipeline-api",
  pipeline: "settlement",
  owner: "finance-data",
};

function record(
  event: string,
  boundary: string,
  runId?: string,
): void {
  const line = JSON.stringify({
    ...base,
    timestamp: new Date().toISOString(),
    severity: "ERROR",
    event,
    capture_boundary: boundary,
    ...(runId === undefined ? {} : { run_id: runId }),
  });
  writeSync(2, line + "\n");
}

const requireRunId: RequestHandler = (req, res, next) => {
  const runId = req.get("x-pipeline-run-id");
  if (!runId || !/^[a-zA-Z0-9_-]{1,64}$/.test(runId)) {
    res.status(400).json({ error: "invalid_run_id" });
    return;
  }
  res.locals.runId = runId;
  next();
};

app.post("/capture-probe", requireRunId, async () => {
  throw new Error("Synthetic pipeline failure");
});

const capture: ErrorRequestHandler = (err, req, res, next) => {
  try {
    record("request_exception", "request", res.locals.runId);
  } catch {
    // A failed diagnostic write must not bypass response handling.
  }
  if (res.headersSent) {
    next(err);
    return;
  }
  res.status(500).json({ error: "pipeline_request_failed" });
};
app.use(capture);

process.on("uncaughtExceptionMonitor", (_err, origin) => {
  try {
    record("process_exception", origin);
  } catch {
    // Last-chance diagnostics are best effort.
  }
});

app.listen(3000);
```

There are three deliberate constraints here. The service owns the `owner` field rather than trusting a client header. The example excludes raw error messages and stacks because those require their own redaction policy. And the fatal monitor has no run ID: inventing one from the last request seen would create false attribution when requests overlap.

That last mistake is easy to miss in a demo. A mutable global holding the current run can appear correct with one request, then label one run's exception with another run's owner under concurrency. Consider a hypothetical pair of overlapping runs, `settlement_a` and `settlement_b`. The first request begins, the second replaces the global run ID, and then the first request fails. Its error now appears under the second run even though the underlying exception capture worked. Searching by the first run misses it. Counting failures by the second run inflates its total. An ownership report built from those events inherits the same mistake, so adding more dashboard filters cannot repair it. Keep request context scoped to its execution. This example uses response-local state only within request handling; a worker needs a separately propagated context. The cost of carrying explicit context is a little more plumbing at each boundary. The benefit is that an attributed event has an explainable relationship to the execution that produced it.

Don't guess ownership.

Synchronous writes keep the fatal capture path small, but they can block. This is a teaching implementation for sparse exception records, not a general high-volume logging transport. Successful writes to standard error also do not prove that a collector has stored the event. Test the collection path separately.

## Pick job capture when work outlives the response

Use explicit job capture when a scheduler, worker, or detached task owns the execution. Give that job the same pipeline and owner fields, plus its own validated run ID. Catch at the boundary that decides whether to retry, fail, or mark the job complete. Emit the failure there and preserve the failure outcome. A diagnostic record should not turn a rejected job into a successful one.

Avoid recording the same exception at every layer. If an inner function emits an error and rethrows, and the outer job boundary also emits it, an event count can overstate failures. Choose one owner for the failure record. Keep attempt-level events if they serve a different purpose, but label that purpose so a dashboard can distinguish failed attempts from failed runs.

This is also where a rollout toggle can help. Fowler's discussion of feature toggles explains the separation between a decision point and the mechanism that controls the decision. Apply that idea to richer diagnostic capture: switch optional detail collection independently of business behavior, and record enough configuration context to explain differences during a rollout. Do not disable the baseline failure signal merely because optional detail is disabled.

## Pick a process monitor for failures that escape capture

Use this as the final boundary. Node's `uncaughtExceptionMonitor` event observes an uncaught exception without changing the default crash behavior. An `uncaughtException` handler has different consequences; treating it as an ordinary recovery hook can leave the process running after an unhandled failure. Use an external supervisor for restart responsibility.

Unhandled promise rejection behavior deserves an explicit deployment decision. The Node command-line documentation defines `--unhandled-rejections` modes, including `strict` and `throw`. With `strict`, an unhandled rejection is raised as an uncaught exception. Pin that policy in the runtime configuration and test it in a child process. The example intentionally adds no `unhandledRejection` listener: in `throw` mode, the presence of that listener affects whether the rejection becomes an uncaught exception.

Do not resume work.

A fatal monitor is for brief synchronous diagnostics. It is not a safe place to wait for an asynchronous export, perform settlement cleanup, or decide that the pipeline succeeded. Process-level records may identify only the service and pipeline owner. Keep that limitation visible in search results rather than filling missing context with a guess.

Before deployment, verify the request probe produces one record with the expected run ID and a generic error response. Then exercise a rejected route, an explicitly failed job, an unhandled rejection, and an uncaught exception as separate cases. For fatal cases, check both process exit and collected output. Also test a diagnostic write failure and two overlapping requests with different run IDs; those checks target the places where capture and attribution can diverge.

## Limits of the ownership view

A useful dashboard starts with filters for owner, pipeline, run ID, and capture boundary. Show failed runs separately from raw event counts. Keep process failures without a run ID in an explicit bucket. That makes the gaps inspectable.

For cost attribution, reconcile those dimensions with whatever usage units the collection and storage system actually measures. Record counts alone cannot establish billed ingestion, indexing, retention, or query usage. A managed service and an operated stack also place different maintenance responsibilities on the team; decide who owns schema changes, collection failures, access control, and retention before comparing totals.

This guide does not define financial data retention policy, an allocation formula, or guaranteed delivery. Those require local requirements and measured usage. The durable boundary is narrower: capture each failure at the layer that owns it, preserve trustworthy execution context, and keep unknown attribution explicit.

## References

- OpenTelemetry logs signal concepts: https://opentelemetry.io/docs/concepts/signals/logs/
- Express error handling, including rejected route promises and middleware placement: https://expressjs.com/en/guide/error-handling.html
- Node.js process events and uncaught exception monitoring: https://nodejs.org/api/process.html
- Node.js command-line options and unhandled rejection modes: https://nodejs.org/api/cli.html#--unhandled-rejectionsmode
- Node.js synchronous file descriptor writes: https://nodejs.org/api/fs.html#fswritesyncfd-string-position-encoding
- Martin Fowler on feature toggles: https://martinfowler.com/articles/feature-toggles.html
