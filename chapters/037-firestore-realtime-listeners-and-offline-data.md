# Chapter 037: Firestore Real-Time Listeners and Offline Data

## What you will learn

Firestore can send updated snapshots when documents change. Its client SDKs can also use cached data and queue writes while a device is offline. This chapter explains when to use a listener, how to stop it, and what the app should communicate while its data is local or pending.

## 1. One-time read or real-time listener?

Use a one-time read such as `getDoc` or `getDocs` when the screen needs the data once and does not need automatic updates. Use `onSnapshot` when the screen should react to future changes, such as a live chat, collaborative board, or active order status.

Listeners have ongoing network and resource costs. Do not attach listeners to every collection simply because the API makes it easy. Listen only while a feature needs live data, use a focused query, and detach listeners when the feature is no longer active.

## 2. Listen to one document

    import { doc, onSnapshot } from "firebase/firestore";
    import { db } from "./firebase.js";

    const taskRef = doc(db, "tasks", "task-100");
    const unsubscribe = onSnapshot(
      taskRef,
      (snapshot) => {
        if (!snapshot.exists()) {
          console.log("Task was removed or does not exist.");
          return;
        }
        console.log("Task changed:", snapshot.data());
      },
      (error) => {
        console.error("Task listener failed:", error);
      }
    );

The first callback normally receives the current snapshot, then later callbacks receive changes. A listener error, such as a permission denial or invalid query, should be handled. After an error, that listener does not continue producing normal updates.

## 3. Listen to a query

You can listen to the result of a filtered query:

    import {
      collection,
      onSnapshot,
      orderBy,
      query,
      where
    } from "firebase/firestore";

    const openTasks = query(
      collection(db, "tasks"),
      where("ownerId", "==", authenticatedUser.uid),
      where("done", "==", false),
      orderBy("createdAt", "desc")
    );

    const unsubscribe = onSnapshot(
      openTasks,
      (snapshot) => {
        const tasks = snapshot.docs.map((item) => ({
          id: item.id,
          ...item.data()
        }));
        renderTasks(tasks);
      },
      (error) => showLoadError(error)
    );

Keep the query scoped to the records the screen needs. A listener on an entire high-volume collection can receive many changes. Security Rules still govern access, and the query must be compatible with the rules.

## 4. Detach the listener

`onSnapshot` returns an unsubscribe function. Call it when leaving a screen, changing the active record, or disposing the component:

    unsubscribe();

In a React component, a listener belongs in an effect whose cleanup returns the unsubscribe function:

    useEffect(() => {
      if (!userId) return;

      const q = query(
        collection(db, "tasks"),
        where("ownerId", "==", userId)
      );
      const stop = onSnapshot(q, (snapshot) => {
        setTasks(snapshot.docs.map((item) => ({
          id: item.id,
          ...item.data()
        })));
      });

      return () => stop();
    }, [userId]);

This is a pattern example. The component should also pass an error callback and represent loading and error states.

If a query depends on a changing user ID, detach the old listener before using the new query. Otherwise, stale updates can appear in the wrong screen.

## 5. Snapshot metadata: cache and pending writes

Firestore snapshots can indicate whether data came from the local cache and whether a write is still pending synchronization. A listener can request metadata change events:

    const stop = onSnapshot(
      taskRef,
      { includeMetadataChanges: true },
      (snapshot) => {
        console.log("From cache:", snapshot.metadata.fromCache);
        console.log("Pending local write:", snapshot.metadata.hasPendingWrites);
        if (snapshot.exists()) renderTask(snapshot.data());
      },
      (error) => showLoadError(error)
    );

This helps the UI avoid claiming that a local write is fully confirmed by the server. A useful interface might show “Saving…” while a write is pending, then “Saved” when the server acknowledges it. Metadata events can occur even if document fields did not change.

## 6. Offline behavior

When offline persistence is available and configured, the client SDK can read data already cached on the device. It can queue writes locally and attempt to synchronize them when connectivity returns. A local update may be visible in the app before the backend confirms it; the app should represent that uncertainty.

If no matching documents are cached, an offline collection query may return an empty result. A direct request for an uncached document may fail. An empty offline cache is not proof that no such record exists on the server.

For mobile platforms, offline persistence is generally enabled by default. On the web, in-memory cache is used by default; persistent cache must be configured during Firestore initialization if desired. Persistent web cache can remain on the device between sessions, so carefully consider shared devices and sensitive data. Check current platform support and SDK setup for the browser or app version in use.

