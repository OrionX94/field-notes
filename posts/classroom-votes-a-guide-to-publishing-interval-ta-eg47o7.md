# Classroom Votes: A Guide to Publishing Interval Tallies and Backfill

| Pick this when | Serious option | Reconnect and backfill decision |
| --- | --- | --- |
| You want to evaluate channel delivery alongside a separate durable worker. | Pusher Channels + Amazon SQS | Design the database snapshot and queue-to-channel handoff explicitly. |
| You want a managed messaging option and can evaluate its recovery rules. | Ably | Check recovery and history documentation against the classroom workflow. |
| You want to own the application server and its recovery behavior. | Socket.IO | Evaluate connection state recovery, then define an application snapshot for connections outside that path. |
| You want an HTTP-facing backend interface across delivery and background work. | A combined REST service | Verify both capability schemas and the durability boundary before selecting it. |

A classroom poll needs durable votes; a typing indicator needs permission to disappear. TL;DR: record every vote in your database, recompute the tally on a short interval, and publish only that snapshot. Start with a one-second interval as a product choice. On reconnect, return the latest stored tally; on close, store and publish a final one. Keep read receipts as durable progress and typing as expiring activity.

That distinction makes the dashboards useful, too. A successful publish measures a server action. It doesn't prove that a student saw the result.

## How should we aggregate votes and publish a tally on an interval?

Picture a lesson with a live poll, a discussion box, and read receipts for the teacher's explanation. These features share a screen. They don't share a retention policy.

Diagram in words: student vote → database transaction → interval aggregation → stored tally → connected classroom. A returning student takes a shorter path: reconnect → stored tally → current view. Background delivery starts from a durable record, and a worker hands that record to the live transport. Keep that handoff observable.

For typing, expire old activity. Replaying an old “student is typing” message after the student has left is misleading. For a read receipt, persist the student's progress against a specific message or explanation. A receipt for one explanation must not mark the next one as read. For the poll, backfill the aggregate rather than replaying each student's individual ballot.

Store the truth.

Publishing every vote is a trade-off: immediate updates cost more fan-out work. Publishing after every vote couples write activity to audience size. If each of N participants votes and each update reaches N participants, the delivery count grows with N squared. Interval publishing groups those changes into a bounded cadence. The trade-off is deliberate staleness: a tally can lag until the next interval, plus processing and delivery time. One second can feel live enough; it isn't a measured latency guarantee.

The useful teaching question is specific: after a reconnect, does the student need every transition, or just the latest correct state? A live tally usually needs the latter. A notification that requires acknowledgment may need its own durable record and retry policy.

## Pick the stack by the handoff you will operate

Pusher Channels plus Amazon SQS is a serious choice when the team wants to evaluate channel delivery and background processing separately. It means two provider relationships and two credential configurations: Pusher credentials and AWS credentials. Your application supplies the glue that consumes a queued notification, publishes it, records the outcome, and decides when to acknowledge or retry. Neither choosing a queue nor choosing a channel removes the need to define what an offline student will read later.

Ably belongs on the shortlist when managed messaging recovery is central to the evaluation. Read its connection recovery and history documentation against an explicit classroom test: disconnect during voting, close the poll, reconnect, and compare the rendered tally with the database. Decide which recovery behavior meets that test before adding a separate event archive. Evaluate a documented recovery mechanism within its stated conditions.

Socket.IO fits teams that want to operate their own application server and control delivery behavior. Its connection state recovery documentation is a useful starting point. Keep a snapshot path as well. The application still needs a defined answer when recovery doesn't apply, and owning that answer brings deployment and operational work.

Infrai fits a classroom worker that wants a plain REST API with no SDK, plus one key and one bill for realtime and scheduling across 295 routes and 20 modules. Anything that can send an HTTP request can call it; there is no client library version to maintain. Its public discovery surface exposes request and response schemas, which helps verify the realtime and jobs handoff before implementation. For this classroom, the realtime publisher and scheduled worker share one credential configuration instead of maintaining separate provider credentials. The intended architecture is durable background work feeding live delivery, so an offline user's notification remains durable work rather than depending on a transient publish. That architecture still needs an explicit acknowledgment and backfill design; a shared key alone cannot establish delivery semantics. The combined approach also means one vendor to trust, one bill, and one outage surface.

