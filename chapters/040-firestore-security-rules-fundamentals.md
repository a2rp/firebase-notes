# Chapter 040: Firestore Security Rules Fundamentals

## What you will learn

Firestore Security Rules decide whether requests made through client SDKs may read or write data. This chapter introduces the rules language, authentication checks, ownership, validation, safe defaults, and testing. Rules are a security boundary, so use the Emulator Suite and review your real data paths before deploying.

## 1. What Security Rules do

An app's interface can hide buttons, and its JavaScript can check whether a user is signed in. Neither is a security boundary: a user controls their own device and can modify client code. Firestore Security Rules are evaluated by Firestore for client requests and decide which operations are allowed.

Rules are not filters. If a query could return a document the user may not read, Firestore rejects the query instead of removing that document from the result set. Structure the query so it proves every possible result meets the rule condition.

## 2. Rules are separate from Admin SDK access

Firebase client SDK requests are governed by Firestore Security Rules. Trusted server libraries such as the Admin SDK bypass Firestore Security Rules and use Google Cloud credentials and IAM. Therefore:

- Protect client access with Security Rules.
- Protect server access with IAM and server-side authorization checks.
- Never ship service-account keys in a browser or mobile app.
- Test both the client rules and backend authorization paths.

An open client rule does not safely control a backend identity, and a restrictive client rule does not automatically protect a server endpoint.

## 3. The rules file structure

Firestore rules commonly begin with a rules version and service declaration:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        // Match document paths and define permissions here.
      }
    }

The outer `match` covers documents in the selected database. Nested match blocks describe document paths. A rule uses an `allow` statement and a condition that must evaluate to true for the request.

## 4. Match a collection and distinguish operations

Example path pattern for task documents:

    match /tasks/{taskId} {
      allow read: if ...;
      allow create: if ...;
      allow update: if ...;
      allow delete: if ...;
    }

`{taskId}` matches one path segment. `read` combines get and list; `write` combines create, update, and delete. Prefer separate permissions when operations need different conditions.

Important: rules do not automatically apply to every nested path unless a matching rule covers it. If a document has subcollections, add and test rules for those subcollection paths too.

## 5. Require authentication

The `request.auth` variable is null for an unauthenticated client. A basic signed-in check is:

    request.auth != null

When a user is signed in, `request.auth.uid` identifies their Firebase Authentication UID. Authentication answers “who is making this request?” Authorization answers “what may that identity do?” A signed-in user should not automatically be allowed to read or change every record.

## 6. Ownership rule for personal tasks

Suppose every task document contains an `ownerId` field. A simple ownership policy could be:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /tasks/{taskId} {
          allow read, delete: if request.auth != null
            && resource.data.ownerId == request.auth.uid;

          allow create: if request.auth != null
            && request.resource.data.ownerId == request.auth.uid;

          allow update: if request.auth != null
            && resource.data.ownerId == request.auth.uid
            && request.resource.data.ownerId == request.auth.uid;
        }
      }
    }

For reads and updates, `resource.data` is the existing document. For creates and the proposed result of updates, `request.resource.data` is the incoming document. Checking ownership in both places prevents a user from changing someone else's document or transferring their own task to another owner through an update.

To query personal tasks, constrain the query to the authenticated UID, such as `where("ownerId", "==", auth.currentUser.uid)`. The rule still enforces access; the query condition makes the request compatible with the rule.

## 7. Validate fields and types

Rules can validate incoming document shape and values. Example create condition for a small task document:

    allow create: if request.auth != null
      && request.resource.data.ownerId == request.auth.uid
      && request.resource.data.keys().hasOnly(
        ['ownerId', 'title', 'done', 'createdAt']
      )
      && request.resource.data.keys().hasAll(
        ['ownerId', 'title', 'done']
      )
      && request.resource.data.title is string
      && request.resource.data.title.size() > 0
      && request.resource.data.title.size() <= 200
      && request.resource.data.done is bool;

This requires certain keys, rejects unexpected fields, and checks types and a string length. It can be extended to validate numeric ranges, allowed enum values, and timestamps. Validate data at the boundary even if the UI already validates it.

For updates, validate the entire resulting document when needed. Restrict which fields can change:

    allow update: if request.auth != null
      && resource.data.ownerId == request.auth.uid
      && request.resource.data.ownerId == resource.data.ownerId
      && request.resource.data.diff(resource.data)
        .affectedKeys().hasOnly(['title', 'done']);

This allows changing title and done but not ownerId or other fields. Add type and content checks for the changed fields as appropriate.

## 8. Deny by default

