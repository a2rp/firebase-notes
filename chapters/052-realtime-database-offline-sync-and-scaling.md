# Chapter 052: Realtime Database Offline Sync and Scaling

## What you will learn

Realtime Database clients can continue to respond during network interruptions, and native SDKs can persist cached data to disk. Scaling still requires careful path design, bounded listeners, connection planning, and monitoring. This chapter compares platform behavior and gives a practical checklist.

## 1. Local state updates before the server confirms

Realtime Database client writes update the local client view first. Local listeners can observe the change immediately, and the SDK attempts to synchronize it with the server. If the network is unavailable, the write may remain pending until connectivity returns.

This keeps interfaces responsive, but the app should distinguish:

- A value displayed from local state.
- A write waiting to sync.
- A write accepted by the server.
- A write rejected by Security Rules or another server error.

Avoid telling a user that a critical operation is final until it is confirmed. For payments, inventory, or irreversible actions, require a trusted server decision.

## 2. Web offline behavior

The Realtime Database Web SDK maintains local in-memory state for the active session, but it does not persist RTDB data offline across page sessions by default. If a user closes the page before a pending write reaches the server, do not promise that the write will survive.

For browser apps, explain when an action is pending and consider using a separate application-level local queue if the product needs durable offline drafts. Such a queue needs its own conflict, retry, privacy, and reconciliation design.

## 3. Mobile disk persistence

Realtime Database Android and Apple SDKs support disk persistence so cached data and queued writes can remain available across app restarts when configured. Platform defaults and setup differ; check the current SDK behavior for the app's version.

Android example configuration (configure early during app startup):

    FirebaseDatabase.getInstance().setPersistenceEnabled(true)

Persistence can retain private data on a device. Consider device sharing, sign-out behavior, local storage protections, and whether the app should clear or scope cached data when accounts change.

## 4. Offline reads are based on local data

Offline queries and listeners can only return what the client has cached or persisted. A missing offline result does not prove that the server has no record. Show an offline indicator and distinguish a cache miss from a server-confirmed empty result when the distinction matters.

Offline writes may be rejected later by Security Rules or application logic. The UI needs an error or reconciliation path after reconnecting.

## 5. Bound listeners and narrow paths

RTDB listeners send updates for the data at the referenced path. A listener at a broad parent can repeatedly transfer large subtrees. To reduce downloads:

- Listen at the smallest path that supports the screen.
- Use query limits for histories and lists.
- Detach listeners when a screen is no longer visible.
- Keep list metadata separate from full records.
- Avoid duplicating large objects into high-fanout paths.

Example: the home screen can listen to `/userRooms/{uid}` and small room summaries; it does not need to listen to `/messages` for every room.

## 6. Connections and fan-out

A simultaneous connection is typically one device, browser tab, or server app connected to RTDB. The number of active connections differs from total registered users. Multiple open tabs increase connections. Realtime updates can fan out to many listeners, so a small write can cause a large amount of outgoing traffic if many clients watch a broad path.

Check current product limits for your plan and database. Limits and pricing can change. Use the Firebase Console Usage tab and Cloud Monitoring rather than relying on remembered quota numbers.

## 7. Write throughput and sharding

Each RTDB instance has write-rate and bandwidth limits. If one database nears its operational limit, first inspect the actual workload:

- Are clients writing the same large parent repeatedly?
- Can multi-location updates replace multiple sequential operations?
- Are too many clients listening to broad paths?
- Are duplicate values creating unnecessary fan-out writes?
- Could some workloads move to Firestore or another service?

For workloads beyond a single database's limits, multiple database instances can partition users or workload areas. This is sharding: the application decides which database owns each record. It adds routing, operations, and cross-database consistency complexity, so use it only after measuring and planning.

## 8. Monitor real usage

Monitor:

- Active connections.
- Stored bytes.
- Downloads and outgoing bandwidth.
- Database load/utilization.
- Read/write frequency and denied rule requests.
- Client error and reconnect rates.

