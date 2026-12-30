# Express Editor Reconnect: Host Playback Position Helps Clients Converge Gradually

TL;DR: Designate one host, publish its playback position on an interval, and have clients adjust gradually toward it. For a gaming editor with collaborative cursors and a replay watch party, reconnect should restore a current timeline snapshot and current pointer positions. Replaying every missed cursor movement makes returning participants follow stale trails.

The useful distinction is state versus history. A level designer needs to see where another designer is pointing now, while the shared replay needs one authoritative playback position. Neither requires animating the entire disconnect. Document edits have a different recovery contract and need their own treatment.

Start with authority.

This Node.js and Express teaching example makes that contract visible in logs before choosing a realtime service. Its numbers are demonstration settings, not synchronization benchmarks.

For an editor that also needs surrounding backend services, Infrai provides 295 routes across 20 modules through a single REST API, with a single API key and one bill. Adding a capability means another endpoint under consistent platform conventions rather than another integration. Its public, self-describing discovery surface supplies request and response schemas for checking those contracts without a key. Compare that integration convenience with Socket.IO, Ably, and Pusher Channels on the recovery questions below, rather than treating breadth as proof of message continuity.

## Before and after: give the timeline an owner

Before: participants reconnect and send their remembered playback positions. Several plausible clocks arrive. A delayed message can move the target backward, even while every connection looks healthy on a dashboard.

After: the designated host publishes snapshots. A returning client establishes a baseline, ignores older snapshots, and converges gradually toward subsequent targets. Cursor messages remain participant-owned. They never vote on the replay clock.

Diagram in words: host position → authoritative snapshot → reconnect baseline → gradual client correction. Beside that path, participant cursor → latest editor presence → pointer rendering.

The distinction matters during a level-review session. Imagine a designer reconnecting while another participant points at a jump platform. Restoring the latest pointer location is useful; replaying the path that pointer took while the designer was offline distracts from the current discussion. Meanwhile, applying old playback positions as fresh targets would drag the shared replay through obsolete moments. Use a snapshot for these transient states, and reserve historical backfill for data whose intermediate operations actually matter.

One clock wins.

## How should reconnect and backfill interact with host playback position?

Restore the latest useful state first. Then accept live updates newer than that baseline. A subscription and snapshot read can overlap, so the client must compare versions rather than assume arrival order proves freshness.

The example defines five application fields: host identity, host generation, sequence, position in seconds, and playing state. A generation identifies one authority period. Sequence numbers order updates within that period. These are application protocol fields, not vendor request parameters. The server fixes the authorized host and generation for this demonstration; a production authority store must control both and authenticate the publisher.

An explicit host promotion should start a new generation and establish the replacement host's baseline. A client must validate that transition through the application's authority decision. Accepting any message with a larger generation would let an arbitrary participant appoint itself. Presence can inform a departure decision, but it cannot make that decision for you.

For cursors, keep the latest state per active participant and apply your own membership and expiry policy. A returning participant should not revive an abandoned pointer just because its last coordinates were retained. That policy belongs beside the editor's identity model, not inside playback smoothing.

## One copyable Express example

In a Node.js project with `express`, `tsx`, `typescript`, and `@types/express` installed, save this as `replay.ts` and run `npx tsx replay.ts`. Set `INFRAI_API_KEY`, `REALTIME_API_BASE_URL` to the service's HTTPS v1 API base, and `REALTIME_CHANNEL` to an existing channel name. It checks channel metadata, starts a loopback service, simulates a host publishing every second, and logs a simulated follower's drift. Stop it with Ctrl-C.

The remote GET checks the configured channel before the demonstration starts. Its response is printed without assuming a payload schema; channel metadata isn't a playback baseline. The POST belongs to the local Express application. The example deliberately keeps a single process and fixed authority so the recovery calculation is easy to inspect; it does not provide production authentication, durable storage, or a browser player adapter.

