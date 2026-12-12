# Chapter 043: Firestore Import, Export, Backups, and Recovery

## What you will learn

Data recovery is part of database design. This chapter distinguishes managed exports, scheduled backups, and point-in-time recovery (PITR), explains common prerequisites, and shows how to plan a restore without experimenting on production data.

## 1. A backup plan is more than an export command

Before choosing a recovery method, ask:

- What kind of failure are you protecting against: accidental deletion, bad application writes, or project-level disruption?
- How much data could you lose and still meet the business requirement?
- How quickly must service be restored?
- Who is allowed to create, read, and restore recovery data?
- Has a restore actually been tested?

An export, a scheduled backup, and PITR solve related but different problems. Choose based on recovery objectives, not just on the easiest command.

## 2. Managed export and import

A managed export copies Firestore documents to Cloud Storage. It can be useful for transferring data, keeping an export artifact, or importing data later. A managed export is not exactly a point-in-time snapshot at the instant the operation starts; changes made while it runs may be represented in the output. If you need point-in-time recovery, use a feature designed for that purpose.

The managed import/export service has prerequisites that can affect cost and permissions. Firebase projects may need the Blaze plan, a suitable Cloud Storage bucket, billing enabled, and the required IAM permissions for the operator and Firestore service agent. Confirm current requirements for your project before starting an operation.

Example export of a database:

    gcloud config set project YOUR_PROJECT_ID
    gcloud firestore export gs://YOUR_BUCKET/exports/run-001 --database='(default)'

Example import from an export prefix:

    gcloud firestore import gs://YOUR_BUCKET/exports/run-001/ --database='(default)'

Replace placeholders with actual project resources. Verify the selected project, database ID, destination bucket, and operation status before running commands. Import can overwrite existing document values when IDs match; use a separate database for restore validation where practical.

## 3. Export a specific collection group

You can export selected collection groups with a collection ID option. A collection group includes collections and subcollections whose collection ID matches, but exporting one parent collection does not automatically imply every differently named nested collection is included.

Example shape:

    gcloud firestore export gs://YOUR_BUCKET/exports/tasks --collection-ids=tasks --database='(default)'

Plan which collection groups are required. If your data model has nested collections with different collection IDs, include each required group explicitly and test the import.

## 4. Scheduled backups

Firestore scheduled backups can create daily or weekly database backups with a configurable retention period. A backup is a consistent database copy from a point in time and includes data and index configuration. It resides in the same location as the source database. Backup contents and exclusions matter: for example, database TTL policies are not included in the backup, so record and recreate relevant settings separately.

Backups are useful for recovery from accidental deletion or application-level data corruption. A restore creates a new database; this gives you an opportunity to inspect the restored data before switching application traffic. Confirm supported editions, database locations, retention, permissions, and current billing details before enabling schedules.

Do not assume deleting the source database also deletes its backups. Track retention and cleanup according to your data policy.

## 5. Point-in-time recovery

PITR retains historical database states so an administrator can recover data to a supported point in the past. It can help when incorrect application code writes or deletes data and the team needs a state from before the mistake. The available recovery window and enabling process depend on current product configuration; verify them for the target database.

PITR is not a substitute for understanding backups, retention, access control, or project-level disaster recovery. Practice selecting the correct recovery time and exporting or cloning recovered data into a safe destination before using it to replace live application data.

## 6. Restore without making the incident worse

Use a controlled recovery checklist:

1. Stop or correct the faulty writer so it does not keep corrupting data.
2. Identify affected paths and the last known good time.
3. Choose a backup, PITR point, or export appropriate to the incident.
4. Restore into a new database or isolated project when supported.
5. Compare records and validate application behavior with read-only checks.
6. Decide whether to restore the whole database or recover selected data.
7. Plan the application cutover and any writes that occurred after the recovery point.
8. Document the incident and preserve evidence needed for audit.

