# Chapter 045: Choose Firestore or Another Data Store

## What you will learn

Firestore is a strong fit for many app workloads, but “Firebase app” does not mean every piece of data belongs in Firestore. This chapter compares common storage choices and gives you a practical process for matching data, query patterns, consistency needs, and operations to a service.

## 1. Start with the application's needs

Before selecting a database, answer:

1. What records and files must be stored?
2. What screens and APIs will read them?
3. Which queries must be fast and predictable?
4. How many records and concurrent users are expected?
5. Which writes must be atomic or strongly consistent?
6. Does the app need live updates or offline behavior?
7. What data access, retention, residency, and compliance rules apply?
8. What skills and operational responsibilities does the team have?

Choose based on those requirements. Starting with a service you already know can be useful for a prototype, but a production decision should include the data model, workload, security, migration, and cost.

## 2. When Cloud Firestore can fit well

Firestore is a managed document database that can be a good fit when:

- Data can be modeled as collections and documents.
- Client applications benefit from Firebase SDKs, real-time listeners, or offline cache.
- Queries use known document paths, filters, ordering, and pagination patterns.
- You want managed scaling without operating database servers.
- Security Rules can express the client access model.

Firestore may be less natural when the application depends on many relational joins, arbitrary ad hoc analytics, relational constraints across many entities, or a specialized database feature that the chosen Firestore mode does not provide. Workarounds may exist, but duplicated data and query-specific models add complexity.

## 3. Firestore versus Realtime Database

Both are Firebase databases and both can synchronize data in real time. Firestore organizes data into documents and collections, supports richer structured queries, and offers collection/subcollection paths. Realtime Database is a JSON tree and can be useful for very low-latency synchronization and simple continuously connected state such as presence.

Choose by modeling the actual access pattern rather than assuming one product replaces the other. Some applications use both for separate purposes, but that duplicates operational work and requires clear ownership for each piece of data.

## 4. Firestore versus relational databases

A relational database is often a better fit when data is highly relational and the application needs joins, constraints, complex transactions, or flexible SQL reporting. Relational systems also require deliberate indexing and schema management, but their relational model can express connections naturally.

Firestore may be simpler for a document-centric app with direct client reads and known access patterns. If you copy related fields into documents to avoid joins, plan how those copies stay consistent. A backend can coordinate writes, but the database will not automatically enforce every relational constraint across arbitrary documents.

Example: an invoice system may need immutable line items, accounting reports, and relationships among customers, payments, and tax records. Evaluate whether a relational database or a carefully designed server-backed workflow better fits audit and reporting needs.

## 5. Database versus file storage

Firestore stores structured records, not large media files. Use Cloud Storage for Firebase or another object-storage service for images, audio, video, and documents. Store file metadata and references in Firestore:

    media/{mediaId}
      ownerId: "user-42"
      storagePath: "users/user-42/photos/photo-1.jpg"
      contentType: "image/jpeg"
      createdAt: timestamp

Protect the file and its metadata with appropriate rules. A public download URL is a bearer link and can be forwarded; do not treat possession of a URL as proof of a user's identity.

## 6. Database versus analytics warehouse

Operational databases serve live application reads and writes. Analytics warehouses are designed for large-scale analytical queries and reporting. Do not make the production UI repeatedly scan all operational records to calculate complex reports. Export or stream appropriate data to an analytics system and design reporting permissions and freshness expectations.

## 7. A decision matrix

| Requirement | Likely direction to evaluate |
| --- | --- |
| Document-shaped app data with Firebase client SDK and listeners | Firestore |
| Simple real-time JSON tree or presence state | Realtime Database |
| Relational joins, constraints, and SQL reporting | Relational database |
| Large binary media objects | Object storage |
| Large analytical scans and dashboards | Analytics warehouse |
| Existing MongoDB-compatible workload | Evaluate Firestore Enterprise compatibility and managed MongoDB alternatives |

“Likely direction” is not a final selection. Verify feature fit, location, security, pricing, and current service limits before implementation.

## 8. Consider the whole system

The data store is only one part of the architecture. For each option, consider:

- How clients authenticate.
- Where authorization is enforced.
- How files and records relate.
- How migrations and backups work.
- How local development and testing work.
- What happens during network failure.
- Which team owns operations and incident response.
- How to export data if requirements change.

Avoid selecting a database based only on a short tutorial or a single feature. Build a small representative prototype with realistic queries and data before committing to a large model.

## 9. Common beginner mistakes

- **Choosing a database because it is included in the same console.** Product proximity does not prove fit.
- **Storing large images in document fields.** Put binaries in object storage and store references/metadata in the database.
- **Expecting document storage to behave like SQL joins.** Design read models and consistency intentionally.
- **Using an operational database for every analytics scan.** Consider warehouse workflows for large reports.
- **Trying to use multiple databases without clear ownership.** Define which system is authoritative for each record.
- **Ignoring migration and export needs.** Data portability and recovery should be understood early.
- **Choosing based on one happy-path demo.** Prototype actual queries, access rules, growth, and failure conditions.

## Exercises with answers

### Exercise 1

Your app stores user profiles and listens for live updates to a user's current project. Would Firestore be reasonable to evaluate?

**Answer:** Yes. Document-shaped records, client SDKs, and real-time listeners can fit, provided its query model, permissions, scale, and cost meet the requirements.

### Exercise 2

Where should a 20 MB video file normally go: a Firestore string field or object storage?

**Answer:** Object storage. Keep metadata and a storage path/reference in Firestore.

### Exercise 3

A reporting team needs flexible joins across billions of events. Should the mobile app download all records and aggregate them locally?

**Answer:** No. Use an analytics-oriented data pipeline or warehouse and expose appropriate summarized results to the application.

### Exercise 4

Why might a relational database fit a system with many joins and integrity constraints?

**Answer:** Relational data models and SQL are designed for relationships, joins, and constraints that may be awkward to maintain through duplicated documents.

### Exercise 5

What should be tested before adopting a database for production?

**Answer:** Representative queries, authorization, data growth, performance, cost, offline/failure behavior, backup/restore, migration, and team operations.

## Coding/design challenge: choose storage for a marketplace

Design storage choices for a small marketplace with product descriptions, product photos, orders, and sales reporting. Give a reasonable first architecture and explain which decisions still need validation.

### Sample solution

    Product and order records: evaluate Firestore for document-oriented app reads,
      with explicit ownership and order authorization rules.
    Product photos: object storage, with path and metadata stored in the product record.
    Payment decisions: trusted backend and payment provider; never trust client totals.
    Sales reports: export events/orders to an analytics warehouse if reports need
      large scans or flexible joins.
    Validation: test checkout concurrency, audit requirements, order consistency,
      access rules, expected query patterns, migration, recovery, and live pricing.

For accounting or regulated workflows, a relational database may be more suitable for authoritative orders and financial records. The sample architecture is a starting hypothesis, not a universal answer.

## Key takeaways

- Select storage based on data shape, queries, consistency, and operations.
- Firestore suits many document-centric Firebase apps but does not automatically replace relational or analytical systems.
- Use object storage for large files and store references/metadata in a database.
- Define which system is authoritative when using multiple storage services.
- Prototype realistic workloads and recovery before making a production decision.

## References

- [Choose a database in Firebase](https://firebase.google.com/docs/database/rtdb-vs-firestore)
