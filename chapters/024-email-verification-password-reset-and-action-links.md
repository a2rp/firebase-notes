# Chapter 024: Email Verification, Password Reset, and Action Links

Email verification helps confirm that a user can receive messages at an email address. Password reset lets a user recover access without sharing their password with support staff. Both flows rely on secure action links and clear user guidance.

## Learning goals

After this chapter, you can:

- Send an email verification message to a signed-in user.
- Request a password reset for an email address.
- Handle email action links and return users to a useful screen.
- Avoid exposing whether an account exists.
- Explain when verification status must be enforced by a backend.

## Send an email verification message

After a user creates an email/password account, the web SDK can send a verification email:

    import { getAuth, sendEmailVerification } from "firebase/auth";

    const auth = getAuth();
    const user = auth.currentUser;

    if (user) {
      await sendEmailVerification(user);
      showMessage("Check your email for a verification link.");
    }

The application can customize the email template and localize messages through Authentication configuration. If the user clicks the link and returns to the app, refresh or reload the user's profile before relying on a newly changed verification status.

## Use verification status carefully

The user object has an email verification status. The interface can use it to guide the user, but a client-only screen check is not enough for sensitive operations. If verified email is a requirement for an operation, enforce that requirement in trusted backend logic or an appropriate security mechanism, and make sure the server sees a current, verified identity state.

Example UI decision:

    if (user.emailVerified) {
      showAccountFeatures();
    } else {
      showVerifyEmailPrompt();
    }

This is a user experience decision. Backend authorization remains necessary when verification protects valuable actions.

## Request a password reset

The signed-out user enters an email address, then the app requests a reset link:

    import { getAuth, sendPasswordResetEmail } from "firebase/auth";

    const auth = getAuth();

    async function requestReset(emailInput) {
      const email = emailInput.trim();
      if (!email) {
        showMessage("Enter your email address.");
        return;
      }

      await sendPasswordResetEmail(auth, email);
      showMessage("If an account can use this address, reset instructions will be sent.");
    }

A generic message helps avoid revealing whether an email address has an account. Firebase Authentication's email-enumeration protections can affect which errors are returned. Do not build a user experience that leaks account existence through message text or timing.

## Action links and continue URLs

Verification and reset emails contain action links. A continue URL can return a user to a specific part of the application after completing an action. Configure authorized domains and use a trusted destination. Do not accept an arbitrary redirect URL from user input; that can create an open-redirect risk.

Action handling can involve:

- Opening a web page or app.
- Checking the action code.
- Applying the action, such as confirming an email or resetting a password.
- Showing a success or expired-link screen.
- Asking the user to sign in again if needed.

Action codes are sensitive, short-lived credentials. Do not log them, include them in analytics, or store them longer than needed to complete the flow.

## Password reset is not password retrieval

The application should never retrieve or email the user's existing password. Password reset lets the user choose a new one after proving access through the configured recovery flow. Do not ask users to send passwords to support.

After a password change, the user may need to sign in again on other devices. Explain what happens and provide a clear path back into the app.

## Common errors and user messages

| Situation | User-facing response |
| --- | --- |
| Email field empty | Ask the user to enter an email address. |
| Reset request submitted | Say that instructions will be sent if the address is associated with an account. |
| Link expired or already used | Offer a way to request a fresh link. |
| Domain or redirect blocked | Show a general recovery message and record a safe diagnostic for developers. |
| Network failure | Ask the user to retry later without clearing their entered email unnecessarily. |

Keep internal error codes in development diagnostics, not raw stack traces in the interface.

## Example: full recovery journey

1. The user chooses “Forgot password?” on the sign-in screen.
2. The user enters an email address.
3. The app requests a reset email and shows a generic confirmation.
4. The user opens the trusted reset link.
5. The action handler validates and applies the reset action.
6. The user chooses a new password and receives a success message.
7. The user returns to the app and signs in with the new password.

Test the entire journey, including expired links, a second request, and a user who cancels.

## Exercise 1: improve the response

The app says: “No account exists for this email.” Why can this be a problem, and what is a safer message?

### Answer

It reveals whether a person has an account, which can expose private information. Say: “If an account can use this address, reset instructions will be sent.” Handle the request without confirming account existence.

## Exercise 2: decide where to enforce verification

The UI hides the “publish” button when the user's email verification status is false. Is that enough to protect the publish operation?

### Answer

No. A caller can bypass the UI and issue a request directly. The trusted backend or appropriate rules must enforce the verification requirement for the publish action.

## Coding challenge: implement a reset request

Write a web function that trims the email, returns early if it is empty, sends a password reset email, and shows a generic message. Do not log the email or password.

### Solution

    import { getAuth, sendPasswordResetEmail } from "firebase/auth";

    async function sendReset(emailInput) {
      const email = emailInput.trim();
      if (!email) {
        showMessage("Enter your email address.");
        return;
      }

      try {
        await sendPasswordResetEmail(getAuth(), email);
      } catch (error) {
        // Record only a safe error code for local diagnostics if appropriate.
        console.error("Reset request failed:", error.code);
      }

      showMessage("If an account can use this address, reset instructions will be sent.");
    }

The generic message is shown after either outcome so the interface does not reveal account existence. A production implementation should also handle network feedback and accessibility.

## Quick review

- Verification confirms access to an email address through an action link.
- Password reset lets the user set a new password; the old password is never retrieved.
- Use generic responses that do not expose account existence.
- Restrict continue URLs to trusted domains and do not log action codes.
- Enforce verification requirements for sensitive operations on the backend.

## Check your understanding

1. Should a password reset email contain the user's current password? **No.** It provides a secure flow to choose a new one.
2. Can an arbitrary user-provided continue URL be trusted? **No.** Use approved destinations to avoid unsafe redirects.
3. Is hiding a button sufficient to enforce verified email? **No.** Enforce the requirement in trusted backend logic.

## References

- [Email actions](https://firebase.google.com/docs/auth/web/manage-users)
