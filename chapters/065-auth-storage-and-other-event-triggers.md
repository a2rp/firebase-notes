# Chapter 065: Authentication, Storage, and Other Event Triggers

Some backend work begins outside your application code. A new Firebase Authentication account may need a profile document; an uploaded Storage object may need processing; a Realtime Database change may need a notification. Event triggers let Cloud Functions respond to these events without keeping a client open.

The examples use 2nd-gen Node.js triggers. Event-driven functions are asynchronous, may run more than once, and do not synchronously approve or reject the original operation.

## 1. Authentication account events

Firebase Authentication event triggers can run when a user account is created or deleted. Current 2nd-gen user lifecycle triggers are in Preview, so check their current support status and limitations before making them critical to a production workflow.

Example: create a minimal Firestore profile after account creation.

```js
const { initializeApp } = require("firebase-admin/app");
const { getFirestore, FieldValue } = require("firebase-admin/firestore");
const { onUserCreated } = require("firebase-functions/v2/identity");

initializeApp();
const db = getFirestore();

exports.createProfile = onUserCreated({ region: "us-central1" }, async (event) => {
  const user = event.data;
  if (!user?.uid) return;

  await db.doc(`profiles/${user.uid}`).set({
    displayName: user.displayName ?? "",
    createdAt: FieldValue.serverTimestamp(),
    accountState: "active",
  }, { merge: true });
});
```

The deterministic profile path `profiles/{uid}` makes the operation easier to retry safely. Avoid copying more personal fields than the product needs. This event may not fire for every possible authentication pattern, so understand the documented trigger conditions before treating it as a complete audit log.

An account deletion trigger can support cleanup, but be careful: bulk deletion through some Admin SDK operations does not emit one deletion event for every account. If account deletion must reliably remove data, build an explicit deletion workflow and verify each step rather than assuming a background event is the only mechanism.

## 2. Storage object events

Cloud Storage triggers can respond to an object being finalized (successfully created), metadata being updated, an object being deleted, or an object being archived in versioned buckets. A failed upload does not produce a finalized-object event.

Example: inspect the path and basic metadata for new images.

```js
const { onObjectFinalized } = require("firebase-functions/v2/storage");

exports.onImageUploaded = onObjectFinalized(
  { region: "us-central1" }, // Choose a supported region near the bucket.
  async (event) => {
    const object = event.data;
    const name = object.name ?? "";
    const contentType = object.contentType ?? "";

    if (!name.startsWith("incoming/")) return;
    if (!contentType.startsWith("image/")) return;

    console.log("New image object", name, object.size, contentType);
    // A production processor should inspect content and be retry-safe.
  },
);
```

Storage events may include object changes caused by overwrites or copies, not only a user's first upload. Use object name, bucket, generation, and metadata to decide whether the event is relevant. Do not trust file extensions or MIME metadata as proof that the file contents are safe.

### Avoid reacting to your own output

If a function reads `incoming/photo.png`, creates `processed/photo.webp`, and triggers on every finalized object, the new output can invoke the same function. Filter by an input prefix or metadata marker so the function ignores its own output. Keep the input and output paths predictable.

## 3. Realtime Database triggers

The Realtime Database has triggers for create, update, write, and delete events at a configured path. The event includes the changed path and the relevant before/after values. Because Realtime Database is one JSON tree, choose a narrow path so a large parent write does not cause more work than necessary.

Example outline for a new chat message (2nd-gen API):

```js
const { onValueCreated } = require("firebase-functions/v2/database");

exports.onNewMessage = onValueCreated(
  {
    ref: "/rooms/{roomId}/messages/{messageId}",
    region: "us-central1",
    instance: "your-database-instance",
  },
  async (event) => {
    const message = event.data.val();
    if (!message || typeof message.text !== "string") return;

    console.log("New message", event.params.roomId, event.params.messageId);
  },
);
```

Database instance identifiers and region settings are project-specific; replace the example with your configured Realtime Database instance and a compatible location. Check the exact trigger options for your installed SDK version.

## 4. Other Firebase and Google Cloud events

Functions can also connect to supported Authentication, Pub/Sub, Scheduler, and other event sources. Choose the trigger based on where the authoritative event occurs. For example, a scheduled report belongs in a scheduled function, not a client timer that runs only while a browser tab is open.

