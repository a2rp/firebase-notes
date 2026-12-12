# Chapter 041: Firestore Rules for Authentication, Validation, and Ownership

## What you will learn

Chapter 040 introduced rules syntax. This chapter practices common authorization patterns: signed-in users, document owners, verified accounts, staff roles, field validation, and team membership. These examples are templates to adapt and test, not universal production policies.

## 1. Authentication is the starting point

For Firebase client requests, `request.auth` is null when the caller is not signed in. A signed-in check is:

    request.auth != null

Use `request.auth.uid` to compare against a user ID in the document path or data. Avoid authorization based on display name, email text entered by a user, or a value supplied in the request body without verification.

## 2. Prefer ownership in the path when it fits

For private user-owned records, a path such as:

    users/{userId}/notes/{noteId}

makes the ownership relationship explicit. A simple owner predicate is:

    function isOwner(userId) {
      return request.auth != null
        && request.auth.uid == userId;
    }

    match /users/{userId}/notes/{noteId} {
      allow read, write: if isOwner(userId);
    }

This is a starting point only. It allows the owner to write any document shape, so add validation and separate read/create/update/delete rules as needed. Path structure helps express ownership, but it does not validate every field automatically.

## 3. Owner fields in a shared collection

If records live in a shared top-level collection, store a stable owner ID:

    match /notes/{noteId} {
      allow read, delete: if request.auth != null
        && resource.data.ownerId == request.auth.uid;

      allow create: if request.auth != null
        && request.resource.data.ownerId == request.auth.uid;

      allow update: if request.auth != null
        && resource.data.ownerId == request.auth.uid
        && request.resource.data.ownerId == resource.data.ownerId;
    }

For a query, constrain the owner field to the current user's UID. The rules still enforce the permission.

## 4. Require verified email for sensitive actions

Authentication tokens may include identity information such as email verification state. A rule can require a verified email for an operation:

    allow create: if request.auth != null
      && request.auth.token.email_verified == true;

This should be used only when the product actually requires email verification. An email address is not a permanent authorization role, and changing account providers or user settings can affect identity data. For sensitive permissions, verify the exact token claim and refresh/propagation behavior for the chosen Auth configuration.

## 5. Roles and custom claims

Custom claims can represent trusted roles such as `admin`, but only trusted server-side code should set them. Never let a client write its own role field and then trust that field as proof of admin access.

Conceptual rule:

    function isAdmin() {
      return request.auth != null
        && request.auth.token.admin == true;
    }

    match /moderationQueue/{itemId} {
      allow read, update: if isAdmin();
    }

The backend that assigns the claim needs strict authorization and audit practices. Claims are carried in auth tokens, so updates may not be visible to an already-issued token immediately; clients may need a refreshed token. Do not fall back to a user-controlled document field when a trusted claim is absent.

## 6. Membership-based access

For team data, a user may access records only if they are a team member. One possible model stores membership documents:

    teams/{teamId}/members/{userId}
    teams/{teamId}/documents/{documentId}

A rule can look up the membership record:

    function isTeamMember(teamId) {
      return request.auth != null
        && exists(
          /databases/$(database)/documents/teams/$(teamId)/members/$(request.auth.uid)
        );
    }

    match /teams/{teamId}/documents/{documentId} {
      allow read: if isTeamMember(teamId);
    }

Database lookups inside rules count toward access-call limits and may incur reads. Keep the number of dependent lookups small. Carefully define how memberships are created, removed, and protected. A user must not be able to add themselves to a team unless that is an explicitly intended feature.

## 7. Validate shape and allowed fields

A create rule can require exact fields and basic types:

    function validNote(data) {
      return data.keys().hasAll(['ownerId', 'text', 'createdAt'])
        && data.keys().hasOnly(['ownerId', 'text', 'createdAt', 'pinned'])
        && data.ownerId is string
        && data.text is string
        && data.text.size() > 0
        && data.text.size() <= 2000
        && data.createdAt is timestamp
        && (!('pinned' in data) || data.pinned is bool);
    }

    allow create: if request.auth != null
      && request.resource.data.ownerId == request.auth.uid
      && validNote(request.resource.data);

This example permits `pinned` to be absent or boolean. Check the exact rules language operators and supported value methods for your rules version. Keep allowed keys narrow so unreviewed fields cannot be introduced.

## 8. Validate updates using the affected fields

