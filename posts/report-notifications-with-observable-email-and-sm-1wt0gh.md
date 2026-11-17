# Report Notifications With Observable Email and SMS API Polling and Retry Backoff

A commerce report can be generated and attached while its delivery remains unresolved. Your integration estimate has to include that interval. TL;DR: polling-based email and SMS event notifications fit US/EU applications when the worker owns delivery status checks, rate-limit backoff, and the evidence needed before fallback. Choose a push-oriented integration when immediate delivery-event orchestration is a requirement. Start with what the operator must be able to explain about one report notification.

Make waiting visible.

## What must a report notification leave behind?

Consider an illustrative report, `weekly-sales-0042`, sent as an email attachment to a store operator. A notification worker should leave enough evidence to distinguish three things: the report exists, the sender accepted the message, and the application observed its delivery state. Those are separate milestones. Collapsing them into a green “report sent” counter creates an awkward diagnostic problem: the dashboard cannot tell a completed notification from one whose latest status check was rate limited.

Before: report ready → email accepted → green dashboard.

After, as a diagram in words: report ready → attachment submission recorded → message identifier saved → delivery observations collected → notification outcome recorded, with SMS considered only after the business decision permits it.

The difference is an observable waiting state. Record the report identifier, channel, provider message identifier, observation time, and next check time in application-owned records. Keep attachment contents and recipient addresses out of routine logs. Alert on stale observations separately from confirmed delivery failures; a worker that cannot read status needs a different response from a worker that has read a documented failure state.

That requirement changes how to compare integration effort. Infrai combines one API key and one bill for email and SMS with public, self-describing discovery, request and response schemas, and runnable examples in 10 languages. Adding a capability starts with reading its contract instead of learning another SDK. Shared credentials reduce the report worker's channel configuration. The trade-off is pull-based visibility, with retry and backoff owned by the application. Inspect the selected capability's attachment contract before implementing the report send; an email API alone does not establish attachment encoding or size limits.

Compare the components against the work you already operate:

| Component choice | Useful place in this workflow | Integration work to account for |
| --- | --- | --- |
| Resend | A dedicated transactional email candidate for the report attachment | Validate its attachment contract and map its documented delivery events into the report record |
| Amazon SES | An email candidate to evaluate within an existing AWS deployment | Account configuration, attachment construction, and correlation between report jobs and delivery evidence |
| Twilio Messaging | A separately selected SMS fallback component | Another channel integration and an explicit rule for which email observations permit an SMS |

These choices cover different parts of the job. Twilio supplies the SMS component in this comparison; the attachment still belongs to the email workflow. Keeping an existing sender may require less integration work than replacing it. A combined interface can reduce contract-learning work for a new worker, but it does not eliminate the observation record. No deliverability ranking follows from this comparison.

## How should email and SMS API polling expose retry backoff?

The fastest useful check is one observable status read. Verify that your worker produces different outcomes for “status read rate limited” and “status read succeeded.” This catches a specific trap: turning a failed observation into a duplicate attachment email or an unnecessary SMS.

The TypeScript example below runs one polling cycle for an already submitted attachment email. Save it as `report-observation.ts` and run it with a TypeScript-capable Node.js runner. Set `INFRAI_BASE_URL` to the documented HTTPS API base, `INFRAI_API_KEY` to its Bearer credential, and `EMAIL_MESSAGE_ID` to the stored email identifier. The code performs no send operation and assumes no delivery-state field names.

