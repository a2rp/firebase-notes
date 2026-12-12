# Chapter 106: Privacy, Consent, Data Deletion, and Compliance

## What you will learn

Firebase applications may store user content across Authentication, Firestore, Realtime Database, Storage, Analytics, Crashlytics, and external services. This chapter explains how to map that data, respect user choices, implement export/deletion workflows, and verify completion.

## 1. Make a data inventory

For each data field, record its purpose, source, destination, sensitivity, access roles, retention period, and deletion method. Include copies in logs, analytics exports, backups, email systems, and third-party APIs.

Example:

| Data | Service | Purpose | Retention/deletion |
| --- | --- | --- | --- |
| Profile name | Firestore | Display account | Delete on account deletion |
| Avatar image | Storage | Profile display | Delete owned object and variants |
| Purchase event | Analytics | Product measurement | Follow property/deletion policy |
| Crash breadcrumb | Crashlytics | Diagnose stability | Avoid personal values; remove identifiers as needed |

Data maps reveal where a simple account deletion is insufficient.

## 2. Consent and purpose limitation

Explain data uses in clear language. Collect only what the feature needs and apply privacy choices before optional collection begins. Keep separate choices for different purposes when appropriate, and make settings available later.

Do not assume consent for Analytics also covers marketing messages, AI processing, or public profile visibility. Each feature needs an understandable purpose and a matching technical control.

## 3. Export user data carefully

An export workflow should authenticate the requester, gather only the requester's data, use a private temporary download location, and expire or delete the export after a short period. Never let a request body select an arbitrary UID.

Firebase provides examples/tools for exporting data organized under a user ID across selected Realtime Database, Firestore, and Storage paths. More complex data models may require custom export logic. Protect exported files with Storage Rules and verify that overlapping broad rules do not expose them.

## 4. Deletion is a workflow

Deleting an Authentication account does not automatically remove all data from every Firebase product and external copy. Build a deletion workflow that covers:

1. prevent new collection or writes from the account;
2. delete or anonymize Firestore and Realtime Database records;
3. remove Storage objects, thumbnails, and generated copies;
4. remove FCM installation associations and app preferences;
5. submit Analytics user-deletion requests through its supported mechanism when required;
6. remove or expire exported BigQuery and third-party copies according to policy;
7. record completion and retry failures safely.

Make the workflow idempotent so repeating it does not restore deleted data or fail due to already-missing records. Keep only the minimum audit evidence necessary.

## 5. Complex ownership relationships

Data may be nested under another user's ID, shared in groups, or copied into materialized views. A deletion job that searches only users/{uid} can miss shared references or derived records. Maintain a relationship map or deletion index and decide how shared content is handled: transfer ownership, remove the deleted user's attribution, or delete the whole object according to the product policy.

## 6. Consent state and technical controls

Store user privacy preferences with suitable access controls. Apply them to SDK collection, personalized advertising signals, push categories, optional diagnostics, and AI features as relevant. On app startup, load the saved state before re-enabling optional collection.

When a user changes a choice, update the local SDK setting and server-side preference, and reflect success or error clearly. A consent UI without a backend/SDK control does not stop data collection.

## 7. Test privacy workflows

Test with synthetic accounts:

- export returns only the requesting user's data;
- another user cannot download the export;
- deletion removes records from every mapped service;
- retries finish partially failed deletion;
- Storage rules prevent public access to exports;
- collection stops after opt-out;
- shared records follow the documented policy.

Keep a completion checklist and alert on stuck deletion jobs. Do not log exported content while diagnosing failures.

## 8. Common mistakes

- Assuming Auth account deletion erases every product's data.
- Deleting only the top-level user document while leaving subcollections/files.
- Accepting a caller-supplied UID for export or deletion.
- Leaving user data in Analytics exports or external systems unreviewed.
- Providing a public download URL for a data export.
- Failing to apply consent before SDK collection starts.
- Forgetting derived content, backups, logs, and shared records.
- Treating a legal checklist as a substitute for product-specific review.

## 9. Exercises with answers

### Exercise 1

An account is deleted, but its profile photos remain in Cloud Storage. Is the deletion workflow complete?

**Answer:** No. The workflow must include Storage objects and any generated thumbnails or copies.

### Exercise 2

Should an export function accept an arbitrary UID in the request body?

**Answer:** No. Derive the requester from verified authentication and export only that user's authorized data.

### Exercise 3

Why should a deletion job be idempotent?

**Answer:** Jobs can retry after partial failures. Repeating deletion should safely continue without recreating data or causing harmful side effects.

### Exercise 4

Does turning off Analytics collection remove historical Analytics data automatically?

**Answer:** No. Stopping future collection and deleting previously collected/exported data are separate operations.

### Exercise 5

What must happen before an optional Analytics SDK is enabled on a returning app launch?

**Answer:** Load and apply the user's saved consent/collection choice first, so the app does not collect contrary to that choice.

## 10. Solved coding challenge: account deletion coordinator

**Challenge:** Design an account deletion coordinator for a user with profile records, uploaded files, analytics events, and push registrations.

**Solution outline:**

    authenticate request and require recent sign-in if the provider requires it
    create a server-side deletion job keyed by verified UID
    disable account access and future optional collection
    delete database records and Storage objects from an explicit data map
    remove push installation links and scheduled work
    submit Analytics deletion request where required
    retry transient service failures with bounded backoff
    mark complete only when every required destination reports success
    expose job status without revealing deleted user content

Write tests for each destination and for a partial failure/retry. Keep a minimal audit record that proves the request was processed without retaining the deleted content.

## Chapter checklist

- [ ] I maintain a data map including exports, logs, and third-party services.
- [ ] I apply consent choices before optional SDK collection starts.
- [ ] I export only data belonging to the authenticated requester.
- [ ] I delete or anonymize data across all mapped services and copies.
- [ ] I test idempotent deletion, retries, and private export access.

## References

- [Firebase privacy and security](https://firebase.google.com/support/privacy)
