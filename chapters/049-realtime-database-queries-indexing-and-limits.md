# Chapter 049: Realtime Database Queries, Indexing, and Limits

## What you will learn

Realtime Database queries order and filter child nodes at a path. This chapter covers `orderByChild`, `orderByKey`, `orderByValue`, range and equality constraints, result limits, `.indexOn`, and why query design must fit the JSON tree.

## 1. What an RTDB query does

A query starts from a database reference and defines how its direct children are ordered. You can then add a range, equality, or limit constraint. A query returns a subset of child nodes from that path; it does not behave like an arbitrary SQL statement.

The Web modular SDK uses query constraints:

    import {
      equalTo,
      limitToLast,
      orderByChild,
      query,
      ref
    } from "firebase/database";

    const topScoresQuery = query(
      ref(db, "scores"),
      orderByChild("points"),
      equalTo(100),
      limitToLast(20)
    );

This creates a query. Attach a listener or call `get` to retrieve results.

## 2. Choose one ordering method

### Order by a child field

Use `orderByChild("fieldName")` to order each child by one of its properties:

    const byAge = query(ref(db, "users"), orderByChild("age"));

Every item should use a consistent type for the ordered field. Children with missing values sort before values according to RTDB's ordering rules. Add the field consistently when creating records.

For nested child data, provide the child path:

    const byCity = query(
      ref(db, "users"),
      orderByChild("address/city")
    );

### Order by key

Use `orderByKey()` to order by child keys. This is useful when keys themselves represent a meaningful sortable identifier. Generated push IDs sort roughly by creation order, but don't treat their ordering as an authoritative business timestamp.

### Order by value

Use `orderByValue()` when the direct child values themselves are scalar values rather than objects:

    {
      "scoresByUser": {
        "user-1": 21,
        "user-2": 37
      }
    }

    const orderedScores = query(
      ref(db, "scoresByUser"),
      orderByValue()
    );

Each query uses one ordering method. RTDB has a more limited query model than a general-purpose relational database.

## 3. Filter with equality and ranges

Range and equality constraints use the selected ordering:

    const activeByRole = query(
      ref(db, "users"),
      orderByChild("role"),
      equalTo("editor")
    );

    const recentMessages = query(
      ref(db, "messages/room-1"),
      orderByChild("sentAt"),
      startAt(Date.now() - 24 * 60 * 60 * 1000)
    );

Other constraints include `startAfter`, `endAt`, `endBefore`, and limits. You can combine a range start and end when they use the same ordering method:

    const scoresInRange = query(
      ref(db, "scores"),
      orderByChild("points"),
      startAt(50),
      endAt(100)
    );

RTDB query constraints do not let you freely combine multiple independent field filters and multiple ordering fields as in SQL. If the app needs a different query, reconsider the structure, denormalize a query-specific path, or use Firestore/another database suited to that access pattern.

## 4. Limit result size

Use `limitToFirst` or `limitToLast` to bound a query:

    const latest20 = query(
      ref(db, "messages/room-1"),
      orderByChild("sentAt"),
      limitToLast(20)
    );

Attach `onValue` or child listeners to the query. With a limited query, the client receives the matching window, and items can enter or leave as the underlying data changes.

Do not attach a query to an unbounded chat history when only the latest messages are needed. Pagination can use range boundaries and keys, with careful handling of equal values and concurrent changes.

## 5. Preserve query ordering when reading results

RTDB snapshots can be iterated in query order with `forEach`:

    onValue(latest20, (snapshot) => {
      const messages = [];
      snapshot.forEach((childSnapshot) => {
        messages.push({
          id: childSnapshot.key,
          ...childSnapshot.val()
        });
      });
      renderMessages(messages);
    });

Calling `snapshot.val()` returns a JavaScript object keyed by child ID. JavaScript object property enumeration is not a reliable substitute for the query's explicit order. Use `forEach` when order matters.

## 6. Add `.indexOn` for queried child fields

