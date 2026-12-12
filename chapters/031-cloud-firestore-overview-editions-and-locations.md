# Chapter 031: Cloud Firestore Overview, Editions, and Locations

## What you will learn

By the end of this chapter, you will be able to explain what Cloud Firestore does, recognize its main building blocks, distinguish its current editions and operating modes, and make a sensible first choice for a database location.

## 1. What Cloud Firestore is

Cloud Firestore is a managed NoSQL database for application data. Instead of putting every value in a row with a fixed set of columns, you organize data into **collections** and **documents**. A document stores named fields such as text, numbers, booleans, dates, arrays, and nested objects. A collection groups related documents.

For example, a simple task app could store:

    tasks (collection)
      task-101 (document)
        title: "Read chapter 1"
        done: false
        priority: 2

The collection name and document ID are part of the document's path. A path might look like `tasks/task-101`. You will practice paths and data design in the next chapter.

Firestore is useful when an app needs structured documents, direct client SDKs, real-time updates, or offline-capable client experiences. A small app can begin with a few documents and grow without operating a database server yourself. It is not automatically the best choice for every workload: compare data shape, query patterns, transaction needs, operational requirements, and expected cost before committing to a design.

## 2. How an app talks to Firestore

Web, Android, Apple, and Flutter applications can use Firebase client SDKs. Server applications can use server-side libraries. Client access is governed by Firestore Security Rules and Firebase Authentication when user identity matters. Server libraries use trusted server credentials and do not rely on client Security Rules in the same way, so server access must be protected with IAM and careful application authorization.

Keep these roles separate:

- A **client SDK** is convenient for an app running on a user's device or browser.
- A **server SDK** is for trusted backend code that you control.
- **Security Rules** decide which client requests are allowed.
- **IAM** governs access by trusted Google Cloud identities and server workloads.

Never put a service-account private key in a web page, mobile app, or public repository. Anything bundled into a client app can be inspected by its users.

## 3. Standard and Enterprise editions

Cloud Firestore currently has Standard and Enterprise editions. If you already have a Firestore database and have not selected an edition, it is generally classified as Standard. When creating a new database, check the current console options and product documentation because availability and capabilities can change.

### Standard edition

Standard is the familiar Firestore document-database experience. It supports Firestore's Core operations, client SDKs, real-time listeners, and offline capabilities. Queries use indexes: single-field indexes are generally created automatically, while some more complex queries need a composite index. If a query needs an index that is missing, Firestore returns an error that helps identify the required index.

This is a practical starting point for many Firebase applications that use the standard Firestore client APIs and query patterns.

### Enterprise edition

Enterprise offers an advanced query engine and lets a database use one of two modes selected at creation:

1. **Native mode** can use Core operations for familiar document CRUD and listener workflows, and Pipeline operations for additional query capabilities.
2. **MongoDB compatibility mode** supports MongoDB-compatible operations and can be useful when an application already uses compatible MongoDB code, drivers, and tools.

Index behavior differs from Standard. In Enterprise, indexes are not automatically created for every field; you manage indexes where they are useful. An unindexed query may scan a collection, which can affect latency and cost as data grows. Do not choose an edition just because its feature list sounds larger. Confirm that the required SDKs, APIs, features, operational model, and pricing match your application.

### Quick comparison

| Question | Standard | Enterprise |
| --- | --- | --- |
| Typical starting point for a Firebase app using familiar Firestore APIs? | Often a good fit | Consider when you need Enterprise capabilities |
| Real-time and offline behavior? | Supported | Core operations support these capabilities |
| MongoDB-compatible mode? | No | Available |
| Index approach? | Indexes are required; some are automatic | Indexes are optional and managed deliberately |
| Extra query options? | Core operations | Core plus Pipeline in Native mode, or MongoDB-compatible operations |

The table is a learning aid, not a substitute for checking current feature and pricing details before production decisions.

## 4. Database location

When a Firestore database is created, you select its location. A location is a region or a multi-region configuration. A regional location keeps the database in one region. A multi-region configuration replicates data across multiple regions to improve resilience and availability. Availability, latency, supported features, and price depend on the chosen configuration.

Choose a location by considering:

1. Where most users and backend services are located. A closer database can reduce network delay.
2. Reliability needs. A multi-region configuration can provide stronger resilience, with associated trade-offs.
3. Data residency and organization requirements. Confirm the regions that your application is permitted to use.
4. Other services in the project. Some product resources have location dependencies or need to be near Firestore.
5. Cost and supported features. Check current details before making a production choice.

