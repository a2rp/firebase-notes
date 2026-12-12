# Chapter 046: Firestore Data Migrations and Schema Evolution

## What you will learn

Firestore is schemaless, but applications still depend on document shapes. When fields change, old documents and old clients may continue to exist. This chapter explains safe, gradual schema evolution, backfills, idempotent migration scripts, and rollback planning.

## 1. Schemaless does not mean structure-free

Firestore does not require every document in a collection to have exactly the same fields. Your application code still expects certain fields and types. If version 1 stores `name` and version 2 expects `displayName`, old documents can cause errors until the app or data is migrated.

Document schema is a contract between stored data, client versions, backend code, Security Rules, indexes, and reports. Change that contract deliberately.

## 2. Prefer additive changes first

An additive change usually has lower risk:

1. Add the new field while keeping the old field.
2. Update code to read the new field and fall back to the old one.
3. Begin writing the new field for new or edited documents.
4. Backfill old documents in a controlled process.
5. Confirm all supported clients and services use the new field.
6. Remove the old field only after verifying it is no longer needed.

Example read fallback:

    const displayName = data.displayName ?? data.name ?? "New user";

This helps during transition, but maintain the fallback only as long as necessary so the code does not accumulate permanent compatibility branches.

## 3. Version documents when it helps

For complex documents, store a schema version:

    schemaVersion: 2

Application code can then migrate or interpret older versions. A version field does not migrate anything by itself; it tells the application which format it is reading. Use it when different formats need distinct handling, not as a ritual field on every simple document.

Example:

    function normalizeProfile(data) {
      if ((data.schemaVersion ?? 1) === 1) {
        return {
          displayName: data.name ?? "",
          theme: "light"
        };
      }
      return {
        displayName: data.displayName ?? "",
        theme: data.preferences?.theme ?? "light"
      };
    }

## 4. Design an idempotent migration

An idempotent migration can run more than once without corrupting data. It should:

- Detect whether a document needs migration.
- Skip documents already in the target format.
- Write deterministic values.
- Track progress safely.
- Log failures and allow retry.
- Avoid destructive deletes until validation is complete.

Pseudo-code for a profile backfill:

    for each profile document in a bounded page:
      if displayName already exists:
        skip
      else:
        set displayName from old name field
        set schemaVersion to 2

Do not implement a production-wide migration as a one-time browser page load. Use a trusted controlled backend or appropriate admin tooling with checkpointing and monitoring.

## 5. Backfill in bounded batches

For a large dataset:

1. Estimate the number and size of documents.
2. Test the transformation on a copy or small sample.
3. Process a bounded page or chunk at a time.
4. Record the last processed document or a durable checkpoint.
5. Retry transient failures without duplicating side effects.
6. Monitor write rate, errors, cost, and database latency.
7. Pause safely if the service or application is affected.

Respect current batch and request limits. If atomicity across every document is unnecessary, do not try to put an unbounded migration into one batch. Large migrations should use server-side tooling designed for throughput and resumability.

## 6. Dual-read and dual-write carefully

During a transition, an application may read both old and new fields or temporarily write both. This can keep old and new application versions compatible during rollout, but it increases complexity and may create inconsistent values if one write path is missed.

If dual-write is used:

- Centralize the write logic.
- Define which value is authoritative.
- Monitor mismatches.
- Include a clear removal date or completion condition.
- Ensure Rules allow only the intended fields and types.

For some migrations, a server-side backfill plus tolerant reads is safer than having every client write both versions.

## 7. Change indexes and rules with the data

A field rename or new query can require index changes. A new field may need validation in Rules. Update the deployment configuration and test the rollout order:

1. Deploy compatible rules and indexes.
2. Deploy application code that can handle old and new documents.
3. Backfill records.
4. Observe queries and errors.
5. Remove obsolete fields, rules, and indexes only after confirmation.

The safe order depends on whether new code or old clients are deployed first. Test with a mix of versions when old clients can remain active.

## 8. Rollback planning

Before a destructive migration, decide how to recover. Preserve the old field until the new format is validated. Keep a backup or export appropriate to the risk. Write a rollback script or a compensating transformation where possible. Test rollback against a copy.

A deployment rollback does not automatically reverse data writes. If new code changes stored data, restoring old application code may not be enough. Data and code rollback plans must be considered separately.

## 9. Example: rename `name` to `displayName`

Suggested rollout:

1. Update app reads to use `displayName` when present, otherwise `name`.
2. Update all new profile writes to set `displayName`.
3. Add a backfill to copy existing `name` values into `displayName`, without deleting `name`.
4. Track how many documents remain without `displayName`.
5. Verify all supported clients and backend jobs use the new field.
6. Remove `name` in a later migration only after review.

Never assume every client updates at the same instant. A mobile app version may remain in use for months.

## 10. Common beginner mistakes

- **Assuming schemaless means old documents update automatically.** Stored fields stay as they are until code changes them.
- **Renaming a field in code and immediately deleting the old one.** Older clients and records may still depend on it.
- **Running a huge migration in a client app.** Use trusted tooling with checkpoints and monitoring.
- **Using one batch for an unbounded dataset.** Process bounded chunks and respect service limits.
- **Writing a non-idempotent script.** Retrying after a failure may duplicate or corrupt data.
- **Rolling back code but not data.** Data transformations need their own recovery plan.
- **Forgetting Rules and indexes.** Security and query configuration may also depend on the changed schema.

## Exercises with answers

### Exercise 1

Why is adding a new field before removing an old field usually safer than an immediate rename?

**Answer:** Old records and older application versions may still use the old field. A gradual transition allows both versions to coexist while data is backfilled and clients are updated.

### Exercise 2

What does idempotent mean for a migration script?

**Answer:** It can be safely rerun without repeating harmful changes, usually by checking whether each document already has the target format.

### Exercise 3

Should an unbounded migration be written as one atomic client batch?

**Answer:** No. Use bounded, resumable server-side processing and respect current request limits.

### Exercise 4

If application code rolls back after a migration, are old database values automatically restored?

**Answer:** No. Code rollback does not reverse data writes. Plan data recovery or a compensating migration separately.

### Exercise 5

What else might need to change when introducing a field used in a new query?

**Answer:** Security Rules, indexes, client/backend code, and tests may all need updates.

## Coding/operations challenge: plan a safe field rename

The application changes `avatar` to `avatarPath`. Write a rollout plan that supports older clients and can be retried safely.

### Sample solution

    1. Deploy code that reads avatarPath first and falls back to avatar.
    2. Update new writes to write avatarPath; optionally dual-write temporarily.
    3. Run a checkpointed backfill that copies avatar to avatarPath only when
       avatarPath is missing.
    4. Make the script idempotent, log failures, and retry failed pages.
    5. Monitor missing-field count and old-client usage.
    6. Update rules, indexes, and tests for avatarPath.
    7. After supported clients and backend jobs no longer use avatar, remove the
       fallback and later clean up the old field with a separately reviewed job.
    8. Keep a recovery source and test rollback on a copy before production.

The storage object itself may also need migration if its path changes. Keep file movement and Firestore metadata updates coordinated, and do not delete the old object until the new path has been verified.

## Key takeaways

- Firestore is schemaless, but application code and Rules still rely on document contracts.
- Prefer gradual additive transitions and tolerate old records during rollout.
- Make migration scripts idempotent, bounded, monitored, and resumable.
- Update code, rules, indexes, and tests as part of the same plan.
- Data rollback requires its own recovery process; code rollback alone is insufficient.

## References

- [Firestore data model](https://firebase.google.com/docs/firestore/data-model)