For this classroom, choose on recoverability and operator visibility. Compare the state after reconnect, the work needed to diagnose a delayed final result, and the credentials the team must manage. Pricing doesn't resolve those questions.

## Build the snapshot boundary before the transport adapter

Here is a focused Node.js and Express implementation of the poll boundary. It uses a local SQLite database for durable votes and snapshots, and server-sent events for live tally delivery. Connected clients receive snapshots; reconnecting clients receive the stored snapshot first. This example does not implement a provider's queue protocol.

Install Express and the TypeScript runner tsx, save the block as classroom.ts, and run it with tsx on a Node.js release that supports node:sqlite. The process listens on port 3000. Keep classroom.sqlite on persistent storage.

The two application routes are vote submission and a tally stream. Submit JSON containing a stable studentId and choice of "A" or "B". These are application fields, not a vendor request schema.

```ts
import express from "express";
import type { Response } from "express";
import { DatabaseSync } from "node:sqlite";

const db = new DatabaseSync("classroom.sqlite");
db.exec(`
  CREATE TABLE IF NOT EXISTS votes (
    student_id TEXT PRIMARY KEY,
    choice TEXT NOT NULL CHECK (choice IN ('A', 'B'))
  );
  CREATE TABLE IF NOT EXISTS snapshot (
    id INTEGER PRIMARY KEY CHECK (id = 1),
    body TEXT NOT NULL
  );
  CREATE TABLE IF NOT EXISTS poll (
    id INTEGER PRIMARY KEY CHECK (id = 1),
    closed INTEGER NOT NULL
  );
  INSERT OR IGNORE INTO poll VALUES (1, 0);
`);

const app = express();
app.use(express.json({ limit: "2kb" }));
const clients = new Set<Response>();

function closed(): boolean {
  const row = db.prepare("SELECT closed FROM poll WHERE id = 1")
    .get() as { closed: number };
  return row.closed === 1;
}

function aggregate(final: boolean): string {
  const counts = { A: 0, B: 0 };
  const rows = db.prepare(
    "SELECT choice, COUNT(*) AS n FROM votes GROUP BY choice"
  ).all() as { choice: "A" | "B"; n: number }[];
  for (const row of rows) counts[row.choice] = row.n;
  return JSON.stringify({
    pollId: "lesson-check",
    counts,
    final,
    generatedAt: new Date().toISOString()
  });
}

const persist = db.prepare(
  "INSERT INTO snapshot VALUES (1, ?) " +
  "ON CONFLICT(id) DO UPDATE SET body = excluded.body"
);

function saveSnapshot(final: boolean): string {
  const body = aggregate(final);
  persist.run(body);
  return body;
}

function publish(body: string): void {
  for (const client of clients) {
    if (!client.write("data: " + body + "\n\n")) {
      clients.delete(client);
      client.end();
    }
  }
  console.log(JSON.stringify({
    event: "tally_published",
    connectedStudents: clients.size,
    snapshot: JSON.parse(body)
  }));
}

const upsertVote = db.prepare(
  "INSERT INTO votes VALUES (?, ?) " +
  "ON CONFLICT(student_id) DO UPDATE SET choice = excluded.choice"
);

app.post("/votes", (req, res) => {
  const { studentId, choice } = req.body ?? {};
  if (
    typeof studentId !== "string" ||
    studentId.length < 1 ||
    studentId.length > 128 ||
    (choice !== "A" && choice !== "B")
  ) {
    res.status(400).json({ error: "Invalid studentId or choice" });
    return;
  }
  if (closed()) {
    res.status(409).json({ error: "Poll is closed" });
    return;
  }
  upsertVote.run(studentId, choice);
  res.status(200).json({ recorded: true });
});

if (!closed()) saveSnapshot(false);

app.get("/tally", (_req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.flushHeaders();
  const row = db.prepare("SELECT body FROM snapshot WHERE id = 1")
    .get() as { body: string };
  res.write("data: " + row.body + "\n\n");
  clients.add(res);
  res.on("close", () => clients.delete(res));
});

const timer = setInterval(() => {
  if (!closed()) publish(saveSnapshot(false));
}, 1000);

const server = app.listen(3000);
let stopping = false;
process.on("SIGINT", () => {
  if (stopping) return;
  stopping = true;
  clearInterval(timer);
  db.exec("BEGIN IMMEDIATE");
  let body: string;
  try {
    db.prepare("UPDATE poll SET closed = 1 WHERE id = 1").run();
    body = saveSnapshot(true);
    db.exec("COMMIT");
  } catch (error) {
    db.exec("ROLLBACK");
    throw error;
  }
  publish(body);
  for (const client of clients) client.end();
  clients.clear();
  server.close(() => db.close());
});
```