An update rule can limit mutable fields and check the final values:

    allow update: if request.auth != null
      && resource.data.ownerId == request.auth.uid
      && request.resource.data.ownerId == resource.data.ownerId
      && request.resource.data.diff(resource.data)
        .affectedKeys().hasOnly(['text', 'pinned'])
      && request.resource.data.text is string
      && request.resource.data.text.size() <= 2000;

This prevents the user from changing `ownerId` and from adding other fields. If the application uses optional fields, write explicit rules for them. Validate the complete resulting data where needed, not only the values shown in the UI.

## 9. Query compatibility and private data

Rules are not filters. For an owner-only shared collection, a query should include a condition that guarantees the owner field matches the authenticated UID. A broad query with no owner filter may be rejected, even if the current database happens to contain only one user's notes.

Queries can only use the fields and constraints that prove access. Design the rules and query together, then test both expected success and denial. Do not weaken the rule because a query is inconvenient; reconsider the model or expose a safe server endpoint if the product requires a different access pattern.

## 10. Common mistakes

- **Trusting `ownerId` supplied by a client.** Compare it with the authenticated UID and prevent changing it later.
- **Using a role field writable by the user.** Use trusted custom claims or carefully protected membership data.
- **Assuming email verification means the user is an administrator.** Verification and authorization roles are separate facts.
- **Allowing every signed-in user to read a team.** Check membership for the specific team.
- **Ignoring document access-call limits.** Rule lookups are limited and can add read cost.
- **Validating only a few known fields.** Restrict allowed keys and validate types and lengths.
- **Using rules as a query filter.** Add query constraints that prove every result is allowed.
- **Testing only with admin context.** Admin bypasses rules; test using ordinary authenticated clients.

## Exercises with answers

### Exercise 1

Why should an owner-only update rule check both the old and new owner IDs?

**Answer:** The old owner check confirms the caller owns the existing record; the new owner check prevents transferring it to an arbitrary owner during the update.

### Exercise 2

Who should set an `admin` custom claim?

**Answer:** Trusted server-side code with strict authorization. A client must not be able to grant itself the claim.

### Exercise 3

Does verified email automatically mean a user can moderate all content?

**Answer:** No. Email verification confirms an identity attribute; a separate authorization role is required for moderation.

### Exercise 4

Why can a membership lookup in a rule be expensive or constrained?

**Answer:** Rule document lookups count against access-call limits and can incur reads. Keep them limited and test real operations.

### Exercise 5

Why does a private collection query need an owner filter even when Rules check ownership?

**Answer:** Firestore Rules are not filters. The query must guarantee all possible results meet the rule condition or the whole request is rejected.

## Coding challenge: team issue tracker

Propose a rule policy for `/teams/{teamId}/issues/{issueId}`. Members may read; only members may create with their UID as `reporterId`; only the reporter or a trusted admin may update; clients cannot change `teamId` or `reporterId`. Include the conditions you would test.

### Sample solution outline

    function signedIn() {
      return request.auth != null;
    }

    function isMember(teamId) {
      return signedIn() && exists(
        /databases/$(database)/documents/teams/$(teamId)/members/$(request.auth.uid)
      );
    }

    function isAdmin() {
      return signedIn() && request.auth.token.admin == true;
    }

    match /teams/{teamId}/issues/{issueId} {
      allow read: if isMember(teamId);
      allow create: if isMember(teamId)
        && request.resource.data.teamId == teamId
        && request.resource.data.reporterId == request.auth.uid;
      allow update: if isMember(teamId)
        && (resource.data.reporterId == request.auth.uid || isAdmin())
        && request.resource.data.teamId == resource.data.teamId
        && request.resource.data.reporterId == resource.data.reporterId;
    }

Add explicit field shape and type checks before using this. Test unauthenticated access, non-member access, member read, reporter update, another member update, admin update, and attempts to change either protected field. Define how memberships and admin claims are granted through trusted processes.

## Key takeaways

- Use authenticated identity to establish ownership; never trust a client-provided role.
- Use protected custom claims for trusted roles and membership records for team access.
- Validate allowed keys, field types, lengths, and immutable fields.
- Design queries to satisfy rules; rules do not trim unauthorized results.
- Test both successful and denied cases with the Emulator Suite.

## References

- [Firestore Rules conditions](https://firebase.google.com/docs/firestore/security/rules-conditions)
