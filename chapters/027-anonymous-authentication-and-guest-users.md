# Chapter 027: Anonymous Authentication and Guest Users

Anonymous Authentication gives a signed-out visitor a temporary Firebase identity. This can let someone try an app feature that needs a signed-in identity before creating a permanent account. The temporary account can later be linked to a permanent sign-in method so the user can keep their data.

## Learning goals

After this chapter, you can:

- Explain what an anonymous Firebase user is and is not.
- Enable anonymous sign-in and create a temporary user.
- Store guest data under the temporary UID.
- Link a permanent credential to the existing user.
- Plan what to do if linking fails or the credential belongs to another account.

## Anonymous user is still an authenticated user

An anonymous account has a Firebase UID and can be authenticated to Firebase products. Security Rules can therefore grant it limited access, such as creating a private draft or saving a cart.

Anonymous authentication does not mean that the visitor's real-world identity is known. It also does not mean that all app data should be public. Define rules for what the temporary user can read and write.

Example:

    carts/{uid}/items/{itemId}

The rules should verify that the current authenticated UID matches the cart UID.

## Enable anonymous sign-in

Enable the Anonymous provider in the development project's Authentication settings. Confirm the intended project before enabling it. Then sign in from a client when the user starts a feature that requires an authenticated identity:

    import { getAuth, signInAnonymously } from "firebase/auth";

    const auth = getAuth();
    const result = await signInAnonymously(auth);
    const guestUser = result.user;
    console.log("Temporary UID:", guestUser.uid);

Do not log additional personal data. Use the returned UID to associate the guest's app data and let rules enforce ownership.

## Persist the guest's work

Save guest data using the anonymous user's UID. When the SDK restores the same anonymous session, it can access the data that rules allow for that UID. If the app deletes the anonymous account or the user switches accounts, guest data may become inaccessible or orphaned; define a retention and cleanup policy.

Do not store data only in local variables if the user expects it to survive restarting the app. Also do not claim the data is backed up unless the storage workflow actually provides that behavior.

## Link a permanent credential

When the guest chooses to register, link the new credential to the current anonymous user instead of signing in as a separate account. This preserves the UID and lets the same account continue to access its existing data.

Simplified email/password example:

    import {
      EmailAuthProvider,
      getAuth,
      linkWithCredential
    } from "firebase/auth";

    const auth = getAuth();
    const guestUser = auth.currentUser;

    if (!guestUser || !guestUser.isAnonymous) {
      throw new Error("A guest account is not active.");
    }

    const credential = EmailAuthProvider.credential(email, password);
    const result = await linkWithCredential(guestUser, credential);
    const permanentUser = result.user;

The user keeps the same Firebase account identity when linking succeeds. Provider-specific flows may create a credential differently; follow the provider's current guide.

## Handle linking failures

Linking can fail, for example, if the credential is already attached to another Firebase account. Do not delete the guest data automatically or merge records based only on a matching email address.

A safe recovery plan should:

1. Explain that this sign-in method is already used by another account.
2. Ask the user to authenticate with the existing account.
3. Decide whether guest data should be merged, copied, or kept separate.
4. Verify that the user controls both accounts or the guest session before moving data.
5. Make the migration idempotent so retries do not duplicate records.

Account linking and data migration need intentional design. More provider linking patterns are covered later in this course.

## Cleanup and retention

Some Firebase Authentication configurations can offer automatic cleanup for old anonymous accounts. Availability depends on project configuration, and eligible accounts may be deleted. Do not use this as the only cleanup plan for associated Firestore or Storage data. Define how app data is retained or removed when a guest account expires, and inform users if guest data may be lost.

## Example: guest shopping cart

1. Visitor opens the app and adds an item.
2. The app creates an anonymous Firebase account.
3. The cart is stored under the guest UID.
4. The visitor chooses “Create account.”
5. The app links an email or provider credential to the current user.
6. The cart remains associated with the same UID.

If instead the app calls a normal sign-in method that switches to a different existing account, the new account may not own the guest cart. Explicit linking or a controlled data migration is needed.

## Exercise 1: guest or public?

A visitor has not created a password but the app has signed them in anonymously. Are their cart records public?

### Answer

No. The account is authenticated with a temporary UID. Rules should still make the cart private to that UID.

## Exercise 2: choose link or sign in

A guest has saved a draft and now wants to create an email/password account. Should the app link the credential to the current guest user or sign in to a new account immediately?

### Answer

Link the credential to the current guest user when the goal is to preserve that guest's UID and draft. If the credential already belongs to another account, handle the conflict and any data migration explicitly.

## Coding challenge: protect guest data

Write a three-step rule-testing plan for a guest cart. Include a successful access case and a denied case for another anonymous account.

### One possible solution

1. Sign in anonymously as Guest A and create a cart record under Guest A's UID; expect success.
2. Read the same cart as Guest A; expect success.
3. Sign in as Guest B and try to read or edit Guest A's cart; expect denial.

Also test that signed-out access is denied and that account linking keeps access to the original cart.

## Quick review

- Anonymous users have Firebase identities, but their real-world identity is unknown.
- Use UID-based rules to protect guest data.
- Link a permanent credential to preserve the guest account identity.
- Handle existing-account conflicts and data migration carefully.
- Plan guest-data retention even when optional automatic cleanup is enabled.

## Check your understanding

1. Does anonymous sign-in mean a user's data should be public? **No.** Protect it with ownership rules.
2. What is the benefit of linking rather than signing into a new account? **The user can keep the current UID and associated guest data.**
3. Should the app delete guest data immediately when linking fails? **No.** Explain the conflict and follow a deliberate recovery or migration flow.

## References

- [Anonymous authentication](https://firebase.google.com/docs/auth/web/anonymous-auth)
