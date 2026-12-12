# Chapter 035: Firestore Indexes and Query Planning

## What you will learn

An index is a data structure that helps a database find and order matching records efficiently. In this chapter, you will learn why Firestore uses indexes, how to respond to a missing-index error, and how to think about indexes as part of the application design.

## 1. An everyday analogy

Imagine a book with a thousand pages. To find every mention of the word “orchid,” you could read every page. Or you could use the index at the back of the book to jump to relevant pages. A database index serves a similar purpose: it organizes field values so a query can find matching documents without examining every record in the same way.

Indexes are not free. They use storage and must be updated when indexed data changes. A good index supports a real query pattern. A poorly planned index can add write work without helping an application.

## 2. Index behavior depends on the edition and operation

### Standard edition

Standard edition Core queries require indexes. Single-field indexes are created automatically by default for many fields. Queries combining fields, filters, or ordering may need a composite index. If the required index is missing, the SDK returns an error that can include instructions for creating it. A query without a suitable index fails rather than scanning the collection.

### Enterprise edition

Enterprise edition does not create indexes by default, and indexes are optional for queries. This means queries may execute without an index, but an unindexed query can scan documents. As a collection grows, scanning may affect performance and cost. Create indexes deliberately for important query paths, and use available diagnostics to understand query work.

Do not apply Standard assumptions blindly to an Enterprise database. Confirm the selected edition, mode, operation type, and current indexing behavior.

## 3. Automatic and composite indexes in Standard

An automatic single-field index supports many queries on one field, such as filtering or ordering by a field. A composite index combines multiple fields so Firestore can support a particular query shape.

Example query shape:

    where ownerId equals current user
    where done equals false
    order by createdAt descending

This query may need a composite index in Standard. The index describes which fields and ordering Firestore needs to efficiently serve it.

Array queries can also need appropriate index configuration. Very large fields that are never queried may be candidates for index exemptions, but only change indexing configuration after understanding the affected queries.

## 4. Read a missing-index error

When a Standard query needs a composite index, Firestore reports that the query is missing one and usually provides a direct console link containing the needed fields. A beginner workflow is:

1. Reproduce the query in a development project or emulator setup.
2. Read the error carefully and confirm the collection and fields match the intended query.
3. Create the suggested index in the appropriate project.
4. Wait for the index to finish building; a new index is not always ready immediately.
5. Retry the query after the index is ready.
6. Save the index definition with the project's deployment configuration when possible.

Do not paste random links or create indexes in production without confirming the project and query. Keep development and production configurations aligned.

## 5. Think about index field order

Index definitions specify fields and their sort direction or array mode. Query filters and sort order determine which combinations are useful. In Standard, use the exact missing-index suggestion as a starting point instead of guessing. In Enterprise, analyze important query patterns and add the indexes that reduce scanning and improve performance.

Example tasks:

    filter: ownerId == current user
    filter: done == false
    sort: createdAt descending

Another screen may require:

    filter: teamId == selected team
    sort: priority ascending
    sort: createdAt descending

These are distinct query shapes. One index does not automatically support every possible arrangement of fields. Avoid building an index for every imaginable query: start from actual screens and backend jobs.

## 6. Indexes and data modeling

If a feature requires a query that is difficult to support, revisit the model. For example, a feed that must filter by owner, visibility, and publication state and sort by creation time may need a composite index in Standard. That may be fine. If there are dozens of specialized query patterns, consider whether the data model or product behavior should be simplified.

Index planning questions:

- What exact collection or collection group does the query read?
- Which fields are equality filters?
- Which fields use range filters?
- What fields and directions are used for ordering?
- Is the query executed often enough to deserve optimization?
- What is the impact of index updates on writes and storage?
- Which edition and operation mode does this database use?

## 7. Keep index configuration reproducible

