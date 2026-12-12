# Chapter 032: Firestore Collections, Documents, and Data Modeling

## What you will learn

This chapter explains Firestore's document hierarchy and how to shape data around the screens and operations an application needs. By the end, you should be able to describe a document path, decide when to put data together or separately, and sketch a model for a small app before writing SDK code.

## 1. The hierarchy

Firestore organizes data using alternating collection and document segments:

    collection / document / subcollection / document

A collection contains documents. A document contains fields, and it can also have subcollections. A collection is not itself a JSON object, and a document is not a folder on your computer. They are database concepts addressed by paths.

Example:

    books/book-17

Here `books` is a collection and `book-17` is a document ID. A document may contain:

    title: "A Small Planet"
    author: "Mira Patel"
    pageCount: 240
    finished: false

A nested collection path could be:

    users/user-42/books/book-17

`users` is a collection, `user-42` a document, `books` a subcollection, and `book-17` another document. Paths alternate; a collection path has an odd number of segments and a document path has an even number.

## 2. Document IDs and fields

Documents have an ID and fields. You can choose a meaningful ID, such as `user-42`, or let an SDK generate an ID for a new record. Prefer generated IDs when many clients may create records at the same time and there is no need for a predictable ID. Choose stable IDs when the domain already has a unique key and clients need direct lookup by that key.

Avoid IDs that expose private information, such as email addresses. Avoid creating sequential IDs for high-volume writes because distributing writes can help avoid hotspots in some workloads. IDs should be valid path segments and should not contain `/`, because slash separates path segments.

Fields have names and values. Use consistent names and types:

    title: string
    price: number
    available: boolean
    createdAt: timestamp
    tags: array of strings
    address: map with city and postalCode

Do not sometimes store `price` as a number and sometimes as text like `"12 dollars"`. Consistent types make code, filtering, sorting, and validation easier.

## 3. Model for the reads you need

Before creating collections, write down the main screens and actions. Ask what one screen needs to load, who may read it, how often it changes, and whether it must be filtered or ordered. Firestore is optimized around retrieving documents by path and querying collections or collection groups. The best model depends on the reads the app must perform.

Example task app screens:

1. Show the current user's active tasks ordered by due date.
2. Show one task's detail.
3. Mark a task complete.
4. Let a manager see tasks assigned to a team.

Those requirements might suggest a user subcollection for personal tasks, a `status` field for filtering, and a team identifier for a manager query. Security Rules must also ensure that a user cannot read someone else's private tasks.

## 4. Embed small, bounded data

If a piece of information is small, always read with its parent, and has a predictable size, it can be stored in the same document as a map or array.

Example profile document:

    users/user-42
      displayName: "Sam"
      preferences:
        theme: "dark"
        notifications: true
      favoriteColors: ["blue", "green"]

This is convenient when the profile and preferences are normally displayed together. But an array or map is part of the same document; it is not a separate queryable collection of independent records. Changing a large array also means updating that document.

Use embedding for compact, bounded values such as a few settings, small address fields, or a short list that is always read with its parent. Keep the document below Firestore's document size limit; check the current limits for the selected database mode before production.

## 5. Use subcollections for growing child records

If child records can grow without a fixed bound, are queried separately, or have their own lifecycle, store them in a subcollection.

Example:

    users/user-42/notes/note-1
    users/user-42/notes/note-2

Each note is a separate document and can be fetched or queried independently. This avoids growing one user's profile document indefinitely.

Subcollections do not automatically disappear just because a parent document is deleted. Plan cleanup explicitly, especially when deleting a user and their private records. Server-side recursive deletion or a carefully designed cleanup process may be required.

## 6. Top-level collections and shared records

Use a top-level collection when records are shared, independently discoverable, or commonly queried across many parents.

Example public catalog:

    products/product-100
    products/product-101

A product can be queried by category or availability. If products belong to a store, add a `storeId` field when cross-store queries are needed, or place them in a store subcollection when every query is scoped to one store. Sometimes both a top-level collection and parent references are useful, but duplicated relationships require consistency rules in application code or backend logic.

## 7. References and duplicated fields

Documents can refer to other records by storing an ID or a document reference. For many beginner models, storing a simple ID such as `ownerId` is easy to inspect and use in Security Rules.

Example order:

    orders/order-9
      customerId: "user-42"
      total: 31.50
      status: "pending"

