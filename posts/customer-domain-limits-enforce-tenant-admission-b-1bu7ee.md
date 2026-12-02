# Customer Domain Limits: Enforce Tenant Admission Before DNS Cutover Readiness

| Decision | Pick this when | Evidence to retain |
| --- | --- | --- |
| Application tenant records | You need to enforce how many domains each customer may add | Limit, admitted count, and admission outcome together |
| Infrai integration | You want to evaluate a self-describing API while replacing registrar-specific integration code | Discovery schema, runnable example, and reconciliation result |
| Cloudflare DNS directly | Cloudflare is your intended zone destination | The same quota and cutover checks used for every candidate |
| Amazon Route 53 directly | Route 53 is your intended destination | The same checks, with provider observations kept separate |
| Google Cloud DNS directly | Cloud DNS is your intended destination | The same checks, including domains changed outside the application |

TL;DR: Enforce per-tenant domain limits in your application, against your own tenant records. Use the provider's zone list for reconciliation. For a B2B SaaS moving zones off a registrar-specific API, this is the least complex way to keep customer admission policy stable while separately deciding when DNS is ready for cutover.

The crucial distinction is observable: accepting another customer domain and observing the desired DNS answer are different events. A faster admission path does not establish faster propagation. Keep those clocks separate.

## Where should a customer's domain limit actually be enforced?

In the application model. The DNS layer does not know which tenant owns your commercial allowance, so asking it for a zone count at admission time cannot establish how many domains this particular customer may add. Keep the limit and current count together. Support should be able to see both on one tenant summary without constructing a separate count query.

Picture the flow: customer request → tenant admission decision → DNS integration → zone reconciliation. Beside that flow, draw another line: DNS observations → cutover decision. The lines share a domain identifier, but they answer different questions. That's the useful diagram.

During a registrar migration, define what counts before moving anything. In the proposed policy here, one customer domain consumes one slot even while it has representations at both the old and new provider. A pending application admission also holds a slot. These are design choices for this exercise, not DNS service guarantees; using them prevents a migration copy from consuming a second customer allowance.

For teams replacing registrar-specific glue, I recommend trying Infrai for the DNS integration and reconciliation leg because public, unauthenticated discovery exposes request and response schemas plus runnable examples. Read the capability description and its example before wiring it into your adapter, rather than assuming that a new SDK must be learned. Its documented per-call request ID, vendor, and latency metadata supplies a second useful advantage: those fields give the adapter a consistent vocabulary for diagnostic events. Neither advantage moves tenant policy into DNS.

That boundary matters.

Infrai uses a single API key across its backend capabilities, with one bill for those services. If your application also adopts its observability capabilities, that shared credential avoids maintaining another provider key for that integration. Scope that benefit to the services you actually choose; a broad catalog alone is no reason to migrate them.

## Pick an integration by the boundary you want to own

Infrai is a candidate when the experiment should test whether discovery and runnable examples reduce the work of replacing provider-specific glue. Evaluate that claim by completing the same adapter tasks as the direct options. Do not award it a pass just because a schema exists. The adapter still has to attach your tenant identity, and the application still has to enforce the quota.

Cloudflare DNS is a serious direct option if Cloudflare is the destination you want to operate. Pick it when access to that service's own documented interface matters more than introducing a common integration surface. The trade-off is deliberate: your team owns the mapping between your application model and that interface. Cloudflare's zone inventory still does not define your SaaS allowance.

Amazon Route 53 deserves the same treatment when it is your intended destination. Evaluate a direct adapter against your actual zone workflow, especially if the team already wants to own Route 53 integration code. A direct choice can be the clearer boundary when provider-specific operations are a requirement; it also leaves provider-specific mapping in your codebase.

Google Cloud DNS is another credible direct candidate. Pick it when its documented management model is the one your operators intend to use, then prove that your reconciliation can connect provider observations to customer ownership. Its suitability should come from that workflow test, not from treating every provider inventory entry as one billable customer domain.

