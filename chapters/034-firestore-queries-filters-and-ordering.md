# Chapter 034: Firestore Queries, Filters, and Ordering

## What you will learn

This chapter shows how to retrieve only the documents a screen needs. It uses the Web modular SDK. A Firestore query is built from a collection reference plus constraints such as filters, ordering, and limits, then executed with `getDocs` for a one-time read.

## 1. Start with a collection

Assume a tasks collection contains documents like:

    tasks/task-1
      title: "Buy notebook"
      ownerId: "user-42"
      done: false
      priority: 2
      createdAt: timestamp

    tasks/task-2
      title: "Send report"
      ownerId: "user-42"
      done: true
      priority: 1
      createdAt: timestamp

Import query helpers:

    import {
      collection,
      getDocs,
      limit,
      orderBy,
      query,
      where
    } from "firebase/firestore";

    import { db } from "./firebase.js";

## 2. Filter with `where`

To fetch only incomplete tasks for a user:

    const tasksRef = collection(db, "tasks");
    const tasksQuery = query(
      tasksRef,
      where("ownerId", "==", "user-42"),
      where("done", "==", false)
    );

    const result = await getDocs(tasksQuery);
    for (const item of result.docs) {
      console.log(item.id, item.data());
    }

A filter compares a field to a value. Common comparisons include equality, inequality, and membership operations. Supported operators and combinations depend on database mode and current Firestore query capabilities; check the current API behavior when designing advanced queries.

Do not interpolate untrusted user input into a hand-built query string. Pass values as values to the SDK, and validate them against the expected type and allowed range.

## 3. Order results

Sort by priority from lowest number upward:

    const priorityQuery = query(
      collection(db, "tasks"),
      where("ownerId", "==", "user-42"),
      orderBy("priority", "asc")
    );

Descending order uses `"desc"`:

    const newestFirstQuery = query(
      collection(db, "tasks"),
      where("ownerId", "==", "user-42"),
      orderBy("createdAt", "desc")
    );

Ordering assumes the ordered field exists and has comparable values. Documents without that field may not appear in the ordered results. Use consistent field types, and set required fields when creating documents.

## 4. Limit results

Use `limit` to bound one response:

    const firstTen = query(
      collection(db, "tasks"),
      where("ownerId", "==", "user-42"),
      orderBy("createdAt", "desc"),
      limit(10)
    );

A limit is helpful for initial screens, but it is not pagination by itself. It always selects a bounded result set. To load the next page, use a cursor based on the last document in the current page; that is covered in a later chapter.

## 5. A reusable query function

Keep query construction near the data access code so the UI does not create slightly different versions of the same query everywhere:

    async function getOpenTasks(ownerId) {
      const cleanOwnerId = ownerId.trim();
      if (!cleanOwnerId) {
        throw new Error("An owner ID is required.");
      }

      const q = query(
        collection(db, "tasks"),
        where("ownerId", "==", cleanOwnerId),
        where("done", "==", false),
        orderBy("createdAt", "desc"),
        limit(20)
      );

      const snapshot = await getDocs(q);
      return snapshot.docs.map((item) => ({
        id: item.id,
        ...item.data()
      }));
    }

In a signed-in app, obtain the user identity from the authentication state. Do not accept an arbitrary owner ID from an untrusted form and assume that it grants access. Security Rules must ensure that the caller is allowed to read the returned documents.

## 6. Querying a user's subcollection

If personal tasks are stored under a user document:

    users/user-42/tasks/task-1

Build a collection reference to that exact subcollection:

    const personalTasks = collection(db, "users", "user-42", "tasks");
    const q = query(
      personalTasks,
      where("done", "==", false),
      orderBy("createdAt", "desc"),
      limit(20)
    );

The parent path scopes the collection. A collection-group query can search matching subcollections across parents, but it has different query and rules considerations and is introduced separately.

## 7. Query constraints and indexes

Some combinations of filters and ordering require a composite index. In Standard edition, when Firestore reports a missing index, its error message can point to the index configuration to create. Do not remove a useful filter just to avoid creating an index; first confirm that the query expresses the product requirement and then build the needed index.

Field combinations and index behavior can differ by edition. Chapter 035 explains index planning in more detail. Add indexes to the repository or deployment configuration when your project workflow supports it, so another environment can reproduce the database setup.