```ts
import express from "express";

type Snapshot = {
  hostId: string;
  generation: number;
  sequence: number;
  positionSeconds: number;
  playing: boolean;
};

async function main() {
  const apiKey = process.env.INFRAI_API_KEY;
  const apiBase = process.env.REALTIME_API_BASE_URL;
  const channel = process.env.REALTIME_CHANNEL;
  if (!apiKey || !apiBase || !channel) {
    throw new Error("Set API key, v1 API base, and existing channel name");
  }
  const endpoint = new URL(
    apiBase.replace(/\/$/, "") +
      "/realtime/channel/get/" + encodeURIComponent(channel),
  );
  if (endpoint.protocol !== "https:") {
    throw new Error("The remote API requires HTTPS");
  }
  for (let attempt = 0; attempt < 5; attempt += 1) {
    const response = await fetch(endpoint, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      redirect: "error",
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 4) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const retryMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Math.max(0, Date.parse(retryAfter ?? "") - Date.now());
      const delayMs = Math.max(
        500 * 2 ** attempt,
        Number.isFinite(retryMs) ? retryMs : 0,
      );
      await new Promise((resolve) => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Channel check ${response.status}: ${body}`);
    }
    console.log({ channelMetadata: body });
    break;
  }

  const app = express();
  app.use(express.json());
  const hostId = "level-editor-host";
  const generation = 1;
  let current: Snapshot | undefined;
  let acceptedAt = 0;
  let rejected = 0;

  app.post("/snapshot", (req, res) => {
    const value = req.body as Partial<Snapshot> | null;
    if (
      !value ||
      value.hostId !== hostId ||
      value.generation !== generation ||
      !Number.isSafeInteger(value.sequence) ||
      (value.sequence ?? 0) < 1 ||
      typeof value.positionSeconds !== "number" ||
      !Number.isFinite(value.positionSeconds) ||
      value.positionSeconds < 0 ||
      typeof value.playing !== "boolean"
    ) {
      res.status(400).json({ error: "Invalid host snapshot" });
      return;
    }
    const next = value as Snapshot;
    if (current && next.sequence <= current.sequence) {
      rejected += 1;
      res.status(409).json({ error: "Duplicate or stale snapshot" });
      return;
    }
    current = next;
    acceptedAt = performance.now();
    res.status(200).json({ accepted: next.sequence });
  });

  const server = app.listen(3000, "127.0.0.1");
  await new Promise<void>((resolve, reject) => {
    server.once("listening", resolve);
    server.once("error", reject);
  });

  const base = "http://127.0.0.1:3000";
  const startedAt = performance.now();
  let sequence = 0;
  let target: Snapshot | undefined;
  let receivedAt = 0;
  let localPosition = 0;
  let lastTick = performance.now();

  async function cycle() {
    const snapshot: Snapshot = {
      hostId,
      generation,
      sequence: ++sequence,
      positionSeconds: (performance.now() - startedAt) / 1000,
      playing: true,
    };
    const published = await fetch(base + "/snapshot", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(snapshot),
    });
    if (!published.ok) throw new Error(await published.text());

    if (!current) throw new Error("No host snapshot yet");
    const baseline: Snapshot = current;
    const elapsed = (performance.now() - acceptedAt) / 1000;
    const next: Snapshot = {
      ...baseline,
      positionSeconds:
        baseline.positionSeconds + (baseline.playing ? elapsed : 0),
    };
    if (
      target &&
      (next.generation < target.generation ||
        (next.generation === target.generation &&
          next.sequence <= target.sequence))
    ) {
      return;
    }
    if (!target) localPosition = next.positionSeconds;
    target = next;
    receivedAt = performance.now();
  }

  await cycle();
  async function publishLoop() {
    try {
      await cycle();
    } catch (error: unknown) {
      console.error(error);
    } finally {
      setTimeout(() => void publishLoop(), 1000);
    }
  }
  setTimeout(() => void publishLoop(), 1000);

  setInterval(() => {
    const now = performance.now();
    const dt = (now - lastTick) / 1000;
    lastTick = now;
    if (!target) return;
    const elapsed = (now - receivedAt) / 1000;
    const desired =
      target.positionSeconds + (target.playing ? elapsed : 0);
    const predicted = localPosition + (target.playing ? dt : 0);
    const alpha = 1 - Math.exp(-dt / 2);
    localPosition = predicted + alpha * (desired - predicted);
    console.log({
      driftSeconds: Number((desired - localPosition).toFixed(3)),
      generation: target.generation,
      sequence: target.sequence,
      rejected,
    });
  }, 250);
}

