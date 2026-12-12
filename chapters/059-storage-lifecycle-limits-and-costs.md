# Chapter 059: Storage Lifecycle, Limits, and Costs

Cloud Storage is often simple to start using, but uploaded objects do not disappear just because a user leaves a screen. They remain stored until your application or an administrator deletes them. A production design therefore needs a retention policy, realistic limits, and a way to notice usage before it becomes a surprise.

> **Billing note:** Current Firebase requirements say that Cloud Storage for Firebase requires the pay-as-you-go Blaze plan to get started and provision a default bucket. No-cost usage may still be available within applicable quotas, but a billing account is required. Check the current project plan and pricing before enabling the service; prices and quotas can change.

## 1. What contributes to storage cost?

The exact bill depends on the bucket type, location, usage, and current pricing. Common cost drivers include:

- **Stored data:** bytes kept in the bucket, including old versions or retained deleted objects where applicable.
- **Operations:** uploads, downloads, metadata reads, listings, and deletes can count as requests.
- **Network transfer:** data served out to users can have egress charges, depending on destination and product terms.
- **Location and storage class:** regional placement and storage class affect price and behavior.
- **Other services:** functions that process uploads, database records, logs, and backups can add costs of their own.

Deleting a database record does not delete its corresponding object, and deleting the object does not automatically remove a database record. Design the cleanup relationship explicitly.

## 2. Estimate before launch

Use a simple estimate to understand the main variables. It is not a quote and should not substitute for the current pricing calculator.

Suppose an app has 2,000 active users. Each uploads four 2 MiB images per month, keeps 30 days of uploads, and each image is downloaded an average of 3 times during that period.

**Stored bytes added monthly:**

```text
2,000 users × 4 files × 2 MiB = 16,000 MiB ≈ 15.6 GiB per month
```

If each file is retained for about one month, average stored data will approach 15.6 GiB after the first full month, before accounting for replacements, thumbnails, or deleted-object retention. Approximate monthly downloads:

```text
2,000 × 4 × 2 MiB × 3 = 48,000 MiB ≈ 46.9 GiB transferred
```

This estimate shows why downloads can exceed stored capacity. Replace the example values with measured data from your own users, then check current region-specific pricing and free allowances.

## 3. Set product limits at multiple layers

Choose limits that match the feature. For example, an avatar upload may permit 3 MiB, while a video product may need a different cap. Enforce the important limit in Storage Rules, and show the same limit in the client for a friendly message.

```text
match /users/{userId}/uploads/{fileId} {
  allow create: if request.auth != null
                && request.auth.uid == userId
                && request.resource.size <= 5 * 1024 * 1024
                && request.resource.contentType.matches('image/.*');
}
```

This checks object size and the claimed MIME type. It does not scan file bytes or validate business meaning. A client can lie about a MIME type; use trusted processing for higher-risk content. Also cap the number of uploads per user in your product logic, and consider quotas or rate limits in trusted server code. A Storage Rule is not a general per-user monthly quota calculator.

## 4. Plan object lifecycle

Write down what should happen to each kind of object:

| Object type | Example retention decision |
| --- | --- |
| Profile avatar | Keep the current version; delete replaced objects. |
| Temporary import | Delete after processing or after a short expiry window. |
| User attachment | Keep until the user deletes it or an account-retention policy applies. |
| Public generated thumbnail | Recreate when needed, or expire if unused. |
| Pending upload | Remove if processing never completes. |

Cloud Storage on Google Cloud supports Object Lifecycle Management rules such as deleting objects after a certain age. These rules run asynchronously; they are not precise timers. Changes can take time to take effect, and eligible objects may not be deleted immediately. Avoid lifecycle settings on a bucket managed by another Google service unless that service's guidance permits it. For Firebase projects, verify the supported bucket and administrative workflow before changing bucket-level lifecycle settings.

For application-specific cleanup, a scheduled trusted function can query expired records and delete matching objects. Make the operation safe to retry, log what was deleted, and handle the case where a database record or object is already missing. Do not rely on a client browser remaining open to perform cleanup.

## 5. Deletion, versions, and retention are different concepts

Deleting an object removes it from the normal path, but the underlying Cloud Storage configuration may include retention features such as soft delete or object versioning. Those features can preserve recoverable data and may affect storage charges. A retention rule can also prevent deletion until its retention period is satisfied.