When no `allow` condition matches, the request is denied. Keep rules narrow and grant the minimum access the app needs. Avoid a broad rule such as:

    allow read, write: if true;

That rule allows unauthenticated clients to read and alter the matched data. Also be careful with date-based “temporary” rules: they can remain deployed after the deadline if nobody replaces them.

## 9. Test rules before deployment

Use the Firestore Emulator and rules unit testing tools to test both allowed and denied cases. Important cases include:

- An unauthenticated user cannot read or write private tasks.
- User A can read their own task.
- User A cannot read or modify User B's task.
- A user cannot create a task whose owner is another user.
- A user cannot change the owner field during update.
- Invalid types, missing fields, and unexpected fields are rejected.
- A query with the ownership filter succeeds; one without a compatible constraint is rejected.

Tests should use a mocked authenticated identity for client requests. An emulator admin context can seed test data, but admin calls bypass Security Rules, so do not use admin access for the request you intend to test.

An initial emulator setup can use:

    firebase emulators:start --only firestore

The emulator loads the rules file configured in the Firebase project settings. Ensure tests actually load the rules; an emulator with no intended rules can create a misleading result. Test against a disposable emulator project, not production data.

## 10. Common beginner mistakes

- **Thinking authentication means authorization.** Check which user owns or may access each document.
- **Relying on hidden UI elements.** Enforce access in Security Rules or backend authorization.
- **Assuming Rules filter a query's results.** They allow or reject the entire request.
- **Checking only the new owner field on update.** Also verify ownership of the existing document.
- **Leaving extra fields unchecked.** Attackers can add fields the UI never shows.
- **Assuming a parent rule protects subcollections.** Match nested document paths explicitly.
- **Using broad test-mode rules in production.** Deny by default and deploy intentional conditions.
- **Using Admin SDK in a rules test.** Admin bypasses Rules; use a client test context.
- **Deploying without negative tests.** Verify that forbidden actions really fail.

## Exercises with answers

### Exercise 1

What is the difference between authentication and authorization?

**Answer:** Authentication identifies who is making the request. Authorization decides what that identity is allowed to do.

### Exercise 2

Why does a query for all tasks fail if the rule allows users to read only documents they own?

**Answer:** The query could return another user's task, so Firestore cannot prove every possible result is authorized. Filter by the authenticated user's owner ID.

### Exercise 3

Why check both `resource.data.ownerId` and `request.resource.data.ownerId` during an update?

**Answer:** The existing owner check ensures the caller owns the current record. The incoming owner check prevents changing the record's owner as part of the update.

### Exercise 4

Do Admin SDK writes follow Firestore Security Rules?

**Answer:** No. Admin/server SDKs bypass Rules and use Google Cloud credentials and IAM. The server must perform authorization and validation itself.

### Exercise 5

Name four useful tests for an owner-only tasks rule.

**Answer:** Unauthenticated read denied; owner read allowed; another user read denied; owner change denied. Also test invalid data and query constraints.

## Coding challenge: secure a private notes collection

Write rules for `/users/{userId}/notes/{noteId}` so a signed-in user can read, create, update, and delete only their own notes. Notes need a nonempty text field up to 2,000 characters. For updates, do not allow changing `ownerId`.

### Sample solution

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /users/{userId}/notes/{noteId} {
          function isOwner() {
            return request.auth != null
              && request.auth.uid == userId;
          }

          allow read, delete: if isOwner();

          allow create: if isOwner()
            && request.resource.data.ownerId == userId
            && request.resource.data.text is string
            && request.resource.data.text.size() > 0
            && request.resource.data.text.size() <= 2000;

          allow update: if isOwner()
            && resource.data.ownerId == userId
            && request.resource.data.ownerId == userId
            && request.resource.data.text is string
            && request.resource.data.text.size() > 0
            && request.resource.data.text.size() <= 2000
            && request.resource.data.diff(resource.data)
              .affectedKeys().hasOnly(['text', 'updatedAt']);
        }
      }
    }

This is a teaching example, not a substitute for testing your complete schema. Add any allowed note fields intentionally, validate timestamps where needed, and write tests for both owner and non-owner contexts in the Emulator Suite.

## Key takeaways

- Security Rules protect client SDK requests; server SDKs use IAM and backend checks.
- `request.auth` identifies the signed-in caller; ownership checks authorize actions.
- Validate fields and types, and restrict which fields may change.
- Rules reject unauthorized queries; they do not filter returned documents.
- Test allowed and denied cases in the Emulator Suite before deploying.

## References

- [Firestore Security Rules](https://firebase.google.com/docs/firestore/security/get-started)