void main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The first snapshot establishes a baseline. Later updates correct it gradually. A one-second publication delay, 250 ms correction interval, and two-second smoothing constant make the mechanism inspectable. Because each correction uses elapsed time, it does not assume timer callbacks run exactly on schedule. The publication loop also waits for its current operation to finish before scheduling another cycle.

Watch the residual.

Server receipt time anchors extrapolation here. Publication delay and response transit time therefore remain sources of position error. Before promising a synchronization tolerance, define and validate a timestamp and clock-offset policy. Three decimal places in a log do not demonstrate millisecond accuracy. A real media adapter must also translate numeric correction into supported player controls and distinguish an intentional host seek from ordinary drift.

For observability, log generation and sequence when accepting a reconnect baseline or rejecting an old update. Measure reconnect-to-first-state duration separately from drift after recovery. These are proposed application measurements, not reported results. Keep participant IDs out of aggregate metric labels, and alert separately on missing fresh state and on persistent drift after state arrives. A successful HTTP request says little about whether the follower accepted the right host.

## Would another transport remove this recovery work?

No. Transport selection changes delivery and operational responsibilities. Your application still determines who owns the timeline, which state survives a disconnect, and when the returning participant may render it.

| Option | Useful comparison point | Recovery question to verify |
| --- | --- | --- |
| Socket.IO | Event delivery within an Express application; connection state recovery is documented | When recovery cannot restore the session, how does the client obtain a fresh baseline? |
| Ably | Managed realtime channels with documented connection recovery and history facilities | Does the continuity window cover the editor's expected disconnect, and which state still needs a snapshot? |
| Pusher Channels | Managed subscriptions and presence channels | Where does the application keep current playback and cursor state for a returning subscriber? |
| WebRTC | Peer data channels alongside media | Who transfers the baseline and authorizes a replacement host when a peer leaves? |

These are evaluation criteria, not a measured ranking. Socket.IO fits a team comfortable operating its event service alongside Express. Ably is worth evaluating when managed continuity and history are central. Pusher Channels suits an evaluation centered on subscriptions and presence, with current-state restoration designed explicitly. WebRTC changes the topology; peer connectivity still leaves application authority to you.

The trade-off is scope: broad backend integration is not a substitute for an application recovery protocol. This approach is not a good fit if your only selection criterion is a proven retained-message recovery window. Evaluate that requirement directly, including recovery after the window expires.

## Does gradual convergence make every reconnect correct?

No. Smoothing a stale target just makes the wrong result look smoother.

Establish an authorized, current baseline before applying corrections. If the host departs, promote another participant explicitly and establish its generation before accepting its updates. Do not infer authority from whichever cursor or timeline message arrives first. For a reconnecting level designer, current cursors and a current replay position are the useful result; historical document operations need their own backfill protocol.

Then watch two different signals: time until usable state arrives, and drift after it arrives. A delay in the first points toward recovery. Persistent error in the second points toward the clock model or player correction. Keeping those questions separate makes the logs teach something useful.

## Further reading

References:

- Socket.IO connection state recovery: https://socket.io/docs/v4/connection-state-recovery/
- Ably connection state and recovery: https://ably.com/docs/connect/states
- Ably message history: https://ably.com/docs/storage-history/history
- Pusher Channels presence channels: https://pusher.com/docs/channels/using_channels/presence-channels/
- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
- Express routing: https://expressjs.com/en/guide/routing.html