Restoring a full database to an earlier point can remove legitimate later changes. A selective repair may be safer, but requires a careful comparison and tested migration. Get the right operational approval for production recovery actions.

## 7. Secure recovery data

Exports and backups contain real application records. Restrict Cloud Storage access, use least-privilege IAM, protect administrator accounts, and follow retention and deletion rules. Avoid placing exports in publicly readable buckets or downloading production user data to personal devices.

Recovery credentials should not be committed to source control. Store operational instructions in a controlled runbook without embedding private keys or reusable tokens.

## 8. Restore drills

A recovery plan that has never been tested may fail when needed. Periodically run a restore drill using a non-production environment:

- Can the right person find the backup or export?
- Are required IAM roles and destination storage available?
- Does the restore complete within the target time?
- Can the app connect to the restored database for validation?
- Are indexes and essential settings present or recreated?
- Does the team know how to switch traffic and roll back?

Record the result, gaps, and elapsed time. The purpose is to reveal problems before a real incident.

## 9. Common beginner mistakes

- **Calling every export a backup.** An export and a scheduled backup have different consistency and recovery properties.
- **Assuming export captures a perfect start-time snapshot.** Managed exports may include changes made while the operation runs.
- **Ignoring required billing, bucket, or IAM setup.** Confirm current prerequisites first.
- **Importing into production as a test.** Validate restoration in a separate database or environment.
- **Assuming every subcollection is included in a collection-group export.** Identify and include all necessary collection groups.
- **Restoring without stopping the faulty writer.** New bad writes can continue during recovery.
- **Never testing restore procedures.** Run drills and measure actual recovery time.
- **Leaving recovery artifacts broadly accessible.** Backups often contain sensitive user data.

## Exercises with answers

### Exercise 1

What is a managed Firestore export useful for?

**Answer:** Copying data to Cloud Storage for later import, transfer, or processing. It is not necessarily a point-in-time snapshot at the moment the export starts.

### Exercise 2

Should a restore drill overwrite the live production database?

**Answer:** No. Practice in an isolated project or database and validate the restored data before considering production cutover.

### Exercise 3

Why is stopping a faulty writer an early recovery step?

**Answer:** If the bug continues writing, the restored or repaired data can become corrupted again.

### Exercise 4

What additional access control is needed for exports in Cloud Storage?

**Answer:** Least-privilege IAM for operators and service identities, protected bucket access, and appropriate retention and deletion controls.

### Exercise 5

Why might restoring the entire database to an earlier time be harmful?

**Answer:** It can discard legitimate writes made after that recovery point. Compare the affected data and plan whether a full restore or selective repair is safer.

## Coding/operations challenge: write a recovery runbook

Create a short recovery plan for a bug that accidentally deletes notes. Include containment, choosing a recovery source, safe restore destination, validation, cutover, and security.

### Sample solution

    1. Disable or roll back the code path deleting notes.
    2. Identify affected users, paths, and the approximate deletion time.
    3. Select a backup or PITR point from before the deletes.
    4. Restore to a separate database or export to an isolated destination.
    5. Validate note counts, sample documents, ownership fields, and indexes.
    6. Decide whether to copy only missing notes or move the app to the restored DB.
    7. Reconcile legitimate edits made after the recovery point.
    8. Restrict access to backup/export data and record the recovery actions.
    9. Monitor the repaired service and run a post-incident review.

The exact commands and approvals depend on the database, organization, and incident plan. Practice the steps before relying on them.

## Key takeaways

- Managed exports, scheduled backups, and PITR have different recovery properties.
- Export/import needs correct billing, Cloud Storage, and IAM configuration.
- Restore to an isolated destination and validate before production cutover.
- Stop faulty writes before recovery and consider later legitimate changes.
- Protect backup artifacts and rehearse recovery procedures.

## References

- [Firestore import and export](https://firebase.google.com/docs/firestore/manage-data/export-import)
