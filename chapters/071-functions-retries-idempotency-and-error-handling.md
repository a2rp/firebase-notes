# Chapter 071: Retries, Idempotency, and Error Handling

Cloud Functions run over a distributed system: networks fail, dependencies time out, and a process may stop after doing only part of its work. A reliable function makes its outcomes observable and safe to retry.

An event-driven function can be invoked more than once for the same event. “At least once” delivery means your code must not assume “exactly once.” If an action charges money, sends an email, increments a counter, or creates another record, plan for duplicate execution.

## 1. Recognize error categories

| Error kind | Example | Typical response |
| --- | --- | --- |
| Invalid input | Required field is missing | Reject or record as permanent failure; retry will not fix it |
| Permission error | Runtime identity lacks access | Fix IAM or stop retrying until fixed |
| Transient dependency failure | Temporary network timeout | Retry with backoff if the operation is safe |
| Duplicate event | Same event delivered again | Detect the event/operation ID and return safely |
| Code bug | Undefined property access | Fix code; retries can create a retry loop |

The key question is: “Would running this exact operation again later likely succeed?” Retry only failures that may recover, and make the operation safe to repeat first.

## 2. Understand retry behavior

Background event functions have at-least-once delivery semantics. By default, a failed invocation may not be retried. In 2nd gen, you can opt into retry-on-failure for supported event triggers. Retries use backoff and the current retry window for 2nd gen background functions is up to 24 hours; confirm current settings and behavior for your trigger type.

Example configuration:

```js
const { onDocumentCreated } = require("firebase-functions/v2/firestore");

exports.processJob = onDocumentCreated(
  {
    document: "jobs/{jobId}",
    region: "us-central1",
    retry: true,
  },
  async (event) => {
    // Process safely and throw only when a retry may help.
  },
);
```

Enabling retries can repeatedly execute a function when a permanent bug or invalid record exists. Test failures before enabling retries, log useful context, and consider an age limit or dead-letter path for events that should no longer be processed.

## 3. Make database writes idempotent

An operation is idempotent when applying it multiple times has the same final outcome as applying it once. Setting a fixed field to a known value is often idempotent; blindly incrementing a counter is not.

Not idempotent:

```js
await db.doc(`users/${uid}`).update({ points: FieldValue.increment(10) });
```

If the event runs twice, it may add 20 points. One pattern is a transaction with a deterministic event record:

```js
const { getFirestore, FieldValue } = require("firebase-admin/firestore");
const db = getFirestore();

async function awardPointsOnce(uid, eventId, points) {
  const eventRef = db.doc(`processedEvents/${eventId}`);
  const userRef = db.doc(`users/${uid}`);

  return db.runTransaction(async (tx) => {
    const eventDoc = await tx.get(eventRef);
    if (eventDoc.exists) return { alreadyProcessed: true };

    tx.set(eventRef, { uid, points, processedAt: FieldValue.serverTimestamp() });
    tx.set(userRef, { points: FieldValue.increment(points) }, { merge: true });
    return { alreadyProcessed: false };
  });
}
```

The processed marker and counter update happen atomically in Firestore. Use a trusted event ID and a deterministic document path. Decide how long to keep event records; deleting them too early can allow an old event to apply again.

## 4. External side effects need their own idempotency

A Firestore transaction cannot atomically commit with a third-party email or payment provider. If a function charges a card and then crashes before writing `processed: true`, a retry could charge again.

Safer approaches include:

- Pass the stable event ID as an idempotency key if the provider supports it.
- Store a durable processing state such as `pending`, `completed`, or `failed`.
- Use an outbox pattern: transactionally record the request, then have a worker send it and mark it complete.
- Reconcile uncertain outcomes with the provider before repeating an action.
- Never assume a timeout means the provider did nothing; the request may have succeeded while the response was lost.

## 5. Return and throw correctly

For HTTP functions, send one response and finish the handler. For callable functions, throw `HttpsError` for expected caller-facing errors. For background functions, return or await every promise so the runtime knows when the work has completed.

Incorrect:

```js
exports.bad = onDocumentCreated("notes/{noteId}", (event) => {
  saveSummary(event); // Promise is not returned or awaited.
});
```

