# Chapter 036: Firestore Pagination, Aggregation, and Counts

## What you will learn

Large lists should be loaded in small pages instead of fetching every document at once. This chapter explains cursor pagination and server-side aggregation queries for counts, sums, and averages. Examples use the Firebase Web modular SDK.

## 1. Why pagination matters

Imagine a support dashboard with 50,000 tickets. Loading every ticket when a user opens the page wastes time and reads, uses unnecessary memory, and makes the interface harder to navigate. Pagination retrieves a small page, then loads another page when the user asks for more.

A page needs:

- A consistent query, including filters and ordering.
- A page size, such as 20 records.
- A cursor describing where the next page should begin.

## 2. Fetch the first page

Import the cursor and query helpers:

    import {
      collection,
      getDocs,
      limit,
      orderBy,
      query,
      startAfter,
      where
    } from "firebase/firestore";

    import { db } from "./firebase.js";

Fetch the first 20 newest public posts:

    const pageSize = 20;
    const postsQuery = query(
      collection(db, "posts"),
      where("published", "==", true),
      orderBy("createdAt", "desc"),
      limit(pageSize)
    );

    const firstPage = await getDocs(postsQuery);
    const posts = firstPage.docs.map((item) => ({
      id: item.id,
      ...item.data()
    }));

The query only asks for a bounded set of matching posts. In Standard edition the query may need a composite index. Rules must allow the query for the current caller.

## 3. Fetch the next page using a document cursor

Use the last document snapshot of the current page as the next cursor:

    const lastVisible = firstPage.docs[firstPage.docs.length - 1];

    if (lastVisible) {
      const nextQuery = query(
        collection(db, "posts"),
        where("published", "==", true),
        orderBy("createdAt", "desc"),
        startAfter(lastVisible),
        limit(pageSize)
      );

      const nextPage = await getDocs(nextQuery);
    }

`startAfter` excludes the cursor document, so the previous page's last record is not repeated. `startAt` includes its boundary. The next page must reuse the same filters and ordering as the first page.

If the current page has no documents, there is no cursor and no next page. If a page contains fewer items than the page size, it is usually the last page, though data can change between requests.

## 4. Build a reusable page loader

    async function loadPostPage(lastDocument = null) {
      const constraints = [
        where("published", "==", true),
        orderBy("createdAt", "desc"),
        limit(20)
      ];

      if (lastDocument) {
        constraints.splice(2, 0, startAfter(lastDocument));
      }

      const q = query(collection(db, "posts"), ...constraints);
      const snapshot = await getDocs(q);

      return {
        items: snapshot.docs.map((item) => ({
          id: item.id,
          ...item.data()
        })),
        lastDocument: snapshot.docs.at(-1) ?? null,
        hasMore: snapshot.docs.length === 20
      };
    }

Keep the last snapshot in application state if the UI needs to request another page. A real interface should also prevent duplicate simultaneous “load more” requests and show a loading/error state.

The example uses modern JavaScript array methods. If your runtime does not support `.at(-1)`, use `snapshot.docs[snapshot.docs.length - 1]` after checking that the array is nonempty.

## 5. Ordering ties and changing data

If many records have the same `createdAt`, Firestore still applies an ordering internally, but the page boundary should be based on a document snapshot so the cursor identifies a precise record. For custom scalar cursors, include every ordered field in the cursor values to avoid ambiguous boundaries.

Records can be inserted or edited while someone pages through results. A new record near the beginning may not appear in pages already loaded. If a feed needs live changes, combine pagination with a deliberate refresh strategy or listener for the first page; do not attach a listener to every historical page without considering resource usage.

For chronological ordering, use a consistent timestamp field and a deterministic secondary order where the product requires precise ordering among equal timestamps. Verify which cursor overload and ordering combination your SDK supports.

## 6. Read-time count aggregation

When you only need a count, do not download every matching document and count them in JavaScript. Use an aggregation query:

    import {
      collection,
      getCountFromServer,
      query,
      where
    } from "firebase/firestore";

    const openTasks = query(
      collection(db, "tasks"),
      where("done", "==", false)
    );

    const countSnapshot = await getCountFromServer(openTasks);
    console.log("Open tasks:", countSnapshot.data().count);

The aggregation is calculated by the backend and returns the summary value rather than all matching documents. It follows the query's filters and limit clauses. Security Rules apply as they do to a corresponding query.

## 7. Sum and average

To summarize numeric fields, use `getAggregateFromServer`:

    import {
      collection,
      getAggregateFromServer,
      sum,
      average
    } from "firebase/firestore";

    const ratings = collection(db, "ratings");
    const result = await getAggregateFromServer(ratings, {
      totalStars: sum("stars"),
      meanStars: average("stars")
    });

    console.log(result.data().totalStars);
    console.log(result.data().meanStars);

