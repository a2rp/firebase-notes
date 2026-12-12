# Chapter 029: Admin SDK User Management and Custom Authentication

The Firebase Admin SDK provides privileged Authentication operations for trusted server code. It can create or update users, verify Firebase ID tokens, manage custom claims, and create custom tokens for systems that already have their own identity provider.

## Learning goals

After this chapter, you can:

- Explain why Admin SDK code belongs on a trusted server.
- Create or update a Firebase user with the Admin SDK.
- Verify a Firebase ID token received by a backend.
- Distinguish custom tokens, ID tokens, and custom claims.
- Design a safe custom-authentication flow.

## Use the Admin SDK only in trusted code

Admin SDK credentials represent a privileged service identity. Never bundle them in a browser, mobile app, game client, public example, or source repository. A client could extract a key and use its authority outside the intended UI.

Prefer a managed identity or Application Default Credentials in supported Google environments so you do not need to download and distribute long-lived private keys. If a service-account key is required for a specific environment, store it in a secure secret manager, restrict access, and rotate it according to policy.

Admin/server database libraries often bypass Firebase Security Rules and rely on IAM. Your server must validate each request and enforce user-level authorization itself.

## Manage users

The Admin SDK can create, retrieve, update, disable, and delete Authentication users. These operations are for a trusted administrative workflow, not for an unauthenticated public endpoint.

Illustrative Node.js example:

    import { getAuth } from "firebase-admin/auth";

    async function createManagedUser(email, displayName) {
      const userRecord = await getAuth().createUser({
        email,
        displayName,
        emailVerified: false,
        disabled: false
      });
      return userRecord.uid;
    }

Before calling this function from a server endpoint, authenticate the caller, check that they have permission to create an account, validate inputs, and apply rate limits. Do not let a public client choose privileged fields such as emailVerified or custom claims.

## Verify an ID token from a client

When a signed-in Firebase client calls your backend, it can send a Firebase ID token. The backend verifies the token with the Admin SDK before using its UID:

    import { getAuth } from "firebase-admin/auth";

    async function identifyRequest(idToken) {
      const decoded = await getAuth().verifyIdToken(idToken);
      return decoded.uid;
    }

In a real web server, read the token from an Authorization header such as Bearer, reject missing or invalid tokens, and check authorization for the requested resource. Do not trust a UID sent as an ordinary request field. Token verification establishes the identity; application logic still decides whether that user may perform an action.

The Admin SDK's ID-token verification is intended for Firebase ID tokens issued to clients. It is not the method for validating a custom token that your server created.

## Custom tokens for a legacy identity system

Custom authentication is useful when an application already has a trusted user database or identity system that Firebase does not directly integrate with. The server authenticates that user in the existing system, maps them to a stable Firebase UID, and creates a Firebase custom token. The client exchanges that custom token through its Firebase Authentication SDK to obtain a Firebase user session.

Illustrative flow:

    Existing sign-in system
        -> trusted backend verifies credentials
        -> Admin SDK creates Firebase custom token for stable UID
        -> client signs in with that custom token
        -> Firebase issues normal client session tokens

Custom tokens are bearer credentials. Return them only to the authenticated client over HTTPS, do not log them, and do not allow a client to request a token for an arbitrary UID. The backend must make the identity mapping decision.

## Custom claims for access roles

Custom claims are small trusted attributes, often used for roles such as admin or moderator. Set them only from a trusted server process after checking the source of authority:

    await getAuth().setCustomUserClaims(uid, { admin: true });

Rules or backend code can inspect verified claims to make authorization decisions. Keep claims small and avoid storing personal data or large application profiles in them. Claims become visible in refreshed ID tokens; a client may need to refresh its token before the new value appears.

Example policy idea:

    if verified token contains admin == true:
        allow the protected administrative operation
    otherwise:
        deny

Do not treat a client-editable database field named admin as equivalent to a trusted custom claim.

## Example: protect an admin endpoint

1. Client sends its Firebase ID token to the server.
2. Server verifies the token and gets the UID and claims.
3. Server checks that the required claim is present.
4. Server validates request parameters and performs only the authorized action.
5. Server records a safe audit event.

If the token is invalid, expired, or belongs to another Firebase project, reject the request. Do not accept a UID or role from the request body as the authority.

## Common mistakes

- Including service-account credentials in a client bundle.
- Assuming Admin SDK requests are restricted by Firestore rules.
- Trusting a client-submitted UID instead of verifying an ID token.
- Confusing a custom token with an ID token.
- Giving users a custom claim based on a request parameter they control.
- Storing large user profiles in claims.
- Creating custom tokens for arbitrary UIDs.

## Exercise 1: identify the token

Match the item to its purpose.

1. A Firebase client sends a signed token to your API after sign-in.
2. A trusted backend creates a token so a legacy account can sign in to Firebase.
3. A small trusted role value included in a user's verified ID token.

### Answers

1. Firebase ID token.
2. Firebase custom token.
3. Custom claim.

## Exercise 2: inspect a risky endpoint

An endpoint accepts a UID and admin flag from a browser and uses Admin SDK to delete a user. What is wrong?

### Answer

The endpoint trusts client-controlled identity and role values while using privileged Admin authority. It must verify the caller's ID token, check trusted authorization such as a verified claim or server-side role, validate the operation, and restrict which account can be deleted. Never take admin=true from the request body as proof.

## Coding challenge: outline a legacy sign-in bridge

Design a safe flow for a company that already has a user directory and wants those users to access Firebase data. Include the server's responsibility and what the client receives.

### One possible solution

1. Client submits existing-system credentials over HTTPS to the company's backend.
2. Backend validates the credentials with the existing identity system.
3. Backend maps the authenticated account to a stable, unique Firebase UID.
4. Admin SDK creates a custom token for only that UID.
5. Backend returns the token to that authenticated client without logging it.
6. Client exchanges the token with Firebase Authentication and uses Firebase SDKs.
7. Firebase Security Rules use the authenticated Firebase UID and any trusted claims to protect data.

## Quick review

- Admin SDK has privileged authority and stays on trusted servers.
- Verify client ID tokens before relying on their UID or claims.
- Custom tokens bridge a trusted external identity system into Firebase sign-in.
- Custom claims are set by trusted code and should remain small.
- Authorization must be checked explicitly, especially when Admin SDK bypasses product rules.

## Check your understanding

1. Does verifying an ID token automatically authorize every API operation? **No.** Check whether the identified user may perform the requested action.
2. Is a custom token the same as an ID token? **No.** A custom token is exchanged by the client to obtain a Firebase session.
3. Who should set an admin claim? **A trusted administrative backend after validating the role assignment.**

## References

- [Admin SDK user management](https://firebase.google.com/docs/auth/admin/manage-users)