If order-list screens need the customer's display name, you could fetch the customer separately, or copy a display-name snapshot onto the order. Copying a small value can avoid an extra read, but the copied value can become stale if the profile changes. Decide which value is authoritative and how updates are handled.

Never trust a client-supplied owner ID on its own. Security Rules or trusted backend code must verify that the authenticated user is allowed to write that owner value.

## 8. A step-by-step data-modeling method

1. List the screens, background jobs, and actions.
2. For each one, write the documents it must read or change.
3. Mark who can read and write each record.
4. Identify fields needed for filtering, sorting, and pagination.
5. Group small bounded values that are always used together.
6. Separate records that can grow, are queried independently, or need their own permissions.
7. Note duplicated values and define which copy is authoritative.
8. Test realistic data volume, queries, and rules with the Emulator Suite.

### Example: recipe application

Requirements:

- Users keep private drafts.
- Published recipes can be browsed by cuisine.
- A recipe has a bounded list of ingredients.
- Comments can grow over time.

One possible design:

    users/{userId}/drafts/{recipeId}
    recipes/{recipeId}
    recipes/{recipeId}/comments/{commentId}

A published recipe could contain title, authorId, cuisine, and a bounded ingredient array. Comments live in a subcollection because they can grow and are loaded separately. If a feed needs a current author name without an extra lookup, a display-name snapshot may be stored with a clear plan for updates.

## 9. Common modeling mistakes

- **One giant document for an unbounded list.** The document can grow too large and every change targets the same record. Use separate documents for independently growing items.
- **Creating one collection per user.** A collection per user is not needed; use a shared top-level collection with an owner field, or a subcollection under each user.
- **Assuming nested data grants security.** A path does not automatically enforce ownership. Rules must explicitly check permissions.
- **Deleting a parent and assuming all descendants are deleted.** Plan subcollection cleanup.
- **Choosing fields without thinking about queries.** If screens need a filter or sort, ensure the data model and indexes support it.
- **Copying values without a consistency plan.** Duplicated data can become stale.
- **Putting secrets in client-readable documents.** Rules should prevent unauthorized access; do not store credentials or private keys in user-facing data.

## Exercises with answers

### Exercise 1

For the path `teams/team-7/members/member-3`, name each collection and document segment.

**Answer:** `teams` is a collection, `team-7` a document, `members` a subcollection, and `member-3` a document.

### Exercise 2

A user's notification settings contain three fixed booleans and are always loaded with the profile. Embed them or use a subcollection?

**Answer:** Embedding them as a small map in the profile is reasonable because the data is bounded and always read with the profile.

### Exercise 3

A chat room may receive millions of messages. Should all messages be an array in the room document?

**Answer:** No. Store each message as a separate document, usually under a messages subcollection, so messages can grow and be queried independently.

### Exercise 4

If a parent document is deleted, should you assume its subcollection documents are also deleted?

**Answer:** No. Design and run an explicit cleanup strategy for descendant documents.

### Exercise 5

An order document stores `customerId`. A client changes it to another person's ID. What protects the data model?

**Answer:** Security Rules or trusted server validation must check that the signed-in user is authorized to create or update that order and its customer relationship. Client-provided IDs are not proof of permission.

## Coding challenge: sketch a course app

Design a Firestore model for a course app with public courses, lessons that belong to a course, private learner progress, and a growing set of learner notes. Show paths and a few fields. Then answer which data is public and what must be restricted.

### Sample solution

    courses/{courseId}
      title: "Intro to Gardening"
      published: true

    courses/{courseId}/lessons/{lessonId}
      title: "Soil basics"
      position: 1

    users/{userId}/progress/{courseId}
      completedLessonIds: ["lesson-1"]
      updatedAt: timestamp

    users/{userId}/notes/{noteId}
      courseId: "course-1"
      lessonId: "lesson-1"
      body: "Remember to test soil drainage."

Publicly published course and lesson content can be readable to everyone if that matches the product. Draft content should be restricted to its authors or trusted staff. Progress and notes are private to their owner. Rules must verify the authenticated UID against the userId path; server access must also be authorized.

## Key takeaways

- Firestore paths alternate between collection and document segments.
- Documents contain fields and may contain subcollections.
- Embed small bounded data that is read with its parent; use separate documents for independently queried or growing records.
- Model around real screens, queries, permissions, and growth.
- Subcollection cleanup, duplicated values, and authorization need explicit plans.

## References

- [Firestore data model](https://firebase.google.com/docs/firestore/data-model)
