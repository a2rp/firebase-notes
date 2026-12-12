# Chapter 039: Firestore Batched Writes and Atomic Operations

## What you will learn

A batched write groups several known writes into one atomic operation. Either every write in the batch succeeds or none of them are applied. Use a batch when writes must stay together but do not depend on reading current document values first.

## 1. What atomic means

Suppose publishing a course requires setting the course to published and updating a public catalog entry. If only one of those writes succeeds, the application could show an inconsistent state. An atomic batch commits both writes together or commits neither.

Atomicity does not mean the batch can make a decision based on current data. If you must read current stock and only decrement it when stock is positive, use a transaction instead.

## 2. Create and commit a batch

Use the Web modular SDK's `writeBatch`:

    import { doc, serverTimestamp, writeBatch } from "firebase/firestore";
    import { db } from "./firebase.js";

    const batch = writeBatch(db);

    const courseRef = doc(db, "courses", "course-1");
    const activityRef = doc(db, "activity", "course-1-published");

    batch.update(courseRef, {
      published: true,
      publishedAt: serverTimestamp()
    });

    batch.set(activityRef, {
      type: "course-published",
      courseId: "course-1",
      createdAt: serverTimestamp()
    });

    await batch.commit();

The writes are queued locally on the batch object, then sent together by `commit()`. `update` requires an existing document. `set` creates or replaces the document unless merge options are used. Validate inputs and ensure the chosen write methods match the intended behavior.

## 3. Multiple writes across documents

A batch can include combinations of `set`, `update`, and `delete` operations:

    const batch = writeBatch(db);

    batch.set(doc(db, "users", userId), {
      displayName: "Jamie",
      active: true
    }, { merge: true });

    batch.set(doc(db, "welcomeMessages", welcomeId), {
      userId,
      createdAt: serverTimestamp()
    });

    batch.delete(doc(db, "invites", inviteId));

    await batch.commit();

If any write is rejected, the batch does not partially apply. The caller should catch the failure and show an appropriate message. Do not show success until the commit operation reports success.

## 4. Batch versus transaction

| Need | Use |
| --- | --- |
| Several known writes should succeed or fail together | Batched write |
| New value depends on a current value read from Firestore | Transaction |
| Need to verify available inventory before decrementing it | Transaction |
| Create several documents with values already decided | Batched write |
| Must work while the client is offline and no read-dependent decision is needed | A client batch can be queued for synchronization, subject to SDK/platform behavior |

The key question is: **Do I need to read current Firestore data to decide what to write?** If yes, use a transaction. If no, and the writes are known, a batch may be simpler.

## 5. Offline behavior

Client batched writes can be persisted while offline and sent when the device reconnects. The UI may see local changes before server confirmation. The promise returned by `commit()` does not resolve as a confirmed backend commit while offline. Show a pending state and handle rejection after synchronization if Rules or validation reject the writes.

Do not confuse offline queueing with an offline transaction. A batch cannot make a safe decision based on current server values that the device cannot read.

## 6. Rules and the final state of a batch

For client SDK operations, Security Rules evaluate writes. Rules can use `getAfter()` to inspect a document's state after the batch or transaction's writes have been applied, but before commit. This can help enforce that related documents are written together.

Conceptual example: a rule for a published course could require that the corresponding catalog document also exists in the post-batch state. Exact rules must match the app's schema and paths. Test them in the Emulator Suite. Rules have limits on document lookups across a multi-document operation, so avoid designs that require excessive lookups.

Server SDKs bypass Firestore Security Rules and authenticate through Google Cloud credentials. A backend using a batch must validate authorization and data itself, and IAM must restrict which server identities can write.

## 7. Keep batches small and purposeful

Batches have request and operation limits, and large writes can require many index updates. Check the current limits for the API and database mode you use. Do not put an unbounded import into one batch.

