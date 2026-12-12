# Chapter 028: Link, Unlink, and Manage Provider Accounts

One person may want to sign in with more than one method, such as email/password and Google. Firebase can link multiple provider credentials to one Firebase user account. When linking succeeds, the methods refer to the same Firebase UID and the same app data.

## Learning goals

After this chapter, you can:

- Explain the difference between linking and signing into a separate account.
- Link an email/password credential or federated provider to a signed-in user.
- Inspect the providers linked to a user.
- Unlink a provider without unexpectedly locking the user out.
- Plan a safe response when a credential already belongs to another account.

## Linking versus signing in

- **Link:** add a sign-in method to the currently signed-in Firebase user. The UID stays the same.
- **Sign in:** authenticate as the Firebase account associated with the supplied credential. The current user may change.

Linking is useful when a guest user has saved data and wants to create a permanent account. It is also useful when a user wants a backup sign-in method. Signing in as a different account does not automatically merge the previous account's data.

## Link email/password to the current account

The user must already be signed in, then provide a new email and password:

    import {
      EmailAuthProvider,
      getAuth,
      linkWithCredential
    } from "firebase/auth";

    const auth = getAuth();
    const user = auth.currentUser;
    if (!user) throw new Error("Sign in before linking an account.");

    const credential = EmailAuthProvider.credential(email, password);
    const result = await linkWithCredential(user, credential);
    console.log("Linked to UID:", result.user.uid);

Do not log the password or credential object. The account is updated only if the credential is available and valid.

## Link Google to the current account

For a web app, use a linking flow rather than calling a normal sign-in method:

    import {
      GoogleAuthProvider,
      getAuth,
      linkWithPopup
    } from "firebase/auth";

    const auth = getAuth();
    const user = auth.currentUser;
    if (!user) throw new Error("Sign in before linking a provider.");

    const result = await linkWithPopup(user, new GoogleAuthProvider());
    console.log("Linked to UID:", result.user.uid);

On mobile web, a redirect flow may be more suitable. Follow current platform-specific best practices.

## Inspect linked providers

The current user object includes provider information. A settings page can show the user which methods are linked and let them add another:

    const linkedProviderIds =
      auth.currentUser?.providerData.map((provider) => provider.providerId) ?? [];

    if (linkedProviderIds.includes("google.com")) {
      showGoogleConnected();
    }

The displayed state should be based on the current authenticated user, not a client-controlled profile field.

## Unlink a provider carefully

Unlinking removes one sign-in method from the Firebase account. The user may no longer sign in with that method. Before unlinking:

1. Require the user to be signed in.
2. Explain what access will change.
3. Confirm another usable sign-in method is available.
4. Reauthenticate if the operation requires recent authentication.
5. Unlink using the provider ID and verify the result.

Example:

    import { getAuth, unlink } from "firebase/auth";

    const user = getAuth().currentUser;
    if (!user) throw new Error("Sign in before changing providers.");

    const providerIds = user.providerData.map((provider) => provider.providerId);
    if (providerIds.length <= 1) {
      throw new Error("Add another sign-in method before removing this one.");
    }

    await unlink(user, "google.com");

The provider ID depends on the provider. If the user signs in again with an unlinked provider, Firebase may create a separate user account rather than reconnecting the old one automatically. Make the consequence clear.

## Credential already in use

Linking fails if the credential is already attached to another Firebase user. This is a data ownership decision, not a harmless retry. A safe application may ask the user to authenticate with the existing account, then perform an explicit, validated merge or leave the accounts separate.

Before merging:

- Verify control of the relevant accounts.
- Decide how duplicate or conflicting records are handled.
- Preserve audit history when appropriate.
- Make the migration idempotent so retries do not duplicate data.
- Avoid merging based only on matching email text from the client.

## Reauthentication

Changing sensitive account settings may require the user to prove their identity again. If the SDK reports that a recent login is required, ask the user to reauthenticate through a supported provider flow and retry the operation. Do not collect a password unless the selected flow requires it, and never log it.

## Example: upgrade a guest account

1. Visitor uses an anonymous Firebase account and saves a shopping cart.
2. Visitor chooses to register with email/password.
3. The app links the new credential to the current anonymous user.
4. If linking succeeds, the cart remains under the same UID.
5. If the credential is already in use, the app explains the conflict and offers a deliberate recovery path.

## Exercise 1: choose link or sign-in

A signed-in user with UID guest-1 has drafts and chooses to add Google sign-in. Should the app call a normal sign-in method or a link method?

### Answer

Use a link method so the Google credential attaches to the currently signed-in account and the UID remains guest-1. A regular sign-in could switch to another account and leave the drafts behind.

## Exercise 2: avoid lockout

A user has only Google linked and asks to unlink Google. What should the app do before proceeding?

### Answer

Explain that removing Google may remove their only way to sign in. Ask them to add and verify another supported sign-in method first, then reauthenticate if needed and unlink only after confirming the alternate method is linked.

## Coding challenge: handle a collision

Write a safe high-level recovery plan for a guest who tries to link an email credential that already belongs to another Firebase account.

### One possible solution

1. Keep the guest session and its data intact.
2. Tell the user that the credential is already associated with an account without exposing private account details.
3. Ask the user to sign in with the existing account.
4. After confirming control, ask whether to merge guest data into that account.
5. Validate record ownership and deduplicate data in trusted code.
6. Preserve an error/retry path if the user cancels.

## Quick review

- Linking adds a provider to the existing Firebase user; signing in can switch accounts.
- Linked methods share the same UID when linking succeeds.
- Check credential-collision errors and do not merge automatically.
- Before unlinking, prevent account lockout and communicate the effect.
- Use reauthentication for sensitive changes when required.

## Check your understanding

1. What stays the same after successful linking? **The Firebase user's UID.**
2. Does matching email text prove two accounts should be merged? **No.** Verify account control and define a safe migration.
3. Why check for another linked provider before unlinking? **To avoid removing the user's only sign-in path.**

## References

- [Manage users and link providers](https://firebase.google.com/docs/auth/web/account-linking)