For Standard Native mode projects, index definitions can be maintained in a configuration file and deployed with Firebase tooling. This lets the team review index changes with code and recreate indexes in another project. The exact configuration and deployment commands depend on the project tooling; inspect generated config and test deployment before relying on it.

Example configuration shape (illustrative):

    {
      "indexes": [
        {
          "collectionGroup": "tasks",
          "queryScope": "COLLECTION",
          "fields": [
            { "fieldPath": "ownerId", "order": "ASCENDING" },
            { "fieldPath": "done", "order": "ASCENDING" },
            { "fieldPath": "createdAt", "order": "DESCENDING" }
          ]
        }
      ],
      "fieldOverrides": []
    }

This is only a shape example; use the current generated configuration format for the selected database and tooling. Do not copy an illustrative file into a project without validating it.

## 8. Query planning in practice

Suppose an application has 100,000 tasks and users need the 20 newest incomplete tasks they own. Compare two approaches:

**Poor approach:** download every task to the browser and filter locally. This moves too much data, wastes reads, and exposes more records to the client than needed.

**Better approach:** query the task collection with owner and status filters, order by creation time, and limit the result. Ensure Rules require ownership and configure the index appropriate to the edition.

The query, index, and rule should agree. An index can make a query efficient, but it does not grant authorization. A rule can authorize a query, but it does not necessarily make it efficient.

## 9. Common beginner mistakes

- **Treating an index as a permission.** Indexes affect query execution; Security Rules control client access.
- **Ignoring the database edition.** Standard and Enterprise have different indexing defaults and query execution behavior.
- **Assuming an index is ready as soon as it is created.** Wait for its build status to complete.
- **Adding indexes for hypothetical queries.** Base indexes on observed or planned query paths.
- **Removing a useful filter to avoid an index.** That can return too much data or break authorization assumptions.
- **Creating an index only in one console.** Keep deployment configuration reproducible for other environments.
- **Assuming a composite index fixes every query.** It supports a particular query shape and field arrangement.

## Exercises with answers

### Exercise 1

Why does a database use an index?

**Answer:** It organizes field values so the database can locate and order matching records more efficiently than scanning all records in many cases.

### Exercise 2

In Standard edition, what should you do when Firestore reports a missing composite index?

**Answer:** Confirm the query is correct, create the suggested index in the intended project, wait for it to build, retry, and save its configuration in the project workflow where possible.

### Exercise 3

Does creating an index grant the current user permission to read the documents?

**Answer:** No. Security Rules and trusted backend authorization govern access. An index only supports query execution.

### Exercise 4

Why might an unindexed Enterprise query deserve performance attention even though it can run?

**Answer:** It may scan a collection. As data grows, this can increase latency and cost. Measure important queries and create useful indexes deliberately.

### Exercise 5

Should you create indexes for every combination of every field before an app launches?

**Answer:** No. Start from real query patterns and add the indexes those queries need. Unnecessary indexes add storage and write overhead.

## Coding challenge: index a task screen

The screen lists a user's incomplete tasks, newest first. Write the query and describe the Standard edition index need and the Enterprise edition indexing consideration.

### Sample solution

    const q = query(
      collection(db, "tasks"),
      where("ownerId", "==", authenticatedUser.uid),
      where("done", "==", false),
      orderBy("createdAt", "desc"),
      limit(20)
    );

In Standard, the query may require a composite index combining the filters and sort order; follow the missing-index guidance and commit the index configuration. In Enterprise, the query can execute without an index, but an index may improve query efficiency and should be considered using diagnostics. In both cases, the rules must enforce that the user can read only authorized tasks.

## Key takeaways

- Indexes help query execution but do not provide authorization.
- Standard requires indexes for queries and may require a composite index for combined filters and ordering.
- Enterprise allows queries without indexes but does not automatically create indexes; unindexed scans can affect latency and cost.
- Create indexes from actual query patterns, wait for builds, and keep setup reproducible.

## References

- [Firestore indexes](https://firebase.google.com/docs/firestore/query-data/indexing)