Usage charts help identify whether a problem comes from storage, bandwidth, fan-out, or connection count. Billing reports remain important when estimating charges. Changes in the database shape should be measured in staging with realistic data.

## 9. Reconcile offline edits

Suppose two devices edit the same profile while disconnected. When they reconnect, the app must decide which value wins or whether to merge changes. RTDB synchronization does not understand business meaning such as “combine these two shopping-cart additions” or “never lose a newer document edit.”

Possible strategies include:

- Last-write-wins for low-risk preferences.
- Per-field timestamps or version numbers for merge logic.
- A transaction for current server-dependent decisions.
- A trusted backend for conflict-sensitive operations.
- A user-visible conflict screen for collaborative edits.

Choose based on the data. Do not treat network synchronization as an automatic conflict-resolution policy.

## 10. Common beginner mistakes

- **Assuming web offline data survives the browser closing.** RTDB web offline data is session-scoped unless the application builds a separate persistence layer.
- **Treating cached data as server-current.** Mark offline or pending states.
- **Assuming the total user count equals simultaneous connections.** Tabs and devices affect concurrent connections.
- **Listening at a large root path.** This creates unnecessary downloads and fan-out.
- **Ignoring bandwidth and load.** Data shape affects outgoing traffic as well as storage.
- **Sharding before measuring.** Multiple databases add application and operational complexity.
- **Assuming sync merges edits intelligently.** Define an explicit conflict policy.
- **Using offline queues for irreversible actions without server validation.** Require trusted confirmation.

## Exercises with answers

### Exercise 1

Does RTDB web client persistence automatically keep pending writes after the browser page is closed?

**Answer:** No. Web SDK offline state is session-scoped by default. Do not promise persistence beyond the page session unless the application implements and tests a separate durable queue.

### Exercise 2

Why should a listener be attached to `/messages/room-1` instead of `/messages` when a user opens one room?

**Answer:** The narrower path limits downloaded data and update fan-out to the selected room.

### Exercise 3

What is RTDB sharding across multiple databases?

**Answer:** Partitioning users or workloads across multiple database instances, with the application routing each record to its assigned instance. It adds operational and consistency complexity.

### Exercise 4

If two devices edit the same field offline, does RTDB know which value is more meaningful?

**Answer:** No. The application must choose a conflict strategy such as last-write-wins, merge logic, a transaction, backend coordination, or user resolution.

### Exercise 5

Name four useful RTDB metrics to monitor.

**Answer:** Simultaneous connections, storage, downloads/bandwidth, database load, request volume, and denied rule requests are useful examples.

## Coding/operations challenge: reduce an oversized live screen

An app listens at `/` and renders only the current user's notifications. Propose a new path, listener lifecycle, offline UX, and metrics to monitor.

### Sample solution

    Data path: userNotifications/{uid}/{notificationId}
    Query: order by createdAt and limit to a recent page
    Lifecycle: attach after sign-in, detach on sign-out or screen cleanup
    Offline UX: show cached notifications with an offline/pending indicator;
      distinguish cache state from server-confirmed empty results
    Metrics: downloads, active connections, database load, notification write rate

Rules should ensure each user can read only their notifications. For older notifications, load additional bounded pages instead of attaching a listener to an unbounded history. Verify current limits for the chosen plan and database region.

## Key takeaways

- RTDB clients can synchronize local changes after connectivity returns, but offline semantics differ by platform.
- Web offline state is session-scoped by default; native disk persistence must be configured and considered for privacy.
- Narrow, limited listeners reduce downloads and fan-out.
- Monitor connections, downloads, storage, and load against current service limits.
- Define conflict resolution for simultaneous offline edits and use trusted logic for important decisions.

## References

- [Realtime Database offline capabilities](https://firebase.google.com/docs/database/web/offline-capabilities)
