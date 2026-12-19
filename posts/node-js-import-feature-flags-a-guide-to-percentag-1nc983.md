# Node.js Import Feature Flags: A Guide to Percentage Rollouts and Safe Rollback

| Decision | Pick this when | Rollback boundary |
| --- | --- | --- |
| Global delivery switch | Every marketplace account should use the same alert policy | Stops subsequent delivery decisions; does not retract notifications |
| Stable user-ID percentage gate | A gradual release needs repeatable account membership | Lowering the threshold removes a predictable subset |
| Persisted assignments | Membership must survive changes to the bucketing algorithm | Requires stored assignment history and explicit migration rules |

TL;DR: Use a global switch if the only requirement is stopping new import alerts. For a gradual backend release, hash a stable user ID with a fixed flag key, compare the result against a percentage threshold, and keep a separate delivery switch. Place that gate before the notification side effect. A rollback can stop future sends; it cannot unsend an alert.

Consider a marketplace where scheduled inventory imports can stop producing results. The release changes which accounts receive a new alert about that silence. Stable cohort membership makes observation useful: an account should not enter and leave the experiment whenever a scheduled worker retries. The primary decision is how safely the release can be reversed, especially when a seller's import continues running during the reversal.

Keep detection running.

This field guide uses illustrative configuration values, not measured operating results. Its focus is the release procedure: select accounts, observe what happens, and stop delivery without losing the evidence needed to investigate a stalled import.

## Pick a global switch for an immediate delivery stop

Choose this option when a percentage cohort would add no useful information. A single switch is enough to disable the new notification path while import monitoring continues to record candidate alerts. The switch belongs near delivery, after detection has established that an import missed its expected result window.

There is a boundary worth making explicit. Changing a switch does not cancel a send that has already crossed that boundary. A queued candidate and an already accepted notification are different states. If a queue holds candidates, check the switch when consuming them, rather than relying only on the configuration that was active when they were queued.

That costs another configuration decision. It buys a smaller window in which old decisions can cause new sends. Define what happens if configuration cannot be loaded; for this new alert path, suppressing delivery and recording the reason is a conservative policy. Keep the established alert path separately controlled.

## Pick stable user-ID hashing for a percentage rollout

Choose deterministic hashing when the same account should keep its assignment across worker processes and retries. A fresh random draw on each evaluation does not provide that property. Neither does a process-local counter.

The diagram in words is short: stable account ID → flag-specific hash → fraction in a fixed range → threshold comparison → delivery eligibility. Increasing the threshold expands the eligible set if the identifiers, flag key, encoding, and algorithm stay fixed. Decreasing it shrinks the set. No assignment database is necessary for that property.

The identity deserves care.

In a marketplace, an import might belong to a seller account with several human operators. If the rollout unit is that account, use its stable owner user ID consistently across all of its import jobs. An operator's session ID would split the account into several assignments. Conversely, choosing individual end users is appropriate only when independent assignments within one seller account are intended.

Decide before shipping.

A 10% threshold describes a slice of the hash space. It does not promise exactly 10% of a small account list, and it says nothing about the percentage of import traffic those accounts produce. One high-volume seller can dominate the observed workload. Watch eligible accounts and import volume separately before expanding the release.

## Pick persisted assignments when membership itself is a record

Choose stored assignments if the release must preserve membership even after the identity scheme or hash implementation changes. Record the assignment with its policy version. This adds storage, lookup behavior, and migration work, but makes the historical decision available directly.

For a short release with a fixed identity contract, that machinery may be unnecessary. For an auditable assignment history, recomputing today's hash is insufficient if yesterday's inputs or implementation are no longer available. A persisted assignment still needs a delivery switch: membership and permission to send answer different questions.

## Implement the gate before import-alert delivery

Here is a minimal backend decision function. It uses the runtime's SHA-256 implementation and reads the first four digest bytes in a specified byte order. JSON array encoding keeps the flag key and user ID as separate fields. The function is deterministic for identical inputs; it does not claim that user IDs are secret or that cohort selection is an authorization check.

The percentage is expressed in basis points: 1,000 means 10%, and 10,000 means 100%. The denominator is 4,294,967,296, so every unsigned 32-bit value maps below one. Comparing a fraction with the threshold avoids inventing a special bucket for the 100% boundary.

