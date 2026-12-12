# Chapter 098: SQL Connect Schemas, Connectors, and Generated SDKs

## What you will learn

Firebase SQL Connect (the product was previously called Data Connect) connects a PostgreSQL database to client applications through a GraphQL schema, declared operations, and generated type-safe SDKs. This chapter explains each layer and how to change them safely.

## 1. The three layers

| Layer | Purpose | Simple analogy |
| --- | --- | --- |
| PostgreSQL schema | Real tables, columns, constraints, and relationships | Storage shelves |
| SQL Connect application schema | Describes the data model and relationships exposed to the service | Catalog of shelves |
| Connector operations | Queries and mutations that define the APIs clients may call | Approved request desk |

The client uses generated SDK code based on connectors. It does not send arbitrary SQL from a mobile/web client. SQL Connect manages the database access path and integrates authentication/authorization mechanisms into declared operations.

## 2. Project structure

A service commonly includes files such as:

```text
dataconnect/
  dataconnect.yaml
  schema/schema.gql
  connector/
    connector.yaml
    queries.gql
    mutations.gql
```

The folder names can vary by project setup. Keep schema and connector files in source control. Generated client SDKs are produced from the operations and can be configured in the connector settings.

## 3. A simple schema example

The exact schema syntax and generated fields depend on SQL Connect's current GraphQL conventions. A simplified learning model might look like:

```graphql
type Book @table {
  id: UUID! @default(expr: "uuidV4()")
  title: String!
  author: String!
  publishedYear: Int
}
```

This describes a `Book` entity with a generated ID and required title/author fields. A deployed service maps the model into PostgreSQL structures and exposes fields to connector operations. Always check generated migration plans before deployment, especially when production data already exists.

## 4. Connector query and mutation example

Connectors expose named operations that the client SDK can call. A simplified GraphQL operation may look like:

```graphql
query ListBooks {
  books {
    id
    title
    author
  }
}

mutation AddBook($title: String!, $author: String!) {
  book_insert(data: { title: $title, author: $author }) {
    id
    title
  }
}
```

The actual generated operation fields depend on the deployed schema and naming configuration. Use the SQL Connect query editor, CLI validation, or IDE tooling to discover the generated fields rather than guessing.

## 5. Generated SDKs

The CLI can generate platform-specific client SDKs from your connector operations. This gives application code typed functions and result models. When you change a schema or operation, regenerate SDKs and update client code in the same reviewed change.

Conceptually:

```text
Edit schema/connector .gql files
        ↓
Validate and generate SDK
        ↓
Call generated query/mutation from app
        ↓
Deploy compatible schema and connector changes
```

Treat generated code as a build artifact or committed project output according to your team's conventions; do not manually edit generated files unless the SDK workflow explicitly supports it.

## 6. Authentication and authorization

Authentication identifies the caller. Connector operation annotations and rules determine which data that caller may access. A query that lists all books may be public, while a query returning a user's private notes must filter/authorize by the authenticated user's identity.

Do not accept a client-supplied `ownerId` as proof of ownership. Derive identity from the authenticated request context using supported SQL Connect constructs, and test access for signed-out, owner, and non-owner users.

## 7. Schema migrations and deployment order

SQL Connect deploys database migrations, application schema, and connector operations. A schema change can be destructive or incompatible. Changes such as removing/renaming a field or making an optional field required can break clients or data.

Safer migration pattern for a rename:

1. Add the new field while keeping the old field.
2. Update connectors to expose both or migrate clients to the new field.
3. Deploy compatible server changes.
4. Release clients that use the new field.
5. Confirm adoption and data migration.
6. Remove the old field in a later deployment.

For new databases in active development, strict schema validation can help keep PostgreSQL aligned with the application model. For databases with production data, compatible migration mode is designed to avoid destructive changes automatically. Review migration plans and backups before deploying either mode.

## 8. Emulator and development workflow

Use the SQL Connect emulator when available for your project setup. It helps test operations and generated SDK behavior without accidentally changing production data. Keep separate Firebase projects or environments for development, staging, and production. Validate migrations against a disposable test database before release.

Example CLI shape:

```powershell
firebase emulators:start --only dataconnect
```

The exact command and emulator setup depend on CLI version/configuration. Use the current CLI reference and verify the emulator starts with the intended service.

## 9. Common mistakes

- Confusing the PostgreSQL schema with the SQL Connect application schema.
- Writing arbitrary SQL from client code instead of exposing named operations.
- Editing generated SDK files instead of regenerating them.
- Deploying a breaking schema change before updating client operations.
- Trusting a caller-provided owner ID.
- Using force deploy without understanding the warning or data effect.
- Treating generated SDK types as a substitute for backend authorization.
- Forgetting to keep connector and schema definitions in source control.

## 10. Exercises with answers

### Exercise 1

What is the difference between a schema and a connector?

**Answer:** The schema defines the data model exposed to SQL Connect; connectors define the query/mutation operations clients are allowed to call.

### Exercise 2

Why use generated client SDKs?

**Answer:** They provide typed operations and result models based on the connector definitions, reducing handwritten request-shape mismatches.

### Exercise 3

Can an app send arbitrary SQL to PostgreSQL through a generated SDK?

**Answer:** No. The client calls declared connector operations. This keeps the API surface explicit and controlled.

### Exercise 4

Why is removing a field immediately risky?

**Answer:** Existing clients may still request it, and production data or connector operations may depend on it. Use a staged compatible migration.

### Exercise 5

Should a mutation authorize ownership based only on a body field `ownerId`?

**Answer:** No. Verify the authenticated identity and enforce ownership in the server-side operation/access rules.

## 11. Solved coding challenge: add a private reading list

**Challenge:** Design a model and operations for users to save books privately.

**Solution outline:**

```text
Schema:
  ReadingListItem has id, owner identity, book relationship, createdAt
  unique constraint prevents duplicate owner+book pairs

Connector:
  SaveBook mutation associates the authenticated caller with a book
  MyReadingList query returns only records for the authenticated caller
  RemoveBook mutation deletes only the caller's own association

Client:
  call generated SDK operations
  handle typed success/error results

Migration:
  test in emulator/disposable database
  inspect SQL migration plan
  deploy schema and connectors in compatible order
```

Add tests for signed-out requests, an owner reading/removing their own item, and a different user attempting to access it. The last two must be denied by server-side authorization, even if the client is modified.

## Chapter checklist

- [ ] I can explain PostgreSQL schema, SQL Connect schema, connectors, and generated SDKs.
- [ ] I can define named queries/mutations and call them through generated code.
- [ ] I apply authentication-based authorization rather than trusting client IDs.
- [ ] I review schema migration compatibility and generated SDK changes.
- [ ] I keep definitions in source control and test changes outside production first.

## References

- [Firebase Data Connect](https://firebase.google.com/docs/data-connect)
