# Chapter 104: Cross-Product Security Rules and Access Control

## What you will learn

Firebase Security Rules define which client requests can read or write supported Firebase data. This chapter compares Cloud Firestore, Realtime Database, and Cloud Storage rules, introduces ownership checks, and explains testing.

## 1. Rules are server-enforced

Rules run at Firebase services when client SDKs access data. They are not UI filters. If a read is allowed, the caller can access the requested data even if the app hides it.

Start from deny-by-default: no matching allow rule means access is denied. Never deploy open rules just to make development easier.

## 2. Firestore ownership

A common model stores private records under a user's UID, such as users/{uid}/notes/{noteId}. Rules should require an authenticated request and match request.auth.uid to the UID in the path. On create, bind ownerUid to that UID; on update, verify both the existing and new owner values so a client cannot transfer ownership.

Illustrative Firestore rule:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /users/{uid}/notes/{noteId} {
          allow read, delete: if request.auth != null
                              && request.auth.uid == uid;
          allow create: if request.auth != null
                        && request.auth.uid == uid
                        && request.resource.data.ownerUid == uid;
          allow update: if request.auth != null
                        && request.auth.uid == uid
                        && resource.data.ownerUid == uid
                        && request.resource.data.ownerUid == uid;
        }
      }
    }

This is a learning pattern; add field/type/size validation for your schema.

## 3. Realtime Database

Realtime Database rules use a JSON-like tree, not Firestore syntax. Rules may inherit at parent paths, so a broad read/write permission can expose a whole subtree. Restrict paths by auth.uid and add validation for required fields, types, and allowed values.

Example policy in plain language: allow access under users/{uid} only when a signed-in caller's UID equals {uid}; validate required fields before writes.

## 4. Cloud Storage

Storage rules can inspect authenticated identity, path, metadata, and file size. Store private files under user-specific paths and validate content constraints. A client-provided MIME type is not proof that the bytes are a safe image or document; use server-side verification when file contents matter.

Example policy: allow authenticated upload to the caller's profile path, limit file size, permit expected content types, and allow reads only to the owner unless the resource is explicitly public.

## 5. Rules do not filter queries

Firestore rules are not row filters. A query must be constrained so every possible returned document satisfies the rule. If the query could return records owned by other users, Firestore rejects it rather than silently filtering those documents.

Design the data model and query together. Test the actual query shape using the same auth context as the app.

## 6. Admin SDK and server access

Server/Admin SDKs generally bypass Firebase Security Rules and use Google Cloud IAM credentials. Privileged functions must authenticate callers, authorize actions, validate input, and limit returned data. A collection's client rules do not automatically protect server code.

## 7. Validation beyond ownership

Rules should consider authentication, owner/path consistency, immutable fields, required names, value types and ranges, document/file size, permitted state transitions, and roles only when claims are trusted and correctly managed.

Keep rules readable. If authorization becomes complex, move the operation into a backend where it can be tested clearly, while maintaining least privilege.

## 8. Test rules in the Emulator Suite

For a private note, test that Alice can read her note, Bob and signed-out clients are denied, Alice cannot change the owner, and a valid note can be created by its owner.

Use the rules unit-testing library with the Firestore emulator for mocked auth contexts. Test against the exact rules file configured in firebase.json. Keep production data out of tests and review emulator warnings.

## 9. Common mistakes

- Using open rules that allow everyone to read/write.
- Assuming rules filter query results.
- Protecting the UI but not the data service.
- Forgetting Admin SDK bypasses rules.
- Letting clients edit owner or role fields.
- Using Firestore syntax for Realtime Database or Storage.
- Treating filename or MIME type as complete file validation.
- Deploying rules without tests for different users.

## 10. Exercises with answers

### Exercise 1

Alice runs a query that could return Alice's and Bob's private notes. Will Firestore return Alice's rows and filter Bob's?

**Answer:** No. Rules are not filters. The query must be constrained so all potential results are authorized.

### Exercise 2

Does a Firestore rule automatically protect an Admin SDK Cloud Function?

**Answer:** No. Admin SDK calls bypass Security Rules; the function must enforce authentication and authorization itself.

### Exercise 3

Why should a note's owner UID be immutable?

**Answer:** Otherwise a client could transfer ownership or make another user's data appear to belong to it. Validate old and new values on update.

### Exercise 4

What is a good starting posture for rules?

**Answer:** Deny by default and add narrow allow conditions for explicit paths and operations.

### Exercise 5

How do you test that a user cannot access another user's note?

**Answer:** In the emulator, create the note with Alice's auth context, attempt access with Bob's context, and assert that the request is denied.

## 11. Solved coding challenge: protect user profiles

**Challenge:** Let users access only their profile and prevent them from changing their UID or role.

**Solution:** Match profiles/{uid}; allow reads and deletes only when auth.uid equals uid. Allow create only for that user with a safe default role. On update, require the same UID and unchanged role, and allow only expected fields. Test owner success, other-user and signed-out denial, attempted self-admin grant, and malformed fields.

For administrator changes, use a trusted backend with verified role claims and audit logging. Never let a user set their own admin role through ordinary client writes.

## Chapter checklist

- [ ] I can describe rule differences across Firestore, Realtime Database, and Storage.
- [ ] I start closed and allow only specific principals and paths.
- [ ] I know rules do not filter Firestore queries.
- [ ] I protect Admin SDK operations with server-side authorization.
- [ ] I test allowed and denied cases in the Local Emulator Suite.

## References

- [Firebase Security Rules](https://firebase.google.com/docs/rules)