The student key makes a retry of the same ballot an update to one row. It doesn't add another vote. Changing a choice also updates that row. This is a single-choice poll policy; decide explicitly if your classroom needs a different policy.

The final snapshot matters more than the timer. In this demonstration, an interrupt closes the poll, stores the closed flag and final tally in one transaction, publishes it, and ends the streams. Restarting the process preserves the closed poll and its final snapshot. A production application should give poll closure an authenticated product action. Process termination is only the demonstration trigger.

Notice the backpressure choice. A slow stream is closed when its write buffer fills. That student can reconnect and obtain a full snapshot. This trades transition history for a current view, which suits a tally but would be a poor silent substitution for a notification that requires acknowledgment.


For an HTTP-backed deployment, the companion check below reads that stored tally and exercises the scheduling-to-publication handoff with one key. Configure BACKEND_ORIGIN with the service's HTTPS API origin, INFRAI_API_KEY with the server credential, and SCHEDULE_REQUEST_JSON and PUBLISH_REQUEST_TEMPLATE with schema-validated request bodies from public discovery. Keep credentials on the server.

The scheduling check caps each job at 900 seconds; longer work belongs in a queue worker. The template is a deployment input, not a claimed API schema. In its JSON, place the unquoted token __TALLY_JSON__ where the tally belongs and __SCHEDULE_JSON__ where the scheduling response belongs. This lets the response feed publication without assuming an undocumented response field. Configure the scheduling request for your authenticated worker target; this check creates that schedule and publishes one stored snapshot. It doesn't turn a cron schedule into a one-second timer or implement queue consumption.

Save this companion as delivery-check.ts and run it with tsx after the classroom database has a snapshot. The same origin and Authorization header are used for both requests. Retries retain their operation's idempotency key.

