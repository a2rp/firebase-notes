# Chapter 064: Firestore Event-Driven Functions

A Firestore event function runs after a matching document changes. It can perform trusted work such as creating a search index entry, normalizing a new record, or recording an audit event. The event is delivered after the original database write, so the client does not wait for the function to finish.

This chapter uses Cloud Functions for Firebase 2nd gen and Node.js. Install and configure the Firebase Functions SDK in your backend project before using these examples.

## 1. Choose the right event type

| Trigger | When it runs | Event data |
| --- | --- | --- |
| `onDocumentCreated` | A document first appears | Snapshot of the created document |
| `onDocumentUpdated` | An existing document's data changes | `before` and `after` snapshots |
| `onDocumentDeleted` | A document is removed | Snapshot of the deleted document |
| `onDocumentWritten` | A create, update, or delete happens | Change containing the available before/after snapshots |

A write that changes no document values does not create an update event. A Firestore trigger is based on document changes, not a particular field. Your handler can compare fields and return early when an unrelated field changed.

## 2. Match a document path

The trigger path identifies the document, not a collection query. A wildcard such as `{orderId}` matches one path segment and is available in `event.params.orderId`.

```js
const { onDocumentCreated } = require("firebase-functions/v2/firestore");

exports.logNewOrder = onDocumentCreated(
  { document: "orders/{orderId}", region: "us-central1" },
  async (event) => {
    const snapshot = event.data;
    if (!snapshot) return;

    const orderId = event.params.orderId;
    const order = snapshot.data();
    console.log("Created order", orderId, order.status);
  },
);
```

For nested documents, include every path segment, for example `users/{userId}/orders/{orderId}`. A wildcard does not automatically match arbitrary depth. Make sure the configured document path ends at a document position: Firestore collection and document path segments alternate.

## 3. Create derived data from a new document

When creating a derived record, use the event's document ID to choose a deterministic destination. This lets a retry overwrite the same derived document instead of creating duplicates.

```js
const { initializeApp } = require("firebase-admin/app");
const { getFirestore } = require("firebase-admin/firestore");
const { onDocumentCreated } = require("firebase-functions/v2/firestore");

initializeApp();
const db = getFirestore();

exports.createOrderSummary = onDocumentCreated(
  { document: "orders/{orderId}", region: "us-central1" },
  async (event) => {
    const order = event.data?.data();
    if (!order) return;

    const orderId = event.params.orderId;
    await db.doc(`orderSummaries/${orderId}`).set({
      orderId,
      status: order.status ?? "pending",
      totalCents: Number.isInteger(order.totalCents) ? order.totalCents : 0,
      updatedAt: new Date(),
    });
  },
);
```

This example writes a summary to a separate collection. It does not trust a client-generated summary, and writing a deterministic path makes a repeated handler invocation easier to tolerate. Real code should validate the original order fields and define what invalid records should do.

## 4. Compare before and after values on an update

An update handler can inspect both snapshots and only respond when a relevant field changes.

```js
const { onDocumentUpdated } = require("firebase-functions/v2/firestore");

exports.onOrderStatusChanged = onDocumentUpdated(
  { document: "orders/{orderId}", region: "us-central1" },
  async (event) => {
    const before = event.data.before.data();
    const after = event.data.after.data();

    if (!before || !after) return;
    if (before.status === after.status) return;

    console.log(
      `Order ${event.params.orderId}: ${before.status ?? "unset"} -> ${after.status ?? "unset"}`,
    );
    // Perform a status-specific action here.
  },
);
```

This reduces unnecessary work when a different field changes. A log-only example is safe to repeat; a payment or email side effect is not automatically safe to repeat and needs an idempotency strategy.

## 5. Avoid self-trigger loops

Suppose a trigger listens to `posts/{postId}` and writes `searchText` back to the same document. That write can trigger the same function again. If every invocation writes again, the function can loop and consume resources.

Safer patterns include:

- Store derived data in a separate document or collection.
- Compare before and after values and return when the source fields did not change.
- Write only when the derived value is actually different.
- Mark processor state with a carefully designed state transition.
- Make the handler idempotent, so retries do not repeat side effects.