For a filtered aggregation, build a query first and pass it to the aggregation function. Store numeric fields consistently; non-numeric values are not included in sum and average. When multiple aggregations operate on different fields together, documents may need to contain all relevant fields to contribute to the combined result.

Aggregation helpers and supported database modes can evolve. Check the current SDK and edition support before choosing an API for production.

## 8. Important limits of read-time aggregations

Read-time aggregations are server responses. They are not real-time listeners and do not use local offline cache in the same way as normal document reads. Their work depends on the number of matching index entries; large aggregations may take longer and cost more. A count of a huge changing dataset is not automatically constant-time.

For dashboards that need a frequently displayed summary over a very large or active dataset, consider a write-time aggregate or counter maintained by trusted backend logic. That approach can make reads cheap, but introduces consistency, concurrency, and repair considerations. It is covered in later chapters.

## 9. Handle empty results and errors

    const snapshot = await getDocs(firstPageQuery);

    if (snapshot.empty) {
      console.log("No matching posts yet.");
    } else {
      console.log("Loaded", snapshot.size, "posts.");
    }

The request can fail because of rules, missing indexes, network errors, or invalid query constraints. Catch errors and distinguish a permission failure from an empty result. “No records” and “request denied” are different interface states.

## 10. Common beginner mistakes

- **Using offset pagination.** Re-reading and skipping a growing number of records can be inefficient. Use query cursors.
- **Using different filters on the next page.** Reuse the same query definition and change only the cursor.
- **Skipping a limit.** Cursor pagination works with a bounded page size.
- **Counting downloaded documents.** Use a count aggregation when only the count is required.
- **Assuming aggregation works offline or listens for changes.** Read-time aggregation is a server operation, not an offline listener.
- **Assuming count aggregation has no cost for large datasets.** Work scales with matching index entries; check current pricing behavior.
- **Confusing an empty result with an error.** Handle both states distinctly.

## Exercises with answers

### Exercise 1

What cursor should the next page use if the current page has 20 results?

**Answer:** Use the last document snapshot from the current page with `startAfter`, then apply the same filters and ordering and the same page-size limit.

### Exercise 2

What is the difference between `startAt` and `startAfter`?

**Answer:** `startAt` includes the cursor boundary; `startAfter` excludes it.

### Exercise 3

You need to display how many active tickets match a query but do not need their contents. Should the app download all tickets?

**Answer:** No. Use a count aggregation on the filtered query, subject to the selected edition and API support.

### Exercise 4

Can a count aggregation be listened to with a real-time listener and read from offline cache like ordinary documents?

**Answer:** No. Read-time aggregation queries return a server response and do not provide a real-time listener or offline aggregation result.

### Exercise 5

Why can a read-time aggregation over a very large dataset still take time and cost more?

**Answer:** Its work depends on the index entries scanned. A large matching dataset can require more processing.

## Coding challenge: paginated private notes and a count

Write a page function that reads the first 10 notes belonging to an authenticated user, newest first. Then write a count function for that user's notes. State which security condition Rules must enforce.

### Sample solution

    async function loadNotesPage(userId, lastDocument = null) {
      if (!userId) throw new Error("Sign-in is required.");

      const constraints = [
        where("ownerId", "==", userId),
        orderBy("createdAt", "desc"),
        limit(10)
      ];
      if (lastDocument) {
        constraints.splice(2, 0, startAfter(lastDocument));
      }

      const q = query(collection(db, "notes"), ...constraints);
      const snapshot = await getDocs(q);
      return {
        items: snapshot.docs.map((item) => ({
          id: item.id,
          ...item.data()
        })),
        lastDocument: snapshot.docs[snapshot.docs.length - 1] ?? null
      };
    }

    async function countNotes(userId) {
      if (!userId) throw new Error("Sign-in is required.");
      const q = query(
        collection(db, "notes"),
        where("ownerId", "==", userId)
      );
      const result = await getCountFromServer(q);
      return result.data().count;
    }

Rules must verify that the authenticated UID matches the note owner. The code should pass the UID from the signed-in state, and Security Rules must remain the actual access-control boundary.

## Key takeaways

- Use `limit` and document-snapshot cursors to paginate large lists.
- Use `startAfter` for the page after the current boundary.
- Keep filters and ordering consistent across pages.
- Use count, sum, and average aggregations when only summary values are needed.
- Aggregations are server work, do not provide live/offline results, and can scan many index entries.

## References

- [Firestore aggregation queries](https://firebase.google.com/docs/firestore/query-data/aggregation-queries)