```ts
import { randomUUID } from "node:crypto";
import { DatabaseSync } from "node:sqlite";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error("Missing environment variable: " + name);
  return value;
}

async function main(): Promise<void> {
  const origin = new URL(required("BACKEND_ORIGIN"));
  if (origin.protocol !== "https:") throw new Error("HTTPS required");
  const key = required("INFRAI_API_KEY");
  const scheduleBody = JSON.parse(required("SCHEDULE_REQUEST_JSON"));
  if (
    typeof scheduleBody.timeout_seconds !== "number" ||
    scheduleBody.timeout_seconds < 1 ||
    scheduleBody.timeout_seconds > 900
  ) {
    throw new Error("Schedule timeout_seconds must be between 1 and 900");
  }

  async function post(path: string, body: string): Promise<unknown> {
    const idempotencyKey = randomUUID();
    for (let attempt = 0; attempt < 5; attempt++) {
      const response = await fetch(new URL(path, origin), {
        method: "POST",
        headers: {
          Authorization: "Bearer " + key,
          "Content-Type": "application/json",
          "Idempotency-Key": idempotencyKey
        },
        body
      });
      const text = await response.text();
      if (response.status === 429 && attempt < 4) {
        const retryAfter = response.headers.get("Retry-After");
        const seconds = retryAfter === null ? NaN : Number(retryAfter);
        const date = retryAfter === null ? NaN : Date.parse(retryAfter);
        const requested = Number.isFinite(seconds)
          ? seconds * 1000
          : Number.isFinite(date) ? date - Date.now() : 0;
        const delay = Math.max(1000 * 2 ** attempt, requested);
        await new Promise(resolve => setTimeout(resolve, delay));
        continue;
      }
      if (!response.ok) {
        throw new Error("HTTP " + response.status + ": " + text);
      }
      return text.length ? JSON.parse(text) : null;
    }
    throw new Error("Retry limit reached");
  }

  const db = new DatabaseSync("classroom.sqlite", { readOnly: true });
  let tally: unknown;
  try {
    const row = db.prepare("SELECT body FROM snapshot WHERE id = 1")
      .get() as { body: string } | undefined;
    if (!row) throw new Error("No classroom snapshot");
    tally = JSON.parse(row.body);
  } finally {
    db.close();
  }
  const template = required("PUBLISH_REQUEST_TEMPLATE");
  if (
    !template.includes("__TALLY_JSON__") ||
    !template.includes("__SCHEDULE_JSON__")
  ) {
    throw new Error("Publication template needs both JSON tokens");
  }
  const schedule = await post(
    "/v1/cron/create", JSON.stringify(scheduleBody)
  );
  const publication = JSON.stringify(JSON.parse(
    template
      .replaceAll("__TALLY_JSON__", JSON.stringify(tally))
      .replaceAll("__SCHEDULE_JSON__", JSON.stringify(schedule))
  ));
  await post("/v1/realtime/publish", publication);
  console.log("Stored tally publication accepted");
}

main().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

Treat this as a deployment check, not an atomic transaction across services. Validate both request configurations before running it, and retain operation identifiers durably in a production worker so a process restart reuses the same logical delivery. A successful scheduling response establishes schedule creation; it is not evidence that an offline student received a notification.

## Observe the gap between publication and understanding

Before aggregation, “messages sent” can look healthy while the application floods the classroom with redundant updates. After aggregation, a lower message count can be exactly the desired result. Count accepted ballots, snapshot age, publication attempts, and reconnect backfills separately. Give each log a poll identifier. Keep student identifiers out of metric labels.

The example logs publication and its snapshot timestamp. That's a starting signal, not a complete monitoring system.

For a durable worker, add the age of the oldest pending notification and the number of attempts for a logical delivery. Carry the same application delivery identifier from the durable record into the live publication and any acknowledgment. A worker retry must not create a second logical notification, and acknowledgment must follow the application's actual success condition. Sending a socket message and recording a student's read receipt are different events.

Test the seam with a small classroom exercise: submit two distinct student ballots, repeat one unchanged ballot, disconnect the tally stream, close the poll, and reconnect after restart. Expect two votes and a final snapshot. Then test a changed choice and confirm that the total participant count stays constant. These are acceptance checks, not performance measurements.

Typing activity deserves a separate expiry check. Read receipts deserve an identity and message-version check. Putting all three features on one graph would hide the very mistakes the graph should explain.

## Limits that affect the classroom decision

This implementation handles one poll in one process. It doesn't authenticate students, isolate classrooms, persist read receipts, implement typing expiry, or provide a durable notification worker. Derive student identity from an authenticated session before exposing vote submission, and partition stored state by classroom and poll before extending the example.

A snapshot can restore the current tally. It cannot prove that a disconnected student received an earlier explanation or reconstruct every intermediate vote count. Keep durable notification and receipt records when those distinctions matter. For multiple application instances, define one aggregation owner or a coordination mechanism; otherwise each process can emit the same interval independently.

The 1000ms timer is an initial product setting. Validate it with the teaching interaction, then set alert thresholds around the actual tolerated staleness.

## Sources

References for the transport and queue options, recovery semantics, and implementation APIs:

- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Amazon SQS developer guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Ably connection state recovery](https://ably.com/docs/connect/states)
- [Ably message history](https://ably.com/docs/storage-history/history)
- [Socket.IO connection state recovery](https://socket.io/docs/v4/connection-state-recovery)
- [Node.js SQLite API](https://nodejs.org/api/sqlite.html)
- [Express API reference](https://expressjs.com/en/5x/api.html)