Example web initialization for persistent cache (configure once, before using `getFirestore` for the app):

    import { initializeApp } from "firebase/app";
    import {
      initializeFirestore,
      persistentLocalCache,
      persistentSingleTabManager
    } from "firebase/firestore";

    const app = initializeApp(firebaseConfig);
    const db = initializeFirestore(app, {
      localCache: persistentLocalCache({
        tabManager: persistentSingleTabManager()
      })
    });

If your app supports multiple tabs, choose the appropriate tab manager after checking current SDK behavior. Do not call `initializeFirestore` a second time for an app that has already created a Firestore instance.

## 7. Offline writes and conflict expectations

Queued client writes are eventually sent when the device reconnects. If multiple offline changes target the same document, the SDK's synchronization behavior is not a substitute for a business conflict-resolution policy. Simple last-write-wins behavior can be unsuitable for counters, inventory, shared edits, or money.

For operations that require consistency, such as transferring balance or reserving limited inventory, use transactions or trusted backend logic. Do not trust a disconnected client to make a final decision that must account for other users' simultaneous actions.

## 8. Design an offline-friendly screen

For a notes app, an offline-friendly approach could be:

1. Listen to the signed-in user's recent notes.
2. Display cached notes and label when data is from cache.
3. Allow a local edit while disconnected.
4. Show that the change is pending synchronization.
5. Show a retry or error state if the server rejects the write.
6. On reconnect, let Firestore synchronize and update the listener.

This experience still needs rules and validation. Offline cache is not a permission system, and data stored on a device may be accessible to someone who can use that device.

## 9. Common beginner mistakes

- **Never detaching listeners.** This can keep receiving updates after a view is gone.
- **Listening to too much data.** Scope the query and use only the listeners the feature requires.
- **Assuming every snapshot is server-fresh.** Check metadata when source freshness matters.
- **Treating an empty offline result as proof of absence.** The needed documents may not be cached.
- **Showing “saved” before server confirmation.** Use pending-write metadata or an honest saving state.
- **Enabling persistent cache on shared devices without considering privacy.** Cached user data can remain on the device.
- **Using offline writes for conflict-sensitive operations.** Use transactions or trusted server decisions.
- **Forgetting that Rules still apply.** Offline access does not authorize a request that the server would deny.

## Exercises with answers

### Exercise 1

What does `onSnapshot` return, and when should the app call it?

**Answer:** It returns an unsubscribe function. Call it when the screen or component no longer needs updates or when switching to a different query.

### Exercise 2

What does `snapshot.metadata.fromCache` help the UI understand?

**Answer:** Whether the snapshot data is being served from the local cache rather than representing a confirmed current server response.

### Exercise 3

The app is offline and a collection query returns no documents. Can it conclude the server collection is empty?

**Answer:** No. There may be no matching documents in the local cache even though matching records exist on the server.

### Exercise 4

Why can a pending-write indicator be useful?

**Answer:** It tells the interface that a local change has not yet been confirmed by the server, so the app can show “Saving” instead of overstating success.

### Exercise 5

Should offline last-write-wins behavior be used to decrement shared inventory for multiple buyers?

**Answer:** No. Inventory needs conflict-safe logic such as a transaction or trusted backend workflow that checks current stock.

## Coding challenge: live personal task list

Write a function that listens to incomplete tasks for the signed-in user, renders IDs and data, reports errors, and returns a cleanup function. Explain how a UI can show pending writes.

### Sample solution

    function watchOpenTasks(userId, render, showError) {
      if (!userId) throw new Error("Sign-in is required.");

      const q = query(
        collection(db, "tasks"),
        where("ownerId", "==", userId),
        where("done", "==", false),
        orderBy("createdAt", "desc")
      );

      return onSnapshot(
        q,
        { includeMetadataChanges: true },
        (snapshot) => {
          const tasks = snapshot.docs.map((item) => ({
            id: item.id,
            ...item.data(),
            pending: item.metadata.hasPendingWrites
          }));
          render(tasks, { fromCache: snapshot.metadata.fromCache });
        },
        showError
      );
    }

The caller must invoke the returned function during cleanup. Rules must verify ownership. The UI can display a “Saving” label on items with `pending: true` and a cache/offline indicator when `fromCache` is true.

## Key takeaways

- Use `onSnapshot` when a screen needs ongoing updates; use one-time reads otherwise.
- Always detach listeners when they are no longer needed.
- Snapshot metadata helps distinguish cached data and pending writes.
- Offline cache is useful but may be incomplete; queued writes are not automatically safe for conflict-sensitive operations.
- Persistent web cache has privacy implications, especially on shared devices.

## References

- [Firestore realtime listeners](https://firebase.google.com/docs/firestore/query-data/listen)