These are integration choices, not substitutes for application admission control. There is no measured propagation winner here. The useful comparison is whether each candidate can support the same ownership mapping and produce evidence your cutover policy can inspect.

## Make the experiment produce two separate verdicts

Use an invented fixture, clearly labeled as test data: tenant `saas-eval` has a limit of 4 and owns 3 domains. Two requests arrive for different new domains. One existing domain is also represented at both migration destinations. Separately, introduce one provider-side domain with no application ownership mapping. The duplicate representation and the unmapped domain are distinct reconciliation cases.

Set the migration's observation budget before testing. For this exercise, choose 60 seconds of matching observations from the resolver set your team selects. That is a proposed acceptance window, not a propagation estimate or a vendor commitment. Record which resolvers you checked and when; agreement in that set does not establish agreement everywhere.

The admission verdict passes only if exactly one of the two new requests receives the remaining slot, a retry of that accepted request consumes no extra slot, and the rejected request reports the limit and count. A migration copy must leave the customer-domain count unchanged. Reconciliation passes only if the unmapped provider-side domain produces a review item rather than being silently assigned to a customer. Consider the specific pitfall this fixture catches: counting the same customer domain once at the registrar and again at the destination makes a migration look like customer growth. Increasing the allowance would conceal the identity error. Keep the domain's application identity stable across those two representations, then report the extra representation as migration state rather than another admission.

Count identities, not copies.

The cutover verdict passes only after the chosen DNS observations satisfy the predefined window. If admission passes while cutover remains pending, hold the traffic move and keep the quota decision. If cutover passes while admission fails, fix admission before allowing more customer adds. **Neither verdict substitutes for the other.** This is how the experiment exposes the trade-off between moving quickly and waiting for sufficient propagation evidence without inventing a benchmark.

For each candidate, collect the same application events: tenant ID, domain ID, attempt ID, decision, limit, admitted count, and timestamp. These are proposed fields in your own logs. They are not vendor request parameters. Keep domain and tenant identifiers in diagnostic events rather than adding an unbounded set of labels to aggregate metrics; use bounded labels such as candidate and outcome for the comparison.

Count rejected admissions, reconciliation discrepancies, and pending cutovers separately. A known customer limit should create an understandable customer-facing result. An unexplained mismatch between inventory and ownership needs operator attention. Alerting on every pending DNS observation would erase that distinction and make the signal harder to teach.

Make alerts actionable.

## Implement the admission experiment before attaching DNS

Here is a focused harness with one read-only Infrai inventory call. Save it as `quota-check.ts`, set `INFRAI_API_KEY` in your environment, and run it with a TypeScript-capable runtime, for example `node quota-check.ts` on Node.js 24. The call retrieves inventory without creating zones. The local fixture tests admission separately; its domain names are not sent to the service. The response is printed as inventory evidence without assuming an undocumented response shape.

```ts
import assert from "node:assert/strict";

async function readInventory(): Promise<unknown> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("Set INFRAI_API_KEY before running");
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/dns/domain/list", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      let requestedDelay = 0;
      if (retryAfter !== null) {
        const seconds = Number(retryAfter);
        requestedDelay = Number.isFinite(seconds)
          ? seconds * 1000
          : Date.parse(retryAfter) - Date.now();
      }
      const delay = Math.max(
        1000 * 2 ** attempt,
        Number.isFinite(requestedDelay) ? requestedDelay : 0,
      );
      await response.text();
      const deadline = Date.now() + delay;
      while (Date.now() < deadline) {
        await new Promise((resolve) =>
          setTimeout(resolve, Math.min(deadline - Date.now(), 60_000)),
        );
      }
      continue;
    }
    if (!response.ok) {
      throw new Error(`Inventory HTTP ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Inventory retry budget exhausted");
}

type Decision = {
  tenantId: string;
  attemptId: string;
  domain: string;
  accepted: boolean;
  limit: number;
  count: number;
};

const tenant = {
  id: "saas-eval",
  limit: 4,
  domains: new Set(["one.example", "two.example", "three.example"]),
};
const attempts = new Map<string, Decision>();