Before selecting a trigger, answer:

1. Which service emits the event?
2. Does the trigger receive enough information for the task?
3. Can the function run more than once or out of order?
4. What happens if processing fails halfway through?
5. Is there a supported local emulator for the workflow?

## 5. Security and trust boundaries

Admin SDK code in a function runs with server-side privileges and is not protected by the same client Security Rules. Carefully validate event data and grant the function's runtime identity only the permissions it needs. A client must not be able to invoke a privileged operation by changing an event field or metadata claim.

For untrusted file uploads, keep data private until validation finishes. For user-account events, use the UID delivered by the verified Authentication event; do not infer the identity from a client-provided profile field. For database events, validate expected types and values even if client rules also validate them.

## 6. Retries, idempotency, and side effects

Background event delivery can be at least once. A function may receive the same logical event again after a transient failure. Write functions so repeating them does not duplicate irreversible effects. A few examples:

- Create profile data at a deterministic UID path using merge semantics.
- Store a processed event ID before sending a one-time external action.
- Write thumbnails to a deterministic output path and compare source generation.
- Record a task state transition before marking work complete.

The detailed retry and idempotency patterns appear in a later chapter. Until then, never assume a trigger runs exactly once.

## 7. Local testing and deployment

Use the Local Emulator Suite for supported Authentication, Storage, Realtime Database, Firestore, and Functions interactions. Use a shared project ID when emulating cross-service behavior. Verify that the trigger runs only for the intended path and does not loop on its output.

Before production deployment, verify:

- Trigger path and service region.
- Runtime identity and IAM permissions.
- Secret handling for external services.
- Retry-safe behavior and structured logs.
- Expected invocation volume and associated costs.
- Cleanup and privacy requirements for deleted users or files.

## 8. Exercises with answers

### Exercise 1: Create profile path

Why is `profiles/{uid}` safer for a user profile trigger than generating a random profile document ID each time?

**Answer:** Repeated event delivery writes to the same known document instead of creating duplicates. The UID also provides a stable key for the account relationship.

### Exercise 2: Failed upload

Does a failed Cloud Storage upload produce an `onObjectFinalized` event?

**Answer:** No. Finalized events represent successfully created objects.

### Exercise 3: Trigger loop

A function processes every finalized object and writes another object into the same watched bucket. What should it do?

**Answer:** Filter by a dedicated input prefix, exclude the output prefix, or use reliable metadata to distinguish processed objects. Prefer separate input/output paths and make processing idempotent.

### Exercise 4: Bulk Auth deletion

Can your cleanup process assume every user deletion performed through a bulk Admin SDK call emits a separate deletion event?

**Answer:** No. Some bulk deletion operations do not fire an event for each user. Use an explicit, verified deletion workflow when cleanup must be reliable.

### Exercise 5: Trusting MIME metadata

An uploaded object's metadata says `image/png`. Does that prove its contents are a PNG?

**Answer:** No. Metadata can be supplied or spoofed. Inspect the bytes in trusted processing code when content safety matters.

## 8. Coding challenge with solution

**Challenge:** Write a Storage finalized trigger that logs only files under `incoming/` and returns for every other path. Handle a missing object name safely.

**Solution:**

```js
const { onObjectFinalized } = require("firebase-functions/v2/storage");

exports.logIncomingUpload = onObjectFinalized(
  { region: "us-central1" },
  async (event) => {
    const objectName = event.data.name;
    if (typeof objectName !== "string" || !objectName.startsWith("incoming/")) {
      return;
    }

    console.log("Incoming upload", objectName, event.data.size ?? "unknown size");
  },
);
```

Replace the example region with a supported location near the bucket. Test with one object under `incoming/` and another under `processed/`; only the first should reach the processing branch.

## Chapter checklist

- I know which lifecycle events Authentication and Storage triggers represent.
- I understand Realtime Database triggers operate on configured tree paths.
- I filter out my own function's output to avoid loops.
- I treat trigger events as retryable and validate their data.
- I plan explicit cleanup where event coverage is not guaranteed.

## References

- [Cloud Functions event triggers](https://firebase.google.com/docs/functions)