RTDB can perform ad hoc ordering by child fields, but a query can slow as the data grows if the server is not indexing the field. Declare known query fields in the rules using `.indexOn`:

    {
      "rules": {
        "messages": {
          "$roomId": {
            ".indexOn": ["sentAt"]
          }
        }
      }
    }

This indicates that child values named `sentAt` under each room's messages should be indexed for queries. The child key is indexed automatically; do not add it only for key ordering. `.indexOn` is a performance configuration, not an access permission.

Do not confuse an index declaration with `.read` or `.write` authorization. A database rule still needs to grant the request only if it is permitted.

## 7. Plan the tree and query together

Suppose a user profile is stored at `/users/{uid}` and the app needs a list of all users sorted by last active time. Reading `/users` would include entire user subtrees. Instead, make a lightweight lookup path:

    publicUserActivity/{uid}
      displayName: "Asha"
      lastActiveAt: 1730000000000

Then query only the fields needed for that list. Keep private profile fields elsewhere and secure the lookup path separately.

Denormalization helps reads but creates update work. If `displayName` changes, the app or trusted backend may need to update the public lookup. Define an authoritative profile path and a repair strategy.

## 8. Common beginner mistakes

- **Expecting multiple independent orderings.** RTDB query model supports one order-by constraint per query.
- **Combining unrelated field filters as if this were SQL.** Design a path or a different data store for the required access pattern.
- **Forgetting `.indexOn`.** Queries on known child fields can become inefficient as data grows.
- **Thinking `.indexOn` grants permission.** It affects query performance, not authorization.
- **Using `snapshot.val()` and assuming object keys imply sort order.** Iterate with `forEach` for query order.
- **Querying a huge subtree for a small UI list.** Flatten and keep a lightweight index path.
- **Leaving growing histories unlimited.** Add query limits and pagination.
- **Sorting inconsistent timestamp types.** Store a consistent numeric or timestamp representation.

## Exercises with answers

### Exercise 1

Which ordering method should you use to order objects by their `createdAt` field?

**Answer:** Use `orderByChild("createdAt")` and add the appropriate range or limit constraints.

### Exercise 2

Can one RTDB query freely sort by both `teamId` and `createdAt` and filter another unrelated field like SQL?

**Answer:** No. RTDB has a more limited query model with one ordering method and range/equality constraints tied to that order. Reshape the data or use another store for richer query needs.

### Exercise 3

What does `.indexOn: ["sentAt"]` do?

**Answer:** It configures a server-side index for queries ordering/filtering on the `sentAt` child field at the matched path. It does not grant read access.

### Exercise 4

How should a client preserve order from an RTDB query snapshot?

**Answer:** Iterate the snapshot with `forEach` and build an array in that iteration order.

### Exercise 5

Why use `limitToLast(20)` for a room's messages?

**Answer:** It bounds the initial result window to recent messages instead of synchronizing an unbounded history.

## Coding challenge: query latest messages

Write a Web SDK query for the latest 25 messages in a room, ordered by `sentAt`, and show how to iterate results in query order. State what rule configuration is needed for scale.

### Sample solution

    const latestMessages = query(
      ref(db, `messages/${roomId}`),
      orderByChild("sentAt"),
      limitToLast(25)
    );

    const stop = onValue(latestMessages, (snapshot) => {
      const items = [];
      snapshot.forEach((child) => {
        items.push({ id: child.key, ...child.val() });
      });
      render(items);
    }, showError);

Declare `.indexOn: ["sentAt"]` under the messages room path in the rules configuration. The rules must separately ensure only room members can read these messages. Call `stop()` when leaving the room.

## Key takeaways

- RTDB queries combine one ordering method with ranges/equality and a result limit.
- `orderByChild`, `orderByKey`, and `orderByValue` fit different node shapes.
- Use `forEach` to preserve query order from a snapshot.
- Add `.indexOn` for known child-field queries; it does not authorize access.
- Use flattened paths and limits when a screen needs only a small part of the JSON tree.

## References

- [Realtime Database lists](https://firebase.google.com/docs/database/web/lists-of-data)