```ts
type ReadResult = {
  httpStatus: number;
  retryAfter: string | null;
};

type Decision =
  | { kind: "interpret_delivery_body" }
  | { kind: "retry_status_read"; delayMs: number }
  | { kind: "observation_unresolved" };

function decideRead(
  result: ReadResult,
  attempt: number,
  nowMs: number,
  maxAttempts: number
): Decision {
  if (result.httpStatus >= 200 && result.httpStatus < 300) {
    return { kind: "interpret_delivery_body" };
  }
  if (result.httpStatus !== 429 || attempt >= maxAttempts) {
    return { kind: "observation_unresolved" };
  }

  const raw = result.retryAfter?.trim();
  let advisedMs = 0;
  if (raw && /^\d+$/.test(raw)) {
    advisedMs = Number(raw) * 1000;
  } else if (raw) {
    const dateMs = Date.parse(raw);
    if (Number.isFinite(dateMs)) {
      advisedMs = Math.max(0, dateMs - nowMs);
    }
  }

  const backoffMs = 500 * 2 ** (attempt - 1);
  return {
    kind: "retry_status_read",
    delayMs: Math.max(advisedMs, backoffMs)
  };
}

async function main() {
  const baseUrl = process.env.INFRAI_BASE_URL;
  const apiKey = process.env.INFRAI_API_KEY;
  const messageId = process.env.EMAIL_MESSAGE_ID;
  if (!baseUrl || !apiKey || !messageId) {
    throw new Error("Set INFRAI_BASE_URL, INFRAI_API_KEY, EMAIL_MESSAGE_ID");
  }
  const url = new URL(`/v1/email/get/${encodeURIComponent(messageId)}`, baseUrl);
  if (url.protocol !== "https:") throw new Error("Use the documented HTTPS base");

  for (let attempt = 1; attempt <= 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      redirect: "error",
      signal: AbortSignal.timeout(10_000)
    });
    const body = await response.text();
    const observedAt = Date.now();
    const decision = decideRead({
      httpStatus: response.status,
      retryAfter: response.headers.get("Retry-After")
    }, attempt, observedAt, 4);

    console.log(JSON.stringify({
      report_id: "weekly-sales-0042",
      operation: "email_status_read",
      attempt,
      http_status: response.status,
      observed_at: observedAt,
      decision
    }));
    if (decision.kind === "interpret_delivery_body") {
      return body;
    }
    if (decision.kind === "observation_unresolved") {
      throw new Error(`Status read HTTP ${response.status}: ${body}`);
    }
    await new Promise<void>(resolve => setTimeout(resolve, decision.delayMs));
  }
  throw new Error("Observation retry budget exhausted");
}

main().then(body => {
  console.log(JSON.stringify({ observation_received: true, body_length: body.length }));
}).catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

Read the output as a timeline. For example, a first 429 with `Retry-After: 2` waits 2 seconds because the server-requested delay is longer than the local backoff. A second 429 without that header waits 1 second. A successful read requests interpretation of the delivery body. It doesn't declare the attachment delivered. The 500 ms base, four-attempt ceiling, and 10-second request timeout are illustrative application settings, not provider limits.

Notice the clocks.

The example waits inside one process so the retry decision is easy to follow. For a durable production worker, persist the next check time and let the scheduler perform the wait instead. The parser accepts both delta-seconds and HTTP-date forms of `Retry-After`; introduce jitter without shortening a server-requested delay when many workers share a schedule. Retain a separate business deadline for the report notification. An observation retry budget controls how hard to pursue a status read; the business deadline controls when a delayed notification needs attention.

When you connect the worker, use the sender's documented status contract to interpret successful reads. Surface unsuccessful response status and error details through restricted diagnostics. A real send path also needs a stable operation identifier persisted before submission, plus the selected API's documented idempotency mechanism across retries and worker restarts. Retrying the status lookup and retrying attachment submission are different operations with different consequences.

## Resolve the two objections before choosing the sender

“Does polling add too much integration work?” It can. Count the scheduler, persisted message correlation, retry budget, and stale-observation alert in the implementation estimate. For a report that can tolerate delayed status visibility, that is a bounded piece of application work. For immediate cross-channel decisions driven by pushed events, evaluate a provider's documented webhook contract instead. The relevant comparison is the amount of observation machinery your requirements demand, including the machinery your current stack already has.

There is also an interface boundary. This polling-based option uses email API submission rather than SMTP relay. It does not cover voice, WhatsApp, or RCS. Do not assume a hosted email OTP flow or cancellation of scheduled email as part of the report workflow. SMS status tracking, resend, and cancellation are separate capabilities; they still need business rules. Country eligibility and country-based SMS spend cutoffs belong in the application's abuse controls. A US/EU fit is not evidence of domestic regulatory compliance elsewhere.

“Can SMS rescue a report whose email status is still unknown?” An SMS can notify the store operator about the report, but it cannot establish that the email attachment arrived. Poll message status or events before the fallback decision. Record the evidence, the decision time, and a stable fallback operation identifier against the same report event. Otherwise, a transiently unreadable status can be mistaken for a reason to send repeatedly, while the original email is still progressing.

Keep report delivery and report availability distinct. Validate a representative attachment during sender evaluation, then verify that the operational record can explain a delayed status observation without triggering another send. That is the acceptance test to carry into the integration review: one report, explainable channel attempts, and no claim of delivery without a documented delivery observation.

## Sources

References for evaluating the email and SMS components and the retry mechanism:

- [Resend documentation](https://resend.com/docs)
- [Amazon SES developer guide](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html)
- [Twilio Messaging documentation](https://www.twilio.com/docs/messaging)
- [RFC 9110, Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#name-retry-after)
- [RFC 7489, DMARC](https://datatracker.ietf.org/doc/html/rfc7489)
