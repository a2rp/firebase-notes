# Chapter 044: Firestore Performance, Scaling, and Cost Control

## What you will learn

Firestore scales for many workloads, but application design still affects latency, reliability, and cost. This chapter shows how to keep reads focused, avoid hot documents, plan indexes, measure actual usage, and create a simple cost-control routine without relying on a fixed price table.

## 1. Understand the main usage dimensions

Firestore usage can include:

- Documents read, written, and deleted.
- Index entries read for supported query types.
- Database and index storage.
- Network bandwidth.
- Additional features such as backups, PITR, clones, or TTL, depending on the database and current pricing.

The pricing model and rates depend on edition, location, project plan, and current product details. Check the live pricing calculator and billing view before estimating a production budget. A lesson or sample app should not hardcode old prices as permanent facts.

## 2. Reduce unnecessary reads

Read only what a screen needs:

- Filter on the server instead of downloading a collection and filtering in JavaScript.
- Select an appropriate page limit and paginate large results.
- Read a document by its known path when only one record is needed.
- Avoid repeatedly mounting and unmounting listeners for the same data.
- Use a count aggregation when you need a count rather than every document, while remembering aggregation work depends on the index entries scanned.

Example: a task screen should query the signed-in user's incomplete tasks and load a bounded page, not read every task from every user.

## 3. Limit listener scope

Listeners are useful when data changes live, but each listener creates ongoing work. Use a filtered query, detach the listener when the feature is inactive, and avoid listening to huge histories when a recent page is enough.

Test how the client behaves when the app reconnects. Billing for listener updates depends on documents returned and changes, with rules around reconnects and persistence; consult the current billing details for the selected SDK and configuration.

## 4. Control index fanout

Index fanout means a write has to update many index entries. Large arrays, maps, and indexes on fields the application never queries can add write latency and storage. Review automatic index settings and consider exemptions for fields that do not need indexing. Never exempt a field that a required query depends on.

Index behavior differs by edition. Standard relies on indexes for supported Core queries. Enterprise lets queries run without indexes, but scanning may be slower and indexes should be added for important query patterns. Measure the real workload.

## 5. Avoid hot spots

A hot spot occurs when too much traffic targets a narrow key range or the same document. Examples include:

- Every user incrementing one global counter document.
- Sequential document IDs receiving rapid writes.
- A single shared document updated for every chat message.
- A sequential timestamp index receiving a very high write rate.

Prefer generated, well-distributed IDs for high-rate independent records. Shard counters when appropriate. Store chat messages as separate documents and update shared metadata thoughtfully. Ramp traffic gradually for a new high-volume collection and load-test realistic patterns.

## 6. Keep documents and operations purposeful

Oversized documents can increase transfer time and create contention when many clients update the same record. Split independently changing or growing data into its own documents. Keep transaction and batch sizes manageable, and use bulk import tools for migration rather than serializing thousands of individual requests in a browser.

Use asynchronous calls and run independent reads concurrently when there is no dependency between them. For example, a profile read and a public configuration read can begin at the same time:

    const [profileSnapshot, configSnapshot] = await Promise.all([
      getDoc(profileRef),
      getDoc(configRef)
    ]);

Do not parallelize when the second operation depends on the first result.

## 7. Measure before optimizing

Use Firestore usage charts, Google Cloud billing reports, Cloud Monitoring, Query Explain, and Query Insights where available to identify the actual source of cost or latency. Distinguish:

- Too many documents returned.
- A listener receiving frequent changes.
- Index entries scanned by a query.
- Excessive writes to one document.
- Large documents or bandwidth.
- Index storage growth.

Do not guess based only on the number of lines in a code sample. Instrument important screens and test realistic data sizes.

## 8. Make a simple estimate

For a small task app, estimate monthly usage in categories:

    Reads = page loads + detail views + listener document updates
    Writes = task creation + task edits + completion updates
    Deletes = user cleanup + task deletion
    Storage = documents + indexes + metadata
    Network = request and response data transferred

Then estimate typical and peak users, average actions per user, and how often data changes. Use live location- and edition-specific pricing, include storage and network, and add headroom. Revisit assumptions after telemetry shows real behavior.

## 9. Add budget visibility

Set up billing reports and budget alerts for the cloud billing account. An alert informs an operator when spend crosses a threshold; it may not automatically stop every charge. Also create application-side controls:

- Bound query sizes.
- Rate-limit abusive actions in a trusted backend.
- Monitor unusual write volume.
- Restrict who can create expensive databases or recovery features.
- Review usage after releases and traffic campaigns.

## 10. Common beginner mistakes

- **Assuming scale means design does not matter.** Hot keys, large reads, and poor query shapes still hurt.
- **Fetching everything and filtering on the client.** Filter and paginate at the database.
- **Leaving a listener attached after navigation.** Unsubscribe when its UI is gone.
- **Indexing every unused field without review.** Index fanout can increase storage and write work.
- **Using one shared counter for heavy traffic.** A single document can become a hot spot.
- **Assuming budget alerts hard-stop usage.** Alerts are visibility tools; add operational controls.
- **Copying stale price values into documentation.** Use current pricing sources for estimates.
- **Optimizing without measurements.** Use usage metrics and query diagnostics first.

## Exercises with answers

### Exercise 1

What are four common Firestore usage dimensions that can affect cost?

**Answer:** Reads, writes, deletes, storage, index entry reads, and network bandwidth are common dimensions. Which apply and their rates depend on edition, location, and features.

### Exercise 2

Why can one global counter document become a scaling problem?

**Answer:** Many concurrent updates target the same document, causing contention and a hot spot. A sharded counter or other aggregation design may distribute the work.

### Exercise 3

What should you do before exempting a field from indexing?

**Answer:** Verify that no required query depends on its index, understand the selected edition's behavior, and test the affected query paths.

### Exercise 4

Why is a budget alert not a complete cost cap?

**Answer:** It notifies operators but does not necessarily stop services or charges. Application controls and operational response are still needed.

### Exercise 5

Which tools or data should guide performance optimization?

**Answer:** Usage charts, billing reports, monitoring, Query Explain, Query Insights, and realistic load tests can identify actual read, write, index, and latency problems.

## Coding challenge: improve an expensive feed

An app downloads every post, sorts them in the browser, and keeps a listener active on the full collection even after the user leaves the feed. Propose a better query and lifecycle, plus three metrics to review.

### Sample solution

    const q = query(
      collection(db, "posts"),
      where("published", "==", true),
      orderBy("createdAt", "desc"),
      limit(20)
    );

    const stop = onSnapshot(q, renderFirstPage, showError);
    // In component cleanup or when leaving the feed:
    stop();

Use cursor pagination for older posts rather than reading the full collection. Review returned document count, listener update frequency, and index/query scan behavior; also check storage and network usage if response sizes are large. Ensure Rules permit only intended public posts.

## Key takeaways

- Bound reads and listeners; paginate growing result sets.
- Indexing, document shape, and ID distribution influence performance.
- Avoid heavy writes to a single document or narrow key range.
- Use usage, billing, monitoring, and query diagnostics before optimizing.
- Use live pricing and alerts, then add operational controls because alerts do not automatically cap all spend.

## References

- [Firestore best practices](https://firebase.google.com/docs/firestore/best-practices)