## 8. Queries and Security Rules

Firestore Security Rules are not post-query filters. Firestore evaluates whether the query could return only documents the caller is allowed to read. If the query could include a forbidden document, Firestore rejects the whole request rather than silently removing that document.

For example, if each task is readable only when its `ownerId` equals the signed-in user's UID, the query should constrain `ownerId` to that UID, and the Security Rule should enforce the same ownership condition. The rule is the security boundary; the query is how the app requests a compatible result set.

Never depend on a UI filter alone to hide private records. A user can modify client code and issue another query.

## 9. Read query results safely

The result of `getDocs` is a query snapshot. Its `docs` property contains document snapshots. Map each snapshot to a plain object and preserve the ID when the application needs to update a record later:

    const rows = snapshot.docs.map((documentSnapshot) => ({
      id: documentSnapshot.id,
      ...documentSnapshot.data()
    }));

Be cautious when spreading fields into UI objects: if stored data contains an `id` field, putting the snapshot ID first or last changes which value wins. Prefer a reserved field policy or explicit mapping so stored data cannot accidentally override the document ID.

## 10. Common beginner mistakes

- **Fetching every document and filtering in JavaScript.** Filter in the database so the app requests only the records it needs.
- **Forgetting a limit on a screen that can grow.** Bound the initial query and add pagination when necessary.
- **Sorting a field with inconsistent types.** Store a consistent type and create that field for all relevant documents.
- **Treating Rules as filters.** Rules allow or reject requests; they do not trim unauthorized documents out of query results.
- **Using a client-provided user ID without checking it.** Use authenticated identity and enforce ownership in rules.
- **Ignoring a missing-index error.** Create the required index after verifying the query is correct.
- **Assuming an unordered query has meaningful business ordering.** Specify `orderBy` when order matters.

## Exercises with answers

### Exercise 1

Write the constraints for incomplete tasks owned by `user-42`, newest first, with at most 15 results.

**Answer:** Use `where("ownerId", "==", "user-42")`, `where("done", "==", false)`, `orderBy("createdAt", "desc")`, and `limit(15)` in a query over the tasks collection.

### Exercise 2

Does a `where` filter in the browser replace Security Rules?

**Answer:** No. A user can modify the client and issue another request. Rules must enforce access independently.

### Exercise 3

What happens if a query might return both public and private documents, but the caller may only read public ones?

**Answer:** Firestore rejects the query if it cannot prove that every possible result is allowed. It does not remove private documents and return only public ones.

### Exercise 4

Why should a growing list query have a limit?

**Answer:** It bounds the number of documents returned for one request, helping keep latency, interface rendering, and reads manageable. More records can be loaded using pagination.

### Exercise 5

Some ordered records do not appear. What data issue should you inspect first?

**Answer:** Check whether those documents contain the ordered field and whether its type is consistent.

## Coding challenge: recent open tasks

Implement a function that fetches at most 10 open tasks for a supplied authenticated user ID, ordered by creation time newest first. Return an array containing document IDs and data. Explain what must enforce that the user cannot read another person's tasks.

### Sample solution

    async function listRecentOpenTasks(authenticatedUserId) {
      if (!authenticatedUserId) {
        throw new Error("Sign-in is required.");
      }

      const q = query(
        collection(db, "tasks"),
        where("ownerId", "==", authenticatedUserId),
        where("done", "==", false),
        orderBy("createdAt", "desc"),
        limit(10)
      );

      const snapshot = await getDocs(q);
      return snapshot.docs.map((item) => ({
        id: item.id,
        ...item.data()
      }));
    }

The authenticated identity must come from Firebase Authentication state, not an arbitrary user-entered value. Firestore Security Rules must independently check that the caller is allowed to read tasks with that owner ID. The matching query may also need a composite index.

## Key takeaways

- Compose a query with `query`, `where`, `orderBy`, and `limit`.
- Use filters to retrieve relevant documents instead of downloading everything.
- Add ordering and limits for predictable, bounded screens.
- Security Rules reject queries that could return unauthorized records; they do not filter results.
- Query requirements can require indexes, and the needed index depends on the database edition and query shape.

## References

- [Firestore queries](https://firebase.google.com/docs/firestore/query-data/queries)
