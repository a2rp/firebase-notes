# Chapter 053: Migrate Between Realtime Database and Firestore

## What you will learn

Realtime Database and Cloud Firestore have different data models, query behavior, rules, and offline characteristics. This chapter gives a safe migration process for moving data between them, including mapping, validation, dual-write risks, cutover, and rollback.

## 1. Migration is a model change

Realtime Database stores a JSON tree. Firestore stores documents in collections and subcollections. Moving JSON values into Firestore is not only a file conversion: you must decide document boundaries, IDs, query shapes, permissions, and how nested children should be represented.

The reverse is also true. Moving Firestore documents into RTDB requires designing paths in a tree and handling read fan-out and duplicated lookup paths.

## 2. Start with an inventory

Before writing scripts, document:

- Source and destination projects, databases, and locations.
- Every path or collection group that must move.
- Record counts and approximate data size.
- Fields that are duplicated, private, or no longer used.
- Queries and listeners the application currently depends on.
- Security Rules and server IAM requirements.
- Downtime tolerance and acceptable write-loss window.
- How you will validate data and roll back.

Do not copy production credentials into the migration script or source repository. Use a trusted environment and short-lived/managed credentials where possible.

## 3. Map RTDB paths into Firestore documents

Suppose RTDB contains:

    users/{uid}/profile
    users/{uid}/settings
    userTasks/{uid}/{taskId}

A Firestore design might be:

    users/{uid}
      displayName: ...
      settings: { ... }

    users/{uid}/tasks/{taskId}
      title: ...
      done: ...

The exact design depends on whether tasks are always read by one user or need cross-user queries. If an admin dashboard must query tasks by team, a top-level collection with an owner/team field could fit better.

Don't blindly turn every RTDB object into a nested object in Firestore. Growing children should often become subcollections or separate documents.

## 4. Map Firestore into an RTDB tree

Suppose Firestore stores:

    rooms/{roomId}
    rooms/{roomId}/messages/{messageId}

An RTDB model might separate summaries and messages:

    rooms/{roomId}
      title: ...
      lastMessage: ...

    messages/{roomId}/{messageId}
      senderId: ...
      text: ...

Keep the RTDB paths shallow enough that a room-list read does not download every message. If several screens need the same data in different shapes, decide which path is authoritative and how derived copies will be updated.

## 5. Build an idempotent migration tool

A safe migration script should:

- Read a bounded page or chunk at a time.
- Transform records deterministically.
- Preserve stable IDs when possible.
- Skip a record already migrated or safely overwrite it with identical output.
- Record progress and per-record failures.
- Be restartable after interruption.
- Avoid deleting source data until verification and rollback windows expire.

Example pseudocode:

    for each source page:
      for each record:
        destinationRecord = transform(sourceRecord)
        validate(destinationRecord)
        write destinationRecord with stable ID
        record checkpoint and outcome

Use Admin/server SDKs in a trusted environment for bulk migration, and understand that those SDKs bypass Firestore Security Rules. The script must validate data and use an identity with only the necessary IAM permissions.

## 6. Preserve identity and timestamps carefully

Keep stable user IDs and document IDs where possible so references remain meaningful. Validate key formats for the destination; RTDB keys have reserved characters, while Firestore paths use slash-separated segments.

Normalize timestamps to a deliberate representation. A number in RTDB might be milliseconds since epoch, while a Firestore SDK may use a timestamp type. Convert explicitly and test boundary values, nulls, and time zones. Do not interpret a timestamp field based only on its name.

## 7. Rebuild security separately

RTDB and Firestore Rules are different languages and semantics. A path rule does not translate mechanically into a Firestore document rule. Rebuild the policy from requirements:

- Who can read this record?
- Who can create it?
- Who may change ownership or administrative fields?
- Which fields and types are accepted?
- Which queries should be permitted?
- Which operations are done by trusted backend code?

Test allowed and denied cases using the destination emulator before moving traffic. Protect server migration credentials with IAM and never leave a broad temporary rule deployed.

## 8. Choose a migration strategy

### Stop writes and migrate

For a small app with acceptable downtime:

1. Put the app in maintenance/read-only mode.
2. Export or read the source data.
3. Transform and import to the destination.
4. Validate counts and sample records.
5. Deploy the new app and rules.
6. Re-enable writes.

This is simple but creates downtime.