Correct:

```js
exports.good = onDocumentCreated(
  { document: "notes/{noteId}", region: "us-central1" },
  async (event) => {
    await saveSummary(event);
  },
);
```

If the async operation rejects, the function can report failure according to its trigger and retry configuration. Unhandled errors should be intentional, not accidental.

## 6. Separate permanent failures from retryable ones

Validate required fields before expensive processing. If a record is malformed and cannot become valid on retry, write it to a quarantine or error collection and complete the function successfully after recording the failure. If an external service is temporarily unavailable, allow retry or enqueue another attempt with controlled backoff.

Do not swallow every error:

```js
try {
  await processRecord(data);
} catch (error) {
  console.error("Processing failed", error);
  // Returning here reports success even though work failed.
}
```

Choose deliberately. If a temporary failure should be retried, rethrow it. If it is permanent and has been durably recorded for manual review, return successfully. Ensure logs include a correlation ID but not passwords, tokens, or sensitive payloads.

## 7. Monitor failures and retries

Review function error counts, retry counts, execution time, and queue depth where applicable. Alert on repeated failures rather than waiting for a user report. Add a run or event ID to structured logs so duplicate executions can be correlated.

Test cases should include:

- The same event ID delivered twice.
- A dependency failure before any write.
- A failure after an external request but before the local completion record.
- A malformed event that should be quarantined rather than retried forever.
- A long-running task that exceeds the timeout.

## 8. Exercises with answers

### Exercise 1: Is an increment idempotent?

An event handler adds 5 to a user's counter. Is repeating the handler safe?

**Answer:** No. A repeated invocation adds another 5. Use a transaction and a processed-event marker or another deduplication method.

### Exercise 2: When should a function retry?

The function receives a record missing a required `uid`. Will retrying the same record likely fix it?

**Answer:** Usually not. Treat it as a permanent invalid event, record/quarantine it, and avoid repeated retries.

### Exercise 3: Lost provider response

The payment provider charged the customer but the network timed out before the function received a response. What should the function do before charging again?

**Answer:** Use the same provider idempotency key or query/reconcile the provider's status. A timeout does not prove the first charge failed.

### Exercise 4: Dropped Promise

Why should a background function `await` or return a Promise from a write operation?

**Answer:** The runtime needs to know that asynchronous work is still running. If the Promise is dropped, the function may end before the write completes.

### Exercise 5: Retry window

If a permanent bug remains in a function with retries enabled, what can happen?

**Answer:** The event may be retried repeatedly until the retry window expires, wasting resources and producing many errors. Fix the bug, disable retry when appropriate, or add a permanent-failure path.

## 8. Coding challenge with solution

**Challenge:** Implement a function that processes a Firestore event once by writing a deterministic `handledEvents/{eventId}` marker. If the marker exists, exit. If processing throws, the transaction must not mark the event complete.

**Solution:**

```js
const { getFirestore, FieldValue } = require("firebase-admin/firestore");
const db = getFirestore();

async function handleOnce(eventId, payload) {
  const marker = db.doc(`handledEvents/${eventId}`);

  return db.runTransaction(async (tx) => {
    const existing = await tx.get(marker);
    if (existing.exists) return { duplicate: true };

    // Keep deterministic database changes inside this transaction.
    tx.set(db.doc(`summaries/${eventId}`), { payload, createdAt: FieldValue.serverTimestamp() });
    tx.create(marker, { processedAt: FieldValue.serverTimestamp() });
    return { duplicate: false };
  });
}
```

In this example, Firestore transaction retries are handled by the SDK and the summary path is deterministic. For an external API call, do not place a non-idempotent network call inside a Firestore transaction callback; use an outbox or provider idempotency key.

## Chapter checklist

- I understand at-least-once delivery and optional retries.
- I enable retries only when transient recovery is useful and the handler is safe to repeat.
- I use stable event IDs and idempotent database writes.
- I handle uncertain external side effects with provider keys or an outbox.
- I return/await asynchronous work, classify errors, and monitor retry patterns.

## References

- [Cloud Functions retries](https://firebase.google.com/docs/functions/retries)
