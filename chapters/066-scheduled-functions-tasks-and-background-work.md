# Chapter 066: Scheduled Functions, Tasks, and Background Work

Some backend work should happen at a chosen time rather than in response to a user click. Examples include sending a daily report, removing expired temporary records, or checking a queue for overdue work. Firebase scheduled functions use Cloud Scheduler to invoke a function according to a schedule.

Scheduled functions are different from task queues. A schedule starts work at repeated times; a task queue lets trusted backend code enqueue individual tasks with controlled dispatch and retry behavior.

## 1. Create a scheduled function

In 2nd-gen Node.js code, import `onSchedule` from `firebase-functions/v2/scheduler`:

```js
const { onSchedule } = require("firebase-functions/v2/scheduler");

exports.dailyHealthCheck = onSchedule(
  {
    schedule: "every day 03:00",
    timeZone: "Etc/UTC",
    region: "us-central1",
  },
  async (event) => {
    console.log("Daily health check started", event.scheduleTime);
    // Run a bounded, retry-safe job here.
  },
);
```

You can also use Unix crontab syntax. For example, `"0 9 * * 1"` means every Monday at 09:00 in the selected time zone. The `timeZone` value should be a valid time zone name, such as `Asia/Kolkata` or `Etc/UTC`. Prefer an explicit time zone so daylight-saving changes or default assumptions do not surprise you.

Deploying the scheduled function creates an associated scheduler job and function. The Firebase CLI reports the deployed function. Avoid manually modifying or deleting the managed scheduler job without understanding the effect on the function.

## 2. Make a job safe to repeat

A schedule can invoke a new run while a previous run is still working. A job might also partially finish and then fail. Design the job so rerunning the same interval does not duplicate harmful effects.

Useful patterns:

- Give each run a deterministic period key, such as `2026-12-10`.
- Store a job record with `started`, `completed`, and error state.
- Process bounded pages instead of loading an entire collection into memory.
- Make updates deterministic, such as setting a value instead of incrementing blindly.
- Use a lease or lock with an expiration when overlap must be prevented.
- Record an idempotency key before calling an external system.

For example, a daily summary document can be written to `dailySummaries/{date}`. If the same day's job runs twice, the second run updates the same destination rather than creating two summaries.

## 3. Example: remove expired temporary records in batches

This simplified sample processes up to 100 expired documents per run. A real job should also delete related Storage objects if needed and have careful retry handling.

```js
const { initializeApp } = require("firebase-admin/app");
const { getFirestore, Timestamp } = require("firebase-admin/firestore");
const { onSchedule } = require("firebase-functions/v2/scheduler");

initializeApp();
const db = getFirestore();

exports.cleanExpiredDrafts = onSchedule(
  { schedule: "every 24 hours", timeZone: "Etc/UTC", region: "us-central1" },
  async () => {
    const cutoff = Timestamp.now();
    const page = await db.collection("drafts")
      .where("expiresAt", "<=", cutoff)
      .orderBy("expiresAt")
      .limit(100)
      .get();

    if (page.empty) {
      console.log("No expired drafts found");
      return;
    }

    const batch = db.batch();
    for (const doc of page.docs) batch.delete(doc.ref);
    await batch.commit();
    console.log(`Deleted ${page.size} expired drafts`);
  },
);
```

This sample runs one bounded page each time. If more than 100 records are expired, later runs continue. Production code should check the needed Firestore index, decide how to handle a document that lacks `expiresAt`, and remove any associated objects. Avoid an unbounded loop that may exceed execution time or memory.

## 4. Scheduled functions versus task queues

Use a scheduled function when the rule is time-based: “run every night” or “run at the start of each hour.” Use a task queue when you need to enqueue work for a specific item and control dispatch rate, deadlines, or retries.

| Need | Better starting point |
| --- | --- |
| Generate one daily report | Scheduled function |
| Send a welcome email for each new account | Event trigger or queued task |
| Retry one expensive image conversion with controlled rate | Task queue |
| Process thousands of records gradually | Task queue or paged scheduled job, depending on how work is created |
| Run a cleanup scan every Sunday | Scheduled function |

Do not sleep inside a function waiting for a future time. Enqueue a scheduled task or store the due time and have a scheduler/worker process it.

## 5. Time zones and schedule behavior

Schedule strings can be easy to misread. Document the intended human time, the selected timezone, and the schedule expression. For example:

