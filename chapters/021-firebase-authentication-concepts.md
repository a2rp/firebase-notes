# Chapter 021: Firebase Authentication Concepts

Authentication helps an application establish who is signed in. Firebase Authentication supports account creation and sign-in methods across its supported platforms. Knowing a user's identity is useful, but it is only one part of security: authorization decides what that user may do.

## Learning goals

After this chapter, you can:

- Distinguish authentication from authorization.
- Explain Firebase user IDs, providers, and authentication state.
- Understand the purpose of ID tokens and refresh tokens.
- Observe sign-in state without assuming it is ready immediately.
- Avoid trusting client-provided identity claims without backend verification.

## Authentication versus authorization

- **Authentication:** “Who is this user?” A sign-in flow establishes an identity.
- **Authorization:** “What may this user do?” Rules or trusted backend logic enforce permissions.

Example: signing in proves that the requester has an authenticated account. It does not automatically permit that account to read another user's private document.

## Firebase user and UID

When a user signs in, the Authentication SDK exposes a user object. A key field is the user's **UID**, a unique identifier for that user within the Firebase project. Use the UID to connect app data to an authenticated account rather than using an email address as the permanent database key.

Example data shape:

    users/{uid}/profile
    tasks/{taskId} -> ownerId: uid

The UID is an identifier, not a secret password. A client can send an arbitrary UID in a request, so backend rules should compare the authenticated identity to the record's owner field.

## Sign-in providers

Authentication providers are ways a user proves control of an account or identity. Examples include email and password, phone, anonymous sign-in, and federated identity providers. A project can enable the methods needed by the app. Each method has setup requirements and user-experience tradeoffs.

Provider choice affects:

- Account recovery and support flows.
- User privacy and consent.
- Platform-specific configuration.
- Account linking if the same person uses multiple methods.
- Abuse risk, cost, or verification requirements.

Choose deliberately. Enabling a provider is not the same as designing a complete sign-in and account recovery experience.

## Authentication state

The SDK may restore a previous sign-in state after an app reload or process restart. The application should observe the SDK's state rather than reading a possibly uninitialized current-user value once and assuming it is final.

Typical user-interface states:

    initializing -> signed out -> signed in as UID
                 \-> error

For a web application, the modular SDK provides an observer:

    import { getAuth, onAuthStateChanged } from "firebase/auth";

    const auth = getAuth();
    const unsubscribe = onAuthStateChanged(auth, (user) => {
      if (user) {
        console.log("Signed in:", user.uid);
      } else {
        console.log("Signed out");
      }
    });

    // Call unsubscribe() when this observer is no longer needed.

Use the same configured Auth instance as the rest of the app. Avoid logging email addresses or other personal data unnecessarily. In a UI framework, connect and unsubscribe according to the component or application lifecycle.

## Tokens at a high level

Firebase Authentication can issue an **ID token** that securely represents a signed-in user to Firebase services or a backend that verifies it. The client SDK handles token refresh for normal Firebase client operations. Applications should not store a raw ID token in source code or treat a decoded token as verified on a server without cryptographic verification.

There are different token types:

- **Firebase ID token:** identifies a Firebase user and can carry claims.
- **Identity-provider token:** comes from a provider such as Google; its format and purpose depend on that provider.
- **Custom token:** created by a trusted custom authentication system so a client can sign in to Firebase.
- **Refresh token:** used by the SDK to obtain fresh ID tokens according to the session lifecycle.

Do not confuse a Firebase ID token with a provider access token or an Admin service-account credential. They grant different kinds of authority.

## Authentication is not a profile database

Firebase Authentication stores identity and sign-in related data. Your application may need a separate profile record for preferences, display settings, or other app-specific information. Avoid copying unnecessary sensitive data into the profile. Use the user's UID as the linkage key, and define who can read or update each profile field.

Example:

    {
      "displayName": "Sam",
      "theme": "dark",
      "createdAt": "server timestamp"
    }

Do not let a client set privileged fields such as isAdmin without a trusted process.

## Example: private task access

1. Alice signs in and receives a Firebase UID such as uid-alice.
2. The client creates a task with ownerId: uid-alice.
3. Firestore rules check that the signed-in UID equals the document owner.
4. Bob signs in with uid-bob and tries to read Alice's task.
5. The backend rule denies Bob even if he guesses the document ID.

The client uses identity to request access; the rule makes the final decision.

## Common mistakes

- Treating a successful sign-in as proof that every operation is allowed.
- Using an email address as a stable record key when UID is the right identity link.
- Reading the current user before authentication state restoration completes.
- Trusting a client-supplied uid or role field.
- Decoding a JWT on a server and trusting it without signature and claims verification.
- Storing provider tokens or private credentials in logs or public source code.

## Exercise 1: authentication or authorization?

Classify each question.

1. “Is this visitor signed in as UID abc123?”
2. “May this visitor edit task task-7?”
3. “Did the user successfully prove control of a Google account?”

### Answers

1. Authentication state.
2. Authorization decision.
3. Authentication through a federated provider.

## Exercise 2: find the unsafe field

A client can update a profile document containing displayName, theme, and isAdmin. Which field needs special protection and why?

### Answer

isAdmin must not be freely editable by the client. A user could grant themselves privileges. Set privileged claims or roles only through a trusted administrative process, and enforce them in backend rules or server code.

## Coding challenge: route based on auth state

Write a simple pseudocode flow that waits for Authentication initialization, then shows either a sign-in page or a private home page. Include one authorization note.

### One possible solution

    When auth observer reports initializing:
        show loading screen
    When auth observer reports no user:
        show sign-in screen
    When auth observer reports a user:
        show private home screen and request that user's data

    Note: Firestore/Storage rules must still check which resources this UID may access.

## Quick review

- Authentication establishes a user's identity; authorization controls actions and data.
- UID is a useful stable link between a user and app-owned data.
- Observe authentication state because it may be restored asynchronously.
- ID tokens, provider tokens, custom tokens, refresh tokens, and service-account credentials have different roles.
- Backend rules and trusted code must enforce access.

## Check your understanding

1. Does signing in as Alice grant access to Bob's notes? **No.** Authorization rules must decide access.
2. Is a UID a secret? **No.** It is an identifier; rules must not rely on its obscurity.
3. Should a backend trust a token just because it can decode it? **No.** Verify its signature and claims using the appropriate trusted library.

## References

- [Firebase Authentication](https://firebase.google.com/docs/auth)