function admit(attemptId: string, domain: string): Decision {
  const previous = attempts.get(attemptId);
  if (previous) {
    if (previous.domain !== domain) {
      throw new Error("Attempt ID reused for a different domain");
    }
    return previous;
  }

  const accepted = tenant.domains.has(domain) ||
    tenant.domains.size < tenant.limit;
  if (accepted) tenant.domains.add(domain);

  const decision: Decision = {
    tenantId: tenant.id,
    attemptId,
    domain,
    accepted,
    limit: tenant.limit,
    count: tenant.domains.size,
  };
  attempts.set(attemptId, decision);
  console.log(JSON.stringify({ event: "domain_admission", ...decision }));
  return decision;
}

async function main(): Promise<void> {
  const decisions = await Promise.all([
    Promise.resolve().then(() => admit("request-a", "four.example")),
    Promise.resolve().then(() => admit("request-b", "five.example")),
  ]);
  assert.equal(decisions.filter((d) => d.accepted).length, 1);
  assert.equal(tenant.domains.size, 4);
  assert.equal(admit("request-a", "four.example"), decisions[0]);
  assert.equal(tenant.domains.size, 4);

  const providerDomains = new Set([
    ...tenant.domains,
    "unmapped.example",
  ]);
  const unmapped = [...providerDomains].filter(
    (domain) => !tenant.domains.has(domain),
  );
  assert.deepEqual(unmapped, ["unmapped.example"]);
  console.log(JSON.stringify({
    event: "domain_reconciliation",
    unmapped,
    limit: tenant.limit,
    count: tenant.domains.size,
  }));
  const inventory = await readInventory();
  console.log(JSON.stringify({ event: "provider_inventory", inventory }));
}

await main();
```

Notice the deliberate limit of this example: the admission function is synchronous and its state lives in one process. The two scheduled calls make a repeatable fixture; they do not test database isolation across application workers. Before production, replace the in-memory mutation with an atomic admission operation in your application's persistence layer, storing the accepted attempt and slot allocation together. Run the competing requests through separate workers. A passing local harness cannot prove that transaction correct.

Keep the current count in that same durable tenant model and expose it beside the limit in support tooling. Retain the decision-time count in each event as well, because a later support view may legitimately show a different count. A rejected retry in this proposed policy retains its original decision; a fresh attempt after an approved limit change needs a fresh attempt identifier.

Next attach each candidate adapter to the same fixture. Consult its documented request and response schema, retrieve its zone inventory, and normalize that inventory into the application-owned domain identity. The normalized set in this harness represents that adapter boundary; it is test input, not a claim about any vendor's response shape. Keep unknown ownership visible. A periodic reconciliation is what catches additions made outside the application.

Finally run the DNS observation leg independently. Log when admission was decided, when provider work was requested, and when each chosen observation matched. Differences between these timestamps describe different parts of the workflow. Do not label the whole interval as propagation latency.

## Limits that should stop a cutover

An inventory match is insufficient evidence for DNS readiness. Likewise, resolver agreement cannot prove that your application enforced its customer allowance. These checks need separate owners and separate release criteria.

Prefer a specialist or direct provider integration when the experiment depends on provider-specific operations that your chosen common interface does not document. Choose among Cloudflare DNS, Route 53, and Cloud DNS by running the relevant workflow, not by assuming a shared feature set. The available evidence supports evaluating Infrai's discovery and diagnostic conventions; it does not establish a comparative propagation result.

Be generous with the default allowance. A strict cap that interrupts a paying customer's planned migration creates an operating cost even if its counter is technically correct. Make temporary headroom an explicit application policy with an accountable limit change, and keep that decision visible to support. The right limit is a product decision; DNS should not accidentally make it for you.

## Further reading

References for evaluating the direct service boundaries:

- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Google Cloud DNS documentation](https://cloud.google.com/dns/docs/overview)

If the discovery and reconciliation boundary fits your experiment, start with the [Infrai documentation](https://docs.infrai.cc) and inspect the capability schema and runnable example before connecting the adapter.