Example of avoiding an unnecessary update:

```js
const desiredSearchText = `${after.title ?? ""} ${after.summary ?? ""}`.trim();
if (after.searchText === desiredSearchText) return;

await event.data.after.ref.update({ searchText: desiredSearchText });
```

This handler may receive a second event caused by its own `searchText` update, but on that invocation the value already matches and it returns without another write.

## 6. Events are not synchronous validation

The client write may succeed before a background function validates or transforms it. If the UI needs to know immediately whether a value is allowed, enforce it in Security Rules or use a callable/HTTP function that validates before writing. Do not assume a Firestore trigger can reject the original write after the fact.

Never use a trigger as the only protection against unauthorized client writes. Firestore Security Rules protect client access; Admin SDK code in a function bypasses those client rules and must itself enforce its intended logic.

## 7. Location, delivery, and observation

Place a Firestore trigger close to the database location. A cross-region function can add latency and transfer cost. Verify the actual deployed location in the console or with the Firebase CLI.

Background events can be delivered at least once, and event ordering is not guaranteed in every retry scenario. Make handlers idempotent and avoid assuming that each write causes exactly one invocation in a perfect sequence. Log event IDs and document paths for troubleshooting, but do not log secrets or unnecessary personal data.

Use the Functions emulator with the Firestore emulator to test creation, update, deletion, and any function-generated writes. Check that a function's own writes do not create an infinite loop.

## 8. Exercises with answers

### Exercise 1: Choose the trigger

You need to react only when a user's profile is first created. Which trigger is most specific?

**Answer:** `onDocumentCreated("users/{userId}", handler)`.

### Exercise 2: Find the wildcard value

For `teams/{teamId}/tasks/{taskId}`, where can the handler read the matched task ID?

**Answer:** `event.params.taskId`. The team ID is available as `event.params.teamId`.

### Exercise 3: Detect a status change

Which two values should you compare in an update handler to see whether a task's status changed?

**Answer:** Compare `event.data.before.data().status` with `event.data.after.data().status`.

### Exercise 4: Prevent a loop

A trigger writes `normalizedName` to the same document on every invocation. Why can it loop, and what is a simple guard?

**Answer:** Its own write changes the watched document and triggers another invocation. Compare the current `normalizedName` with the desired value and return if they already match, or write derived data to another document.

### Exercise 5: Can a trigger reject a write?

Can an `onDocumentCreated` function prevent a client document from existing before the client receives success?

**Answer:** No. It runs after the write. Use Security Rules or a synchronous server endpoint if the write must be rejected before it commits.

## 9. Coding challenge with solution

**Challenge:** When `tasks/{taskId}` is created, write `taskSummaries/{taskId}` with its title (or an empty string) and state (or `"new"`). Use the same path on retries.

**Solution:**

```js
const { initializeApp } = require("firebase-admin/app");
const { getFirestore } = require("firebase-admin/firestore");
const { onDocumentCreated } = require("firebase-functions/v2/firestore");

initializeApp();
const db = getFirestore();

exports.summarizeTask = onDocumentCreated(
  { document: "tasks/{taskId}", region: "us-central1" },
  async (event) => {
    const task = event.data?.data();
    if (!task) return;

    const taskId = event.params.taskId;
    await db.doc(`taskSummaries/${taskId}`).set({
      taskId,
      title: typeof task.title === "string" ? task.title : "",
      state: typeof task.state === "string" ? task.state : "new",
    });
  },
);
```

Test this using the emulators. Create the task twice through independent tests, confirm the deterministic summary path, and add a malformed task case. In a production version, validate allowed state values and consider whether the summary should be regenerated when the source task changes.

## Chapter checklist

- I can choose create, update, delete, or write triggers for a document path.
- I can read wildcard parameters and event snapshots.
- I know a background trigger runs after the original write.
- I guard against self-trigger loops and duplicate deliveries.
- I test handlers with Firestore and Functions emulators and deploy them near the database.

## References

- [Firestore events](https://firebase.google.com/docs/functions/firestore-events)