Before promising “permanent deletion” to users, determine which retention, versioning, backup, or legal-hold features apply to the bucket and project. Your application should also remove linked database metadata and any derived thumbnails when policy allows. Keep a deletion audit where required, but avoid retaining personal data in logs unnecessarily.

## 6. Keep a usage dashboard and budget signals

For an early project, record these measurements at least weekly:

- Total bytes and object count in the bucket.
- Bytes uploaded and downloaded per day.
- Number of upload failures and unusually large uploads.
- Objects per user and the age of pending uploads.
- Costs by product and region in the cloud billing reports.

Set a billing budget and alerts. An alert reports spending; it is not necessarily a hard spending cap and may arrive after usage has occurred. A practical response plan names who checks the alert and what changes they can make: pause a feature, lower an upload cap, reduce generated image sizes, or shorten a temporary-file retention period.

## 7. Reduce waste without harming reliability

- Resize images on a trusted or carefully chosen client path before upload when original resolution is not needed.
- Avoid uploading duplicates; compute a stable content hash or use idempotency keys when appropriate.
- Store generated thumbnails only when repeated generation costs more than retaining them.
- Delete abandoned temporary objects and stale database records in a retry-safe cleanup task.
- Avoid serving large originals when a smaller derivative is enough.
- Choose a bucket location that makes sense for your users and other Firebase resources.
- Test retention settings on a non-production bucket with disposable test objects before applying them to real data.

## 8. Exercises with answers

### Exercise 1: Estimate monthly upload volume

800 users each upload 5 photos of 1.5 MiB per month. How much new data is uploaded per month?

**Answer:** `800 × 5 × 1.5 = 6,000 MiB`, about 5.86 GiB (using 1 GiB = 1,024 MiB). This is new upload volume, not necessarily the total bytes stored over time.

### Exercise 2: Uploads versus downloads

If those 4,000 photos each average 1.5 MiB and each is downloaded twice, estimate the data served before protocol overhead.

**Answer:** `4,000 × 1.5 MiB × 2 = 12,000 MiB`, about 11.72 GiB. This is why egress should be estimated separately from stored bytes.

### Exercise 3: Does deleting a Firestore document delete its image?

An app deletes a user's profile document. Is the avatar object deleted too?

**Answer:** No. Firestore and Cloud Storage are separate services. The app must explicitly delete the object or run a trusted cleanup workflow, and should handle partial failure between the two operations.

### Exercise 4: Is a budget alert a hard limit?

Your project sends a budget alert at 80%. Does that guarantee spending stops at 100%?

**Answer:** No. A budget alert notifies; it does not by itself turn off every service or cap usage. Monitor it and define operational actions. Confirm current billing controls for the project separately.

### Exercise 5: Is a lifecycle deletion exact to the second?

A temporary file should disappear exactly 24 hours after upload. Is a bucket lifecycle age rule a precise scheduler?

**Answer:** No. Lifecycle actions are asynchronous and can be delayed. If product behavior requires timely cleanup, use a trusted scheduled process and still design for retries and delays.

## 9. Coding challenge with solution

**Challenge:** A photo app creates an original image and a thumbnail for every upload. The original is 4 MiB and the thumbnail is 300 KiB. For 1,000 uploads, estimate the combined stored bytes (ignore metadata and unit rounding). Explain one way to reduce storage and one way to control stale data.

**Solution:**

```text
Originals: 1,000 × 4 MiB = 4,000 MiB
Thumbnails: 1,000 × 300 KiB = 300,000 KiB ≈ 293 MiB
Combined: about 4,293 MiB ≈ 4.19 GiB
```

Resize originals when product requirements allow, or avoid storing a derivative that can be regenerated cheaply. Add a trusted cleanup job for objects tied to expired records, and test it on a staging bucket before production. A database deletion alone is not storage cleanup.

## Chapter checklist

- I can distinguish stored bytes, operations, and data transfer.
- I know that current Cloud Storage for Firebase setup requires the Blaze plan, while no-cost usage may still apply under current quotas.
- I set upload limits in server-enforced rules as well as in the client interface.
- I planned how temporary, pending, replaced, and user-owned objects are deleted.
- I understand lifecycle actions are asynchronous and retention settings can affect deletion.
- I use budget alerts as signals and verify actual usage in billing reports.

## References

- [Cloud Storage usage and limits](https://firebase.google.com/docs/storage/usage-quotas-pricing)