Treat location as an early architecture decision. Once a database has been provisioned, its location cannot be changed in place. If you later need another location, plan a migration to a new database rather than expecting a location toggle.

Example planning note:

    Users: mostly in western Europe
    Backend: deployed in the same general area
    Availability needs: normal app availability, evaluate regional option
    Data residency: confirm organization requirements first
    Decision: compare supported locations and cost before creating production DB

This is a decision process, not a recommendation for a specific region. Pick from the locations currently available to your project and use the requirements of your real users and organization.

## 5. One project can contain databases

A Firebase project can use a default Firestore database. Depending on plan and current product capabilities, projects may also support additional databases, each with its own settings such as location. Multiple databases can help separate environments or workloads, but they add configuration and operational work. They do not replace a clear data model or security design.

For a beginner project, start with one database unless you have a concrete reason to separate data. Keep development, staging, and production data distinct; do not casually test destructive code against real user data.

## 6. A tiny example: model a reading list

Suppose each user keeps a list of books. A possible path is:

    users/user-42/books/book-9

The final document might contain:

    title: "The Little Prince"
    author: "Antoine de Saint-Exupéry"
    finished: false

This shape suggests a user-owned collection. Before writing code, ask:

- Which screens need to read these books?
- Can a user read only their own books?
- Will the app search by title or filter by finished status?
- Could the list grow large enough to require pagination?

The answers influence data modeling, rules, indexes, and cost. A database is more than a place to store values; its structure should fit the reads and writes the app will actually perform.

## 7. Common beginner mistakes

- **Treating the database location as an easy setting to change later.** Choose carefully because it cannot be changed in place.
- **Thinking NoSQL means no structure.** Documents still need a deliberate, consistent shape.
- **Assuming Enterprise is always better.** Its added capabilities and different index behavior suit specific needs and may require more deliberate query and cost management.
- **Assuming client app configuration is a secret.** Client configuration identifies a project but does not replace security rules; never ship server private keys to clients.
- **Using test rules in a real app.** Open test access can expose data. Learn rules and test with the emulator before production.
- **Choosing a region based only on the developer's own location.** Consider users, backend services, data requirements, and availability.

## Exercises with answers

### Exercise 1

In Firestore, what is the difference between a collection and a document?

**Answer:** A collection groups documents. A document is one record containing fields and values.

### Exercise 2

Your web app needs to show a live list of a signed-in user's tasks. Which kind of library would usually be used by the browser, and what should restrict access?

**Answer:** Use the Firebase client SDK and configure Firestore Security Rules, typically with Firebase Authentication, so users can access only permitted records.

### Exercise 3

Can you move an existing Firestore database to another location by changing a setting?

**Answer:** No. The database location cannot be changed in place after provisioning. Plan a migration to a new database if relocation is required.

### Exercise 4

When could Enterprise edition's MongoDB compatibility mode be relevant?

**Answer:** When a workload needs MongoDB-compatible operations and wants to use compatible existing application code, drivers, or tools. Verify compatibility and other requirements before choosing it.

### Exercise 5

Why might an unindexed Enterprise query need special attention?

**Answer:** It can scan a collection. As the collection grows, that may increase query latency and cost. Measure the query and create appropriate indexes when beneficial.

## Coding challenge: plan a safe first database

Write a short plan for a private reading-list app. Include a data path, the client/backend access approach, two security considerations, and a database-location decision process. Do not include real credentials.

### Sample solution

    Data path: users/{userId}/books/{bookId}
    Client access: Firebase client SDK for the app
    Trusted operations: server SDK only in a protected backend
    Rule idea: require a signed-in user and match userId to the authenticated UID
    Secret handling: never include service-account keys in client code
    Location: identify where users and backend run, check data-residency needs,
              compare available regional and multi-region choices and current cost,
              then choose before creating the production database

This plan is a starting point. The actual Security Rules and server authorization must be tested before storing real user data.

## Key takeaways

- Firestore stores data as documents organized into collections.
- Standard and Enterprise editions have different query and index behavior; Enterprise also offers Native mode Pipeline operations and MongoDB compatibility mode.
- Client SDK access, Security Rules, server libraries, and IAM have different roles.
- Choose the database location early: it affects latency, availability, requirements, and cost, and cannot be changed in place later.
- Design around real application queries and permissions, not only around a list of fields.

## References

- [Cloud Firestore](https://firebase.google.com/docs/firestore)