### Backfill, then cut over

For lower downtime:

1. Deploy code that can read the source and prepare destination writes.
2. Backfill historical records while the source remains active.
3. Track changed records and reconcile them.
4. Briefly pause writes or use a reliable change-capture mechanism.
5. Apply the final changes to the destination.
6. Switch reads and writes to the destination.
7. Monitor and keep a rollback window.

Dual-writing to two databases can fail partially: one write may succeed while the other fails. If dual-write is required, record outcomes and add reconciliation; do not assume both services commit atomically together.

## 9. Validate before cutover

Useful checks include:

- Source and destination record counts by path/collection.
- Required fields and type distributions.
- A sample of transformed records compared field by field.
- Reference integrity for user, room, and parent IDs.
- Query results for key application screens.
- Security tests for owner, member, and unauthorized identities.
- Index readiness and listener behavior.
- Application error rates and network usage in staging.

Counts alone do not prove correctness. A destination can have the same number of records with wrong IDs or missing fields.

## 10. Rollback and source retention

Keep the source database unchanged and read-only during the rollback window when feasible. Define which database is authoritative after cutover. If writes have occurred in the destination, switching back to the old source can lose those writes unless they are reconciled.

Before migration, test how you would restore both code and data. Do not delete the source until product owners approve the migration and the recovery plan is proven.

## 11. Common beginner mistakes

- **Treating a JSON export as a finished schema.** Design documents and paths for destination queries.
- **Copying nested data without considering read size.** Growing children may need separate records.
- **Running an unbounded, non-resumable script.** Use checkpoints and idempotent chunks.
- **Assuming Rules transfer between products.** Rebuild and test destination security independently.
- **Assuming dual writes are atomic across services.** They can partially fail and need reconciliation.
- **Deleting the source immediately after import.** Keep a tested rollback period.
- **Checking only record counts.** Validate field values, relationships, rules, and app queries too.
- **Using client code with privileged credentials.** Run migrations in a trusted server environment.

## Exercises with answers

### Exercise 1

Why is migrating an RTDB JSON tree to Firestore not just copying a JSON file?

**Answer:** Firestore requires collection/document paths and the design must account for document boundaries, queries, permissions, IDs, and growing child data.

### Exercise 2

Why should a migration be idempotent and checkpointed?

**Answer:** It can resume after interruption and retry failed chunks without duplicating or corrupting completed records.

### Exercise 3

Are writes to RTDB and Firestore atomic when a client writes to both?

**Answer:** No. One write can succeed while the other fails. Track outcomes and reconcile.

### Exercise 4

Can RTDB Security Rules be copied directly into Firestore Rules?

**Answer:** No. They have different languages, data models, and semantics. Rebuild policies from requirements and test them.

### Exercise 5

Why might switching back to the source after destination writes lose data?

**Answer:** The source may not contain writes made after cutover. Reconcile those changes or define a forward recovery plan before rollback.

## Coding/operations challenge: migrate user tasks

Plan a migration from `/userTasks/{uid}/{taskId}` in RTDB to `users/{uid}/tasks/{taskId}` in Firestore. Include transformation, validation, security, progress tracking, cutover, and rollback.

### Sample solution

    1. Inventory users, task counts, required fields, and existing readers/writers.
    2. Map each RTDB child key to a stable Firestore task document ID.
    3. Normalize done to boolean and createdAt to an explicit Firestore timestamp.
    4. Validate required title and ownership; reject or report malformed rows.
    5. Backfill in bounded pages with a checkpoint per user/task key.
    6. Make writes idempotent and log failures for retry.
    7. Write/test Firestore Rules for UID ownership and task field validation.
    8. Compare counts, sample documents, queries, and rule tests in staging.
    9. Pause old writes briefly, reconcile final changes, then switch app traffic.
   10. Keep RTDB read-only during the rollback window and reconcile any new
       Firestore writes before switching back.

## Key takeaways

- A migration changes the data model and security design, not only the storage service.
- Map paths around destination queries and keep growing data manageable.
- Use trusted tooling, stable IDs, explicit conversion, idempotency, and checkpoints.
- Rebuild and test Rules separately for the destination product.
- Reconcile dual writes and preserve a realistic rollback path.

## References

- [Choose between Firestore and Realtime Database](https://firebase.google.com/docs/database/rtdb-vs-firestore)
