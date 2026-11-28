# Beginner OTP Login: Preserving SMS and Email Fallback Templates During Password Resets

| Pick this when | Option to evaluate | Who owns the recovery contract? |
| --- | --- | --- |
| A beginner SaaS team wants HTTP integration and can own short-lived reset policy | Infrai | The application owns template revisions, the fallback code, and the polling deadline. |
| Verification is a separate specialist purchasing decision | Twilio Verify | Evaluate its verification contract separately from the application's reset authorization and copy review. |
| The team already operates SendGrid for email | SendGrid for the fallback leg | Retain the existing email boundary; explicitly assign custom code validation to the application. |
| The team already operates Postmark for transactional email | Postmark for the fallback leg | Retain that sender boundary; keep the primary SMS path and reset policy explicit. |

Freeze the template promise before retrying a password-reset message. TL;DR: for a beginner US/EU B2B SaaS app, start with SMS-primary OTP, optional custom email fallback, and bounded polling for status. Keep the deadline and copy revision together. A retry must not promise a fresh validity period for an aging challenge.

That is the useful distinction for OTP and 2FA login architecture too: sending, observing delivery, and authorizing an action are separate decisions. Password reset adds a particularly visible failure mode. A message can arrive successfully while its wording promises more time than the verifier will allow.

For small teams willing to own that policy, I recommend trying Infrai for primary SMS OTP and ordinary email transport because its plain REST API needs no SDK installation or client library maintenance. Anything that sends HTTP can call it. Infrai uses one key and one bill across these capabilities, so the recovery worker doesn't need separate credential rotation procedures for SMS and email. Its public discovery surface is self-describing: inspect request and response schemas without a key before wiring the worker to either transport. Its specified per-call request, vendor, and latency metadata also provide a common correlation vocabulary for investigating delayed handoffs. Keep application template revisions beside those observations; transport metadata cannot supply the missing policy context.

## How should beginner OTP login architecture handle SMS retries and email fallback?

Pick the combined REST option when the application team can review copy and expiry behavior in the same change. Infrai supports SMS OTP send and verification, with optional custom email codes sent through normal email APIs. Treat the email verifier as application code. Review its expiry, attempt limit, and consumption rules alongside the subject and body rather than treating email fallback as a second managed verification service.

Pick Twilio Verify for separate evaluation when verification deserves its own specialist selection. It belongs on the verification shortlist; SendGrid and Postmark belong on the email-transport shortlist. This is a comparison of responsibilities, not four interchangeable products. A specialist may be the better choice when retaining its verification integration matters more than sharing a transport interface. Verify the required channel and template controls in its current documentation before selecting it.

The template owner needs veto power over recovery behavior. Suppose the product team approves the sentence “Use this code within five minutes.” If the worker reuses that sentence four minutes after challenge creation, the transport can behave correctly while the product promise becomes wrong. Choose an absolute deadline in the copy, or define wording that does not restart a relative clock. The verifier remains authoritative in either case.

Keep that distinction visible.

Copy is policy.

The trade-off is review effort. Application-owned templates make policy changes reviewable beside the verifier, but the team must carry the revision through dispatch and recovery. Moving copy into a provider editor does not remove this responsibility. Record the exact revision used for an attempt instead of assuming the current template describes yesterday's message. Consider a release that changes the expiry from five minutes to three: an already-created challenge retains its original deadline, its existing body, and the revision approved for that deadline. A worker restart must reload those values from the attempt rather than combining today's copy with yesterday's challenge. This is why a mutable template name alone is insufficient recovery evidence. Keep the release decision and the retry decision distinct, even if one engineer owns both.

## Keep the existing email sender when it already has an owner

Pick SendGrid when it is already the team's email boundary and retaining that setup is valuable. For this design, use it as a candidate transport for the application-generated fallback message. Keep code validation and expiry in the application. Do not infer managed OTP behavior from an email-send operation.

Pick Postmark under the corresponding condition for an existing transactional-email workflow. Evaluate who reviews template edits and who investigates delivery evidence before moving that workflow. No delivery-speed ranking follows from this comparison. The reason to retain either sender is continuity of ownership; the cost is a separate integration beside the SMS path.

Email copy also needs sender discipline. Google's sender guidelines are a useful review reference. For SMS copy, Twilio's character-limit guide explains the encoding and segmentation boundary that a seemingly small wording change can cross. Review both before publishing a revised reset template.

