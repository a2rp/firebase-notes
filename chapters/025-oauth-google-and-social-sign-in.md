# Chapter 025: Google and Social Sign-in

Federated sign-in lets a user authenticate with an identity provider such as Google, Apple, GitHub, Microsoft, or another supported provider. Firebase Authentication exchanges the provider result for a Firebase user session, so the rest of the app can use Firebase identity and access rules.

## Learning goals

After this chapter, you can:

- Configure a federated provider in Firebase and its provider console.
- Sign a web user in with Google using a popup or redirect flow.
- Request only the data scopes the app needs.
- Handle cancellation and account conflicts.
- Keep provider credentials and tokens out of logs and source code.

## Configure the provider first

Before writing app code:

1. Enable the provider in the Firebase project's Authentication settings.
2. Complete any provider-console setup, such as client IDs, redirect URIs, or app verification.
3. Verify authorized domains and the project's web configuration.
4. Repeat the setup for staging and production projects as needed.

The exact provider requirements vary. Do not copy an OAuth secret or redirect URI from another app. Keep confidential provider secrets only in the trusted configuration that requires them.

## Google sign-in on the web

The Firebase JavaScript SDK can manage the Google sign-in flow:

    import {
      GoogleAuthProvider,
      getAuth,
      signInWithPopup
    } from "firebase/auth";

    const auth = getAuth();
    const provider = new GoogleAuthProvider();

    async function signInWithGoogle() {
      const result = await signInWithPopup(auth, provider);
      return result.user;
    }

The returned user is a Firebase Authentication user. The result may also contain a provider credential. Do not log access tokens or pass them to unrelated code. Request additional OAuth scopes only when the application needs the corresponding provider data.

## Popup or redirect?

- **Popup flow:** can keep the current page open, but browsers or devices may block popups.
- **Redirect flow:** leaves the page and returns after the provider flow; it is often preferred on mobile web, but production setup must account for browser storage and domain behavior.

The right flow depends on platform and browser behavior. Follow current redirect best practices for the app's hosting domain and test in browsers that block third-party storage. Do not ask users to weaken browser privacy settings as the default solution.

## Handle results and cancellation

A user may cancel, close a popup, deny consent, or encounter a network/configuration error. Keep cancellation separate from a sign-in failure that needs support. After success, rely on Firebase Auth's state observer to update the interface.

Example flow:

    try {
      const user = await signInWithGoogle();
      showWelcome(user.displayName ?? "Welcome");
    } catch (error) {
      if (error.code === "auth/popup-closed-by-user") {
        showMessage("Sign-in was cancelled.");
      } else {
        console.error("Provider sign-in failed:", error.code);
        showMessage("We could not complete sign-in. Please try again.");
      }
    }

Error codes can vary by flow and SDK version. Check the current reference for the exact errors your application handles.

## Account conflicts and linking

One person might first create an email/password account and later choose Google with the same email address. Depending on project settings, the sign-in may fail with an account-exists-with-different-credential error. Do not create two unrelated profiles automatically or silently discard data.

A careful flow can:

1. Ask the user to sign in with the existing method.
2. Verify control of that existing account.
3. Link the new provider credential to that Firebase user.
4. Confirm that the account now has both sign-in methods.

Detailed linking is covered in a later chapter. Never link accounts based only on a client-supplied email string.

## Use provider data appropriately

Provider sign-in may return profile information such as a display name or profile photo. Treat it as user-provided profile data that can change. Store only what the application needs, explain the use, and allow the user to update app-specific profile preferences.

Do not request contacts, calendar, or other extra permissions just because a provider makes them available. Request the narrowest scope that fulfills a clear feature.

## Example: add a sign-in button

    <button type="button" id="google-sign-in">
      Continue with Google
    </button>

    document
      .querySelector("#google-sign-in")
      .addEventListener("click", async () => {
        try {
          await signInWithGoogle();
        } catch (error) {
          handleProviderSignInError(error);
        }
      });

Use an accessible button label, prevent duplicate submissions while a flow is active, and let the Auth observer decide which screen to show after success.

## Exercise 1: identify the missing setup

The code calls Google sign-in, but Firebase reports that the operation is not allowed. What should you check?

### Answer

Check that Google is enabled as a provider in the correct Firebase project's Authentication settings. Also verify the provider's required OAuth configuration and the app's project/domain setup.

## Exercise 2: choose a scope

An app only needs a user's basic identity to sign them in. Should it request permission to read the user's contacts?

### Answer

No. Request only the basic sign-in information required. Additional scopes should be tied to a clear feature and explained to the user.

## Coding challenge: make sign-in cancellation safe

Write a function that starts Google popup sign-in, reports cancellation without treating it as a server failure, and handles other errors generically.

### Solution

    async function handleGoogleButton() {
      try {
        await signInWithGoogle();
      } catch (error) {
        if (error.code === "auth/popup-closed-by-user") {
          showMessage("You cancelled sign-in.");
          return;
        }
        console.error("Google sign-in error:", error.code);
        showMessage("Sign-in could not be completed. Try again.");
      }
    }

Do not log the full error object if it can contain sensitive data. The application should still observe the Firebase Auth state after success.

## Quick review

- Configure provider settings before implementing the client flow.
- Use popup or redirect based on platform and browser behavior.
- Request the minimum provider scopes.
- Handle cancellation, account conflicts, and configuration errors.
- Keep provider tokens and secrets private; use Firebase UID and backend rules for app data.

## Check your understanding

1. Does Google sign-in automatically make the user an administrator? **No.** Provider identity and application authorization are separate.
2. Should the app request every provider scope? **No.** Request only what the feature needs.
3. What should happen when a popup is closed by the user? **Return to a usable signed-out state and report cancellation clearly.**

## References

- [Google sign-in](https://firebase.google.com/docs/auth/web/google-signin)