For bulk data migration or large imports, prefer an appropriate server-side bulk writer or controlled parallel writes rather than sending many small serialized requests from a browser. Make the operation resumable and observable, and avoid accidentally reprocessing data in a destructive way.

## 8. Example: complete a checkout record set

If the app has already validated values in a trusted backend and needs to create a known order plus its initial audit record, it can write both together:

    const orderRef = doc(db, "orders", orderId);
    const auditRef = doc(db, "orderEvents", eventId);
    const batch = writeBatch(db);

    batch.set(orderRef, {
      customerId,
      status: "created",
      totalCents,
      createdAt: serverTimestamp()
    });

    batch.set(auditRef, {
      orderId,
      action: "created",
      createdAt: serverTimestamp()
    });

    await batch.commit();

This writes the records atomically, but it is not by itself a payment integration. Payment confirmation must come from a trusted payment workflow, not a browser assertion.

## 9. Common beginner mistakes

- **Using a batch for a read-dependent decision.** Use a transaction when the values depend on current Firestore data.
- **Assuming batches perform reads.** A batch only collects writes.
- **Showing success before `commit()` finishes.** Wait for the commit result and handle errors.
- **Treating local offline changes as server-confirmed.** Display a pending state.
- **Putting too much data into one batch.** Respect current limits and use a bulk workflow for large imports.
- **Assuming Security Rules are applied to Admin SDK writes.** Server libraries bypass Rules; use IAM and server-side validation.
- **Assuming an atomic batch provides business-level correctness automatically.** Rules and trusted logic still need to validate the write set.

## Exercises with answers

### Exercise 1

You need to create three known documents with predetermined values and ensure they are all written together. Which operation fits?

**Answer:** A batched write, because the values are known and no read-dependent decision is required.

### Exercise 2

Should you use a batch to decrement a stock field only when the current stock is greater than zero?

**Answer:** No. That decision depends on current data, so use a transaction that reads stock and conditionally writes the new value.

### Exercise 3

If the third write in a batch is denied by Rules, what happens to the first two writes?

**Answer:** The batch is atomic, so none of the writes are applied.

### Exercise 4

Does a client batch commit immediately to the server while the device is offline?

**Answer:** No. The SDK can queue the batch locally, but server confirmation waits until reconnection and successful processing.

### Exercise 5

Do Firestore Security Rules validate writes performed by the Admin SDK?

**Answer:** No. Server SDKs bypass Firestore Security Rules. The backend must validate input and authorization, and IAM should limit access.

## Coding challenge: archive a project atomically

Write a batch that marks an existing project as archived and creates an audit record containing the actor ID and timestamp. Explain what must be validated before allowing this operation.

### Sample solution

    async function archiveProject(projectId, actorId, eventId) {
      if (!projectId || !actorId || !eventId) {
        throw new Error("Project, actor, and event IDs are required.");
      }

      const batch = writeBatch(db);
      const projectRef = doc(db, "projects", projectId);
      const eventRef = doc(db, "projectEvents", eventId);

      batch.update(projectRef, {
        archived: true,
        archivedAt: serverTimestamp()
      });
      batch.set(eventRef, {
        projectId,
        actorId,
        action: "archived",
        createdAt: serverTimestamp()
      });

      await batch.commit();
    }

The operation must verify that the actor is allowed to archive this project, that the audit data cannot be forged, and that the event ID does not overwrite an unrelated event. Client Security Rules can enforce applicable client conditions; sensitive administrative actions should run through a trusted backend with its own authorization checks.

## Key takeaways

- A batch applies multiple known writes atomically.
- Use a transaction when the write values depend on current reads.
- Client batches may queue offline, but the server has not confirmed them until the commit completes.
- Security Rules can validate the post-write state with `getAfter()` for client requests.
- Server SDK writes need backend authorization and IAM because they bypass Security Rules.

## References

- [Firestore batched writes](https://firebase.google.com/docs/firestore/manage-data/transactions)