```ts
import { createHash } from "node:crypto";

type Gate = Readonly<{
  key: string;
  enabled: boolean;
  rolloutBps: number;
}>;

function eligible(userId: string, gate: Gate): boolean {
  if (userId.length === 0 || gate.key.length === 0) {
    throw new Error("Stable user ID and flag key are required");
  }
  if (
    !Number.isInteger(gate.rolloutBps) ||
    gate.rolloutBps < 0 ||
    gate.rolloutBps > 10_000
  ) {
    throw new Error("rolloutBps must be an integer from 0 to 10000");
  }
  if (!gate.enabled) return false;

  const digest = createHash("sha256")
    .update(JSON.stringify([gate.key, userId]), "utf8")
    .digest();
  const fraction = digest.readUInt32BE(0) / 4_294_967_296;
  return fraction < gate.rolloutBps / 10_000;
}

type Candidate = Readonly<{
  ownerUserId: string;
  importId: string;
  expectedWindowEnd: string;
}>;

type Decision = Readonly<{
  candidate: Candidate;
  policyVersion: string;
  deliver: boolean;
}>;

function decide(
  candidate: Candidate,
  gate: Gate,
  policyVersion: string,
): Decision {
  return {
    candidate,
    policyVersion,
    deliver: eligible(candidate.ownerUserId, gate),
  };
}

const gate: Gate = {
  key: "marketplace-import-silence-v1",
  enabled: true,
  rolloutBps: 1_000,
};

const candidate: Candidate = {
  ownerUserId: "seller-1042",
  importId: "inventory-feed-27",
  expectedWindowEnd: "2026-11-05T06:00:00Z",
};

const decision = decide(candidate, gate, "release-policy-3");

// Identical inputs must preserve membership.
console.assert(
  decision.deliver === decide(candidate, gate, "release-policy-3").deliver,
);
console.assert(!eligible(candidate.ownerUserId, { ...gate, rolloutBps: 0 }));
console.assert(eligible(candidate.ownerUserId, { ...gate, rolloutBps: 10_000 }));
console.assert(!eligible(candidate.ownerUserId, { ...gate, enabled: false }));
```

This produces a decision, not a notification. The surrounding delivery worker must load current configuration, validate it, evaluate the candidate, and enforce duplicate suppression before sending. Its error path should record an invalid configuration and suppress this new delivery path, rather than silently treating an exception as permission. The assertions illustrate invariants; production tests should fail the build when an invariant fails.

Keep the flag key fixed while increasing the rollout percentage. A configuration revision can change without changing that key. Renaming the key, normalizing IDs differently, or switching the digest byte order changes the assignment function and can reshuffle membership even if the percentage stays at 10. Pin known input/output fixtures in tests before changing runtime code, and test that every account selected at a smaller threshold remains selected at a larger one.

Now connect the gate to meaningful evidence. For each detection window, record whether results arrived, whether the window was due, whether an alert candidate was created, and whether delivery was eligible, suppressed, attempted, or acknowledged. Attach the release policy version to the decision record. Aggregate counts can show candidate and delivery rates; detailed logs can carry import IDs for investigation without turning every import into a separate metric series.

Use severity deliberately.

RFC 5424 defines logging severity levels; an expected rollout suppression should not be represented as an import failure merely because no notification was sent. Otherwise, the deployment creates noise that obscures the condition the alert is supposed to detect.

Before expanding, exercise the stop sequence with a queued candidate, a retry, and a worker holding older configuration. Verify that disabling delivery leaves detection records intact and that retrying the same import window does not create another notification. Use a durable deduplication identity built from the import, expected window, and alert kind. The implementation of atomic claims and acknowledgment handling belongs to the delivery system; the hash cannot supply those guarantees.

## What can a rollback actually guarantee?

It can change future eligibility once workers observe the new configuration. It cannot retract an accepted notification, restore an overwritten checkpoint, or prove that an import produced useful results.

Those need separate contracts.

The main limitation is configuration freshness: a worker using an older snapshot can still approve delivery after the control plane has disabled it. The trade-off is explicit. Reading configuration more often narrows that exposure but adds a dependency to the delivery path; caching keeps that path independent for longer but extends the interval before a stop takes effect. Define a maximum accepted snapshot age and suppress this new notification path when the snapshot expires. For example, a hypothetical retry might arrive after the switch changes but before the worker refreshes its cache. Evaluate freshness at consumption time and retain the policy version in the decision log so an operator can distinguish stale approval from a notification that was already accepted. This does not eliminate the gap between checking permission and submitting a send. Closing that gap requires coordination with the delivery system, beyond this in-process predicate.

A rollback isn't a replay.

For the illustrative marketplace release, hold the hash key steady, pause expansion when observed delivery diverges from candidate counts, and disable the new delivery path when its behavior requires investigation. Preserve the older monitoring path until the new one has been exercised across the import schedules it must cover. A rollout that changes checkpoint storage or notification schemas also needs compatibility planning; setting the percentage to zero does not undo a data migration.

The snippet deliberately leaves scheduling and transport outside its boundary. An empty import can be legitimate, and a late import can still succeed. Define the expected result window and grace period for each schedule before alerting on absence. Without that definition, perfectly stable cohort membership only makes a noisy policy repeatable.

## References

The protocol reference establishes severity semantics. The runtime and language references document the hashing, byte reads, and serialization used in the example.

## Further reading

- RFC 5424, severity values: https://datatracker.ietf.org/doc/html/rfc5424#section-6.2.1
- Runtime cryptographic hash API: https://nodejs.org/api/crypto.html#cryptocreatehashalgorithm-options
- Unsigned digest reads and byte order: https://nodejs.org/api/buffer.html#bufreaduint32beoffset
- JSON array serialization: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify
