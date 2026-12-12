# Chapter 023: Email and Password Authentication

Email and password sign-in lets a user create an account with an email address and password, then sign in again with those credentials. Firebase Authentication handles credential verification and account identity; your app still needs forms, validation, error handling, recovery flows, and access rules for user data.

## Learning goals

After this chapter, you can:

- Enable email/password sign-in for a Firebase project.
- Create an account and sign in with the modular web SDK.
- Validate form input without pretending client checks are security.
- Handle common sign-in errors in a user-friendly way.
- Sign out and use Authentication state in the interface.

## Enable the provider

In the development Firebase project's Authentication settings, enable Email/Password. Verify the selected project ID before saving. If the provider is disabled, attempts to create or sign in with a password may fail even when the JavaScript code is correct.

Keep email-link sign-in distinct from password sign-in; they are related options but have different user flows and setup.

## Validate input for usability

The client can check that fields are present and that a password meets the application's chosen minimum. This helps users correct mistakes before sending a request. It does not replace Firebase's validation or a secure server-side policy.

Do not:

- Store passwords in a database document.
- Log passwords or authentication request bodies.
- Send passwords to your own server unless you intentionally operate a secure authentication architecture.
- Display detailed account-existence errors if that would expose private information.

Let Firebase Authentication handle password credential storage and verification.

## Create an account

The following modular JavaScript example assumes Firebase has already been initialized and email/password is enabled:

    import {
      createUserWithEmailAndPassword,
      getAuth
    } from "firebase/auth";

    const auth = getAuth();

    async function createAccount(emailInput, password) {
      const email = emailInput.trim();
      if (!email || password.length < 8) {
        throw new Error("Enter a valid email and a longer password.");
      }

      const credential = await createUserWithEmailAndPassword(
        auth,
        email,
        password
      );

      return credential.user.uid;
    }

The length check is only an example of user-interface validation. Follow current Authentication requirements and your application's password policy. Do not invent requirements that users cannot understand.

## Sign in

    import { getAuth, signInWithEmailAndPassword } from "firebase/auth";

    const auth = getAuth();

    async function signIn(emailInput, password) {
      const email = emailInput.trim();
      const credential = await signInWithEmailAndPassword(auth, email, password);
      return credential.user;
    }

On success, the Auth instance changes to a signed-in state. Observe that state for routing and UI updates rather than relying only on the return value of one button handler.

## Sign out

    import { getAuth, signOut } from "firebase/auth";

    const auth = getAuth();
    await signOut(auth);

After sign-out, clear or hide private screen state. Do not leave sensitive data visible merely because it remains cached in a component after the user has signed out. Backend rules still protect future requests.

## Handle errors

Common causes of failure include a disabled provider, invalid email input, weak password, incorrect credentials, network failure, and rate limiting. Error codes can vary by platform and configuration; inspect the current SDK documentation and map errors to clear messages.

    try {
      await signIn(email, password);
      showMessage("Signed in successfully.");
    } catch (error) {
      console.error("Sign-in failed:", error.code);
      showMessage("We could not sign you in. Check your details and try again.");
    }

Keep detailed diagnostics for development logs, but do not expose internal stack traces or credential values to users. Rate-limit repeated attempts in a way that respects the platform and product guidance.

## Email verification and recovery

An account may exist before the user verifies their email address. If your application requires a verified email for certain actions, check that state and enforce the requirement in trusted backend logic where necessary. A disabled button alone is not enforcement.

Provide a password-reset flow for users who forget their password. Do not ask a user to send their current password by email or support chat. Email verification and password reset are covered in the next chapter.

## Access app data safely

After sign-in, use the Firebase UID to associate data with the user. For example:

    tasks/{taskId}:
      ownerId: authenticatedUser.uid
      title: "Read chapter"

Firestore rules should verify that the authenticated UID matches the document owner and validate allowed changes. Never accept a client-supplied owner ID as proof that the user owns the record.

## Exercise 1: match the method

Which operation uses each method?

1. Create a new email/password account.
2. Sign in an existing email/password account.
3. End the current client session.

### Answers

1. createUserWithEmailAndPassword.
2. signInWithEmailAndPassword.
3. signOut.

## Exercise 2: fix the unsafe storage

A developer writes the entered password into a Firestore profile document so the user can “remember it.” What should change?

### Answer

Remove password storage from the profile. Firebase Authentication should handle password credentials. If a real password was exposed or stored insecurely, treat it as compromised, remove it, and follow an appropriate credential reset process. Never log or return the password.

## Coding challenge: add safe error handling

Write a registration handler that trims the email, checks for empty fields, creates an account, and reports a generic error without logging the password.

### Solution

    async function handleRegistration(emailInput, password) {
      const email = emailInput.trim();
      if (!email || !password) {
        showMessage("Enter both an email address and a password.");
        return;
      }

      try {
        const uid = await createAccount(email, password);
        showMessage("Account created.");
        return uid;
      } catch (error) {
        console.error("Account creation failed:", error.code);
        showMessage("We could not create the account. Check your details and try again.");
      }
    }

The handler does not print the password or raw input. The server-side Authentication service validates account creation, and the app should also observe sign-in state.

## Quick review

- Enable email/password before using the methods.
- Use Firebase Authentication methods to create, sign in, and sign out.
- Validate forms for usability; never store or log passwords.
- Handle provider, credential, network, and rate-limit errors without leaking secrets.
- Use UID-based ownership and backend rules to protect application data.

## Check your understanding

1. Should passwords be copied into Firestore? **No.** Let Firebase Authentication handle password credentials.
2. Does trimming an email address prove it belongs to the user? **No.** Use an email verification flow when that proof matters.
3. What protects private task data after sign-in? **Backend-enforced rules or trusted server authorization, not just the signed-in screen.**

## References

- [Password authentication](https://firebase.google.com/docs/auth/web/password-auth)
