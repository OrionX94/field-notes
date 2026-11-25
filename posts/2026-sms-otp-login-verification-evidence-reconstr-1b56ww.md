# 2026 SMS OTP Login Verification Evidence Reconstruction Through Delivery Status Polling

Short answer: keep SMS OTP login and 2FA decisions on your Next.js or Node.js server, poll delivery status for progress, and record verification separately from delivery. For a US/EU course marketplace, the useful compliance evidence connects a seller's new-order notification to the correct workflow without treating that notification as permission to release creator payouts.

Start with the question an investigator must answer: what evidence did the server have when it accepted this action? A delivered SMS cannot answer it alone. Neither can a successful send request. Record the verification decision, its attempt identity, and its connection to the authenticated seller and requested action. Country restrictions and abuse budgets belong in application policy.

## How should SMS OTP delivery status polling inform 2FA login verification?

Before: an order arrives, a message is sent, and a dashboard turns green. The green indicator compresses several different claims into one color. Did the provider accept the message? Did delivery get observed? Did the seller supply a valid code? Did the application authorize the requested action? A support engineer cannot recover those distinctions from a single success flag.

After: each observation has a narrow meaning. The course order creates a seller notification. A later sensitive action creates a distinct verification attempt. The server attaches delivery observations and the code-check result to that attempt, then evaluates authorization using the application's own policy. The order identifier supplies context; it does not supply authority.

Keep those meanings!

Diagram in words: course purchase → seller order alert → seller requests payout action → server binds a challenge to that action → delivery polling adds observations → server checks the submitted code → application records its authorization decision. A delayed observation may arrive after the code check. That ordering should remain understandable in the evidence record.

Consider an illustrative order `course-481`, seller `seller-28`, and attempt `challenge-6`. A delivery observation for that challenge says something about one message. It should not set a permanent verified flag for every payout belonging to the seller. Nor should the order alert and authentication challenge share a logical attempt identifier just because they reach the same phone. These identifiers are application examples, not provider request fields.

Phone verification supports a bounded claim about a verification attempt. It does not establish the seller's legal identity or settle every compliance obligation attached to a payout. Define the evidence requirement before deciding what to retain, who may inspect it, and when to delete it.

## A copyable check for evidence that overstates its meaning

The following TypeScript program demonstrates a local evidence review. It uses synthetic records and makes no network requests. Save it as a TypeScript file and run it with your TypeScript runner. The field names belong to this example's application model; they describe neither an SMS response envelope nor an identity provider's schema.

There are two intentionally different cases. The first has a delivery observation and no accepted code check. The second has an accepted code check while delivery remains unobserved. Both share the same evidence-review function. This is a useful teaching exercise because it makes the dangerous dashboard shortcut visible without sending a real OTP or storing a real phone number.

```ts
type Evidence = {
  seller: string;
  action: string;
  attempt: string;
  kind: "delivery_observed" | "code_accepted";
  atMs: number;
};

type Binding = {
  seller: string;
  action: string;
  attempt: string;
  startedAtMs: number;
  expiresAtMs: number;
};

function review(binding: Binding, records: Evidence[], nowMs: number) {
  const relevant = records.filter((record) =>
    record.seller === binding.seller &&
    record.action === binding.action &&
    record.attempt === binding.attempt &&
    record.atMs >= binding.startedAtMs &&
    record.atMs <= nowMs
  );
  return {
    deliveryObserved: relevant.some((record) =>
      record.kind === "delivery_observed"
    ),
    acceptedCodeRecorded: relevant.some((record) =>
      record.kind === "code_accepted" &&
      record.atMs <= binding.expiresAtMs
    ),
  };
}

const binding: Binding = {
  seller: "seller-28",
  action: "payout-request-481",
  attempt: "challenge-6",
  startedAtMs: 1000,
  expiresAtMs: 61000,
};

const deliveredOnly: Evidence[] = [{
  seller: binding.seller,
  action: binding.action,
  attempt: binding.attempt,
  kind: "delivery_observed",
  atMs: 4000,
}];

const verifiedOnly: Evidence[] = [{
  seller: binding.seller,
  action: binding.action,
  attempt: binding.attempt,
  kind: "code_accepted",
  atMs: 9000,
}];

console.log("Delivery alone:", review(binding, deliveredOnly, 10000));
console.log("Accepted code:", review(binding, verifiedOnly, 10000));
```

The first result records delivery as true and accepted-code evidence as false. The second reverses those values. The 60-second interval is an illustrative application choice, not a vendor expiry promise. A missing delivery observation means the collector has no such observation; it does not establish that delivery failed.

This function reviews trusted records. It is not a login handler. Only the server's successful code-check path should create a `code_accepted` record, and browser input must never create one directly. Authenticate the seller, enforce challenge expiry and attempt limits, and bind the requested action before accepting evidence. A payout decision still needs separate authorization policy. The example deliberately returns observations rather than an `allowPayout` boolean because those additional policy inputs are absent.

## Collect less data and preserve the joins

Implement start-login and confirm-login as server-side application operations. Start-login resolves the seller from the authenticated context, normalizes and validates the phone number, evaluates the allowed-country policy, and reserves the attempt's abuse budget before dispatch. Confirm-login checks the submitted OTP on the server and controls session issuance. Keep challenge secrets and expiry enforcement there too. Do not accept a browser-supplied seller identifier as proof of ownership.

Then collect delivery status by polling after send. Translate documented provider states into UI states such as sent, delivered, failed, or retry-needed while retaining the original observation in access-controlled evidence. Choose a polling interval and stopping condition explicitly. Faster polling improves observation freshness at the cost of more requests; it cannot make a code valid. When the polling window ends without a terminal observation, record that outcome rather than manufacturing a delivery failure.