```js
{
  schedule: "0 9 * * 1-5",
  timeZone: "Asia/Kolkata",
}
```

This asks for 09:00 on weekdays in India Standard Time. It does not mean “09:00 in every user's local time.” For per-user reminders, a single scheduled function usually needs to read each user's time zone, find due records, and process them safely, or use tasks with explicit scheduling.

Avoid assuming the function starts at the exact second. Scheduler delivery and execution may have latency. Use a due-time query and idempotency key rather than expecting an exact real-time alarm.

## 6. Monitor and control work

Log a job/run identifier, scheduled timestamp, number of records scanned, number completed, and a safe error summary. Alert on repeated failures and unusually long runs. Keep secrets out of logs.

Budget for the Scheduler job and the function runtime, as well as Firestore reads/writes, external API calls, and any queue services. A schedule that runs every minute can create a large number of invocations even when it finds no work. Use the least frequent schedule that still meets the product requirement and query efficiently.

## 7. Test locally and release carefully

Use the Functions emulator to test the job handler logic. Scheduler timing itself may not behave like a production clock in a local run, so separate the business logic into a function that can be called directly from tests:

```js
async function cleanExpiredDraftsAt(db, cutoff) {
  // Query and process a bounded page for a supplied cutoff.
}
```

Then unit-test the logic with seeded emulator data, and keep the scheduled trigger as a thin wrapper that passes a current timestamp. Before production, verify that the scheduler API is enabled, project selection is correct, and the job will not affect unintended data.

## 8. Exercises with answers

### Exercise 1: Read a cron schedule

What does `"0 9 * * 1"` mean?

**Answer:** At minute 0 of hour 9 every Monday, interpreted in the configured time zone.

### Exercise 2: Select schedule or queue

You need to send a reminder exactly 30 minutes after each user creates a reservation. Which is a better fit: a daily cleanup schedule or a task queue with a scheduled time?

**Answer:** A per-reservation task queue with a scheduled time is a better fit. A daily scan could be used for some products but may send late reminders and require scanning many records.

### Exercise 3: Why bound the query?

Why should a cleanup job process 100 expired records per page instead of loading 100,000 into memory?

**Answer:** Bounded pages reduce memory use, execution time, and the chance of exceeding service limits. Later runs can continue processing.

### Exercise 4: Prevent duplicate daily reports

The scheduled job sometimes overlaps. How can it avoid creating duplicate report documents?

**Answer:** Use a deterministic document ID based on the reporting date, such as `dailyReports/2026-12-10`, and make the write idempotent. For external side effects, use an idempotency record or lock.

### Exercise 5: Does 09:00 schedule mean each user's 09:00?

The schedule uses `timeZone: "Asia/Kolkata"`. Does this automatically send reminders at 09:00 in every user's location?

**Answer:** No. It runs according to one configured time zone. Per-user local reminders need user-time-zone logic or individually scheduled tasks.

## 8. Coding challenge with solution

**Challenge:** Create a scheduled function that runs every Monday at 09:00 in `Asia/Kolkata` and writes the current UTC run time to a deterministic `weeklyRuns` document. Explain why this path is useful.

**Solution:**

```js
const { initializeApp } = require("firebase-admin/app");
const { getFirestore, FieldValue } = require("firebase-admin/firestore");
const { onSchedule } = require("firebase-functions/v2/scheduler");

initializeApp();
const db = getFirestore();

exports.weeklyRunMarker = onSchedule(
  {
    schedule: "0 9 * * 1",
    timeZone: "Asia/Kolkata",
    region: "us-central1",
  },
  async () => {
    const dateKey = new Date().toISOString().slice(0, 10);
    await db.doc(`weeklyRuns/${dateKey}`).set({
      lastStartedAt: FieldValue.serverTimestamp(),
      state: "started",
    }, { merge: true });
  },
);
```

The deterministic path makes it straightforward to inspect one run per date and makes retries less likely to create duplicate documents. A production task should mark completion or failure and handle a run that spans a UTC date boundary by deriving a business-date key in the intended timezone.

## Chapter checklist

- I can create a schedule with an explicit timezone.
- I know when to use a schedule versus an individual task queue.
- I make scheduled work bounded, observable, and safe to rerun.
- I understand schedule timing is not an exact real-time guarantee.
- I test job logic locally and verify production project and billing configuration before deployment.

## References

- [Schedule functions](https://firebase.google.com/docs/functions/schedule-functions)