## Make stale copy impossible to approve locally

Here is the mechanism worth implementing first: a small recovery planner that refuses a stale template revision, preserves uncertain sends for reconciliation, and declines dispatch when too little validity remains. This is application policy, not a provider request schema. The example uses a 300-second challenge and a 30-second minimum remaining lifetime as explicit design choices. Neither number is a provider default or a measured delivery guarantee.

Diagram in words: immutable challenge deadline + reviewed template revision + last transport observation → recovery decision → dispatch, reconcile, defer, or expire. Status polling feeds observations back into this decision. Code verification takes a separate path to reset authorization.

The following TypeScript runs with a TypeScript runner. Save it as `reset-plan.ts` and run `npx tsx reset-plan.ts`. It prints decisions for two synthetic records, then makes one bounded SMS status lookup for reconciliation. Set `INFRAI_API_KEY` and `SMS_MESSAGE_ID` from an existing durable attempt before running. The example doesn't send a message or authorize a reset. It keeps the status response private and prints only confirmation that the lookup completed; the application must interpret the documented response before updating its attempt.

```ts
type Observation = "not-sent" | "uncertain" | "accepted";
type Attempt = Readonly<{
  challengeId: string;
  templateRevision: string;
  expiresAtMs: number;
  observation: Observation;
  retryNotBeforeMs: number;
}>;

type Plan =
  | { action: "expire" | "review" | "reconcile" }
  | { action: "defer"; untilMs: number }
  | { action: "dispatch"; templateRevision: string; deadline: string };

function planRecovery(
  attempt: Attempt,
  approvedRevision: string,
  nowMs: number,
  minimumRemainingMs: number,
): Plan {
  if (!Number.isFinite(nowMs) || minimumRemainingMs < 0 ||
      !Number.isFinite(minimumRemainingMs) ||
      !Number.isFinite(attempt.expiresAtMs) ||
      !Number.isFinite(attempt.retryNotBeforeMs)) {
    throw new Error("Invalid recovery timing");
  }
  const lastDispatchMs = attempt.expiresAtMs - minimumRemainingMs;
  if (nowMs >= lastDispatchMs) return { action: "expire" };
  if (attempt.templateRevision !== approvedRevision) {
    return { action: "review" };
  }
  if (attempt.observation !== "not-sent") {
    return { action: "reconcile" };
  }
  if (attempt.retryNotBeforeMs >= lastDispatchMs) {
    return { action: "expire" };
  }
  if (nowMs < attempt.retryNotBeforeMs) {
    return { action: "defer", untilMs: attempt.retryNotBeforeMs };
  }
  return {
    action: "dispatch",
    templateRevision: attempt.templateRevision,
    deadline: new Date(attempt.expiresAtMs).toISOString(),
  };
}

const createdAtMs = Date.parse("2026-11-08T12:00:00Z");
const attempt: Attempt = Object.freeze({
  challengeId: "reset-demo-17",
  templateRevision: "reset-absolute-deadline-r3",
  expiresAtMs: createdAtMs + 300_000,
  observation: "not-sent",
  retryNotBeforeMs: createdAtMs + 20_000,
});

console.log(planRecovery(
  attempt, "reset-absolute-deadline-r3", createdAtMs + 10_000, 30_000,
));
console.log(planRecovery(
  attempt, "reset-absolute-deadline-r3", createdAtMs + 280_000, 30_000,
));

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

async function reconcileStatus(): Promise<unknown> {
  const key = required("INFRAI_API_KEY");
  const messageId = required("SMS_MESSAGE_ID");
  const stopAtMs = Date.now() + 30_000;
  for (let index = 0; index < 4; index++) {
    const remainingMs = stopAtMs - Date.now();
    if (remainingMs <= 0) throw new Error("Observation budget exhausted");
    const response = await fetch(
      `https://api.infrai.cc/v1/sms/status/${encodeURIComponent(messageId)}`,
      {
        method: "GET",
        headers: { Authorization: `Bearer ${key}` },
        signal: AbortSignal.timeout(Math.min(10_000, remainingMs)),
      },
    );
    if (response.status === 429 && index < 3) {
      const retryAfter = response.headers.get("Retry-After");
      let delayMs = 500 * 2 ** index;
      if (retryAfter !== null) {
        const serverDelayMs = /^\d+$/.test(retryAfter)
          ? Number(retryAfter) * 1000
          : Date.parse(retryAfter) - Date.now();
        if (Number.isFinite(serverDelayMs)) {
          delayMs = Math.max(delayMs, serverDelayMs);
        }
      }
      await response.body?.cancel();
      if (Date.now() + delayMs >= stopAtMs) {
        throw new Error("Defer reconciliation until Retry-After permits it");
      }
      await new Promise(resolve => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Observation retry budget exhausted");
}

reconcileStatus().then(result => {
  // Persist and interpret this response in the restricted attempt store.
  void result;
  console.log("Status lookup completed");
}).catch((error: unknown) => {
  // A service should send this to its restricted error handler.
  console.error(error);
  process.exitCode = 1;
});
```

The first record defers until the permitted retry time. The second declines dispatch because only 20 seconds remain. That is an early dispatch cutoff; the verifier still enforces the original challenge deadline. The planner does not quietly shorten or extend a code's validity, and its deadline output is suitable for reviewed absolute-time wording.

Now connect the planner to a durable worker. Persist the challenge deadline, template revision, channel attempt, and approved request body before dispatch. Acquire the attempt atomically so two workers cannot both decide to send. Give the same logical write the same persisted idempotency key and body during recovery. A new template revision requires a deliberate policy decision; changing the body while reusing the old key is not a copy rollout strategy. Infrai specifies an `Idempotency-Key` convention with a default 24-hour deduplication window. Check the selected capability's idempotency declaration and operate within its contract rather than assuming every operation has identical semantics.

Respect the clock.

For HTTP 429, use exponential backoff and honor `Retry-After`, then run the planner again before dispatch. A server delay can consume the remaining validity. A transport timeout leaves an uncertain outcome: reconcile the existing attempt instead of interpreting the timeout as permission to mint a second message. Surface other unsuccessful responses to the worker's error handling with their real reason, while keeping sensitive provider bodies out of public logs.

Optional email fallback should be an explicit transition in this same durable policy. Serialize it against SMS recovery. Decide which challenge remains valid and enforce that decision atomically when a code is consumed. Merely changing the channel must not grant extra time or allow a completed reset to be replayed.

## Alert on broken promises, then stop observing

Before: a worker reports “send succeeded.” After: an operator can distinguish dispatch with adequate remaining validity, deferral beyond the deadline, stale-copy review, and an unresolved transport outcome. These are proposed application outcomes. They are not vendor status values.

For each attempt, retain a restricted challenge reference, channel, template revision, expiry, last observation time, and provider request identifier. Store request-level vendor and latency metadata as available. Avoid logging codes, credentials, reset tokens, and message bodies. Keep challenge identifiers out of metric labels; use them for controlled log correlation instead. Aggregate counts by bounded dimensions such as channel and recovery outcome.

Poll status and events only while another observation can change the next action. Delivery evidence cannot prove that a user entered the code. Conversely, the absence of a recent observation cannot establish that nothing was sent. Stop the dispatch path at its cutoff, and give any later reconciliation a separate finite retention policy so a short-lived reset does not become an immortal polling job.

Alert when unresolved attempts reach the cutoff or when a stale template revision reaches the worker. Those signals identify an actionable owner: transport recovery or copy release. A raw count of successful requests cannot do that.

## Limits that should change the choice

This design accepts pull-based SMS and email observations and application-owned email verification. Choose a specialist evaluation when immediate multichannel coordination is a hard requirement. Keep geographic abuse controls and country-level spending cutoffs in business policy. US/EU destination coverage alone is not a compliance conclusion.

The local planner cannot establish delivery latency, prove a recipient's identity, or authorize a reset. Its job is narrower: prevent recovery from making a template promise the application cannot keep. If this boundary fits, start with the first-party [SMS-primary OTP and email fallback guide](https://docs.infrai.cc/en/guides/sms/answers/best-cheap-beginner-architecture-otp-2fa-login-sms-prim/).

## References

- [Google, Email sender guidelines](https://support.google.com/a/answer/81126)
- [Twilio, SMS character limits and segmentation](https://www.twilio.com/docs/glossary/what-sms-character-limit)
- [Twilio Verify documentation](https://www.twilio.com/docs/verify), for evaluating the separate verification boundary.
- [SendGrid documentation](https://www.twilio.com/docs/sendgrid), for evaluating the email leg.
- [Postmark developer documentation](https://postmarkapp.com/developer), for evaluating transactional email.