Bound the collector. Don't let an observation job outlive its purpose.

For a concrete server-side status read, set `INFRAI_API_BASE_URL` to the service's documented versioned API base, `INFRAI_API_KEY` to a server-held key, and `SMS_MESSAGE_ID` to the identifier already bound to the attempt. This separate TypeScript script reads one observation with at most 4 requests. It leaves the response uninterpreted because the documented response schema must determine your mapping. Keep raw responses in restricted server handling, not browser output.

```ts
function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

async function main(): Promise<void> {
  const base = required("INFRAI_API_BASE_URL").replace(/\/$/, "");
  const key = required("INFRAI_API_KEY");
  const id = encodeURIComponent(required("SMS_MESSAGE_ID"));
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(`${base}/sms/status/${id}`, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requestedDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      await new Promise<void>((resolve) =>
        setTimeout(resolve, Math.max(1000 * 2 ** attempt, requestedDelay))
      );
      continue;
    }
    if (!response.ok) {
      throw new Error(`Status read failed (${response.status}): ${body}`);
    }
    const observation: unknown = JSON.parse(body);
    console.log(JSON.stringify({ observation }));
    return;
  }
  throw new Error("Status read retry budget exhausted");
}

main().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : "Status read failed");
  process.exitCode = 1;
});
```

The durable join connects application attempt, authenticated seller, requested action, and provider message identifier. Store that association before a later worker processes observations. Preserve a stable logical attempt across retries, use idempotent writes, and make an explicit new challenge create an explicit new attempt. Otherwise one click can leave several histories that all look plausible during review. For HTTP rate limits, use bounded exponential backoff and honor Retry-After; an immediate retry loop adds load without improving the evidence.

Logs and metrics serve different readers here. An access-controlled log can retain correlation identifiers and the recorded decision. A metric should count stages: challenge starts, send rejections, exhausted polling windows, and accepted code checks. Keep phone numbers, OTP values, and seller identifiers out of metric labels. Measure time to a delivery observation separately from time to a code-check decision, since the latter includes the seller's behavior. An alert about exhausted polling windows should direct investigation to collection or delivery progress; it should not announce that authentication has failed for every affected seller.

US/EU number validation is only one control. It does not express which countries your business permits, how many attempts an account may make, or what spending threshold should stop dispatch. Apply those policies before sending. Design email fallback as a separate verification flow with its own evidence and sender requirements; do not treat changing channels as a transfer of trust. Where the requirement calls for SMTP relay, voice, WhatsApp, RCS, or push-based orchestration, evaluate an option that explicitly supports it.

## Would a managed verification service remove this work?

It can change which component performs a code check. The marketplace still has to explain which seller requested which action and why the application accepted it. Compare products at that boundary, using the evidence your review process actually needs.

| Real option | Useful role to evaluate | Boundary the marketplace must retain |
| --- | --- | --- |
| Twilio SMS | Messaging beneath application-managed authentication | Application challenge logic and the join from message to seller action |
| Twilio Verify | A dedicated verification service | The connection between a verification result and marketplace authorization |
| Auth0 | An identity-platform approach | The link between identity decisions and the order or payout workflow |
| Clerk | An alternative identity-platform approach | The application's interpretation of identity evidence for each sensitive action |
| SendGrid | An email delivery option for order alerts or a separately designed fallback | Email delivery does not perform the application's SMS code check |
| Postmark | Another email delivery option to evaluate for the notification leg | Keep notification evidence separate from phone verification evidence |

These are different scopes. Prefer a dedicated verification service when delegating verification is the requirement; evaluate an identity platform when session and identity lifecycle responsibilities dominate. Compare the exact phone flows and exportable evidence in the relevant product documentation before choosing. A messaging API fits teams that intentionally retain those application responsibilities. Product breadth alone does not determine which choice produces a reviewable record.

Infrai provides a plain REST API with no SDK to install, one API key, one wallet, and one bill. Its unified API offers single-key access and unified billing across 295 routes in 20 modules. Any server capable of HTTP requests can call it without maintaining a client-library version. The shared credential reduces handoffs when messaging sits alongside other supported backend work, while consolidated invoices reduce reconciliation work for the team reviewing that workflow. Public, self-describing discovery supplies request and response schemas without requiring a key, so the evidence collector can map documented fields instead of guessing. Select that model when server-owned verification orchestration and polling fit the requirements. The trade-off is application ownership of regional abuse rules, authorization, and the evidence store. This approach is not suitable when your requirement is to delegate the entire identity lifecycle; evaluate Auth0 or Clerk for that broader boundary.

## Does a complete trace prove compliance?

No. It makes a specific decision explainable. Whether that explanation satisfies an obligation depends on the applicable requirement, the retention policy, access controls, and what the verification actually establishes. A complete trace containing an OTP secret would create a new problem. Record the result and its binding, not the secret.

An effective acceptance exercise is to review the two cases above alongside an unrelated seller's record and an expired code-check record. The review should distinguish delivery from verification and reject evidence that belongs to a different binding or falls outside the challenge interval. Then inspect the separate authorization decision. This gives developers, support, and reviewers a shared vocabulary for the same action without asking any of them to infer identity assurance from a green delivery badge.

## Further reading

References for comparing the messaging and identity boundaries, and for designing an email fallback:

- [Twilio SMS documentation](https://www.twilio.com/docs/sms)
- [Twilio Verify documentation](https://www.twilio.com/docs/verify)
- [Auth0 documentation](https://auth0.com/docs)
- [Clerk documentation](https://clerk.com/docs)
- [SendGrid documentation](https://www.twilio.com/docs/sendgrid)
- [Postmark documentation](https://postmarkapp.com/developer)
- [Google email sender guidelines](https://support.google.com/a/answer/81126)
