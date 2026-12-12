# Chapter 022: Enable and Configure Sign-in Providers

Firebase Authentication supports several ways for a person to sign in. Before a provider can be used by an app, it usually must be enabled in the Firebase project and configured with the provider's required settings. The app must also implement the correct user interface and handle success, cancellation, and errors.

## Learning goals

After this chapter, you can:

- Enable only the sign-in providers needed by an application.
- Identify common provider setup requirements.
- Separate provider configuration from app code.
- Plan a provider test matrix.
- Handle provider configuration errors safely.

## Provider configuration has two sides

Most provider integrations involve:

1. **Firebase project configuration:** enable the sign-in method and configure required project settings.
2. **Provider configuration:** create or configure an app with the identity provider, then enter any required client IDs, secrets, redirect URLs, or certificates into the appropriate settings.
3. **Application code:** initiate the platform-specific sign-in flow and pass the resulting credential to Firebase Authentication.
4. **Testing:** check success, cancellation, account conflicts, unavailable providers, and sign-out.

The exact settings depend on the provider and platform. Follow the current product-specific setup instructions rather than copying credentials or redirect URLs from another project.

## Choose providers based on user needs

Common methods include:

- Email and password.
- Email link sign-in.
- Phone number verification.
- Anonymous accounts.
- Federated identity providers such as Google, Apple, or GitHub, subject to platform support and setup.

Ask:

- Which method is easiest and accessible for the intended users?
- How will users recover an account?
- Can the same user later use another provider?
- What additional data will a provider share?
- Does the flow require app-domain or platform configuration?
- Could the method create cost, abuse, or support concerns?

Do not enable a provider simply because it is available. A smaller sign-in surface can be easier to test and support.

## Configure the provider

In the Firebase console, open the project's Authentication settings and enable the required provider. Some providers need additional setup in their own developer configuration, such as an OAuth client, authorized domain, redirect URI, or signing certificate. Copy values carefully and keep a secure record of any private provider secret.

Public client identifiers can be part of app configuration. A provider's private client secret must not be placed in a web or mobile client. Configure confidential credentials only in the secure server-side settings that require them.

The exact navigation labels can change. Verify the project ID before editing settings and make sure the provider is enabled in the correct environment.

## Add authorized domains and redirect settings

Web authentication flows often depend on the current application domain and approved redirect destinations. Add only domains that should be allowed. For local testing, configure the required development host in the appropriate project settings. For production, verify the exact hostname and HTTPS behavior.

If a provider redirects back to the app, both the provider configuration and Firebase project configuration must agree on the callback or redirect URI. A mismatch can produce errors such as a blocked domain or invalid redirect.

## App code and error handling

The provider setup only makes the method available. Your app still needs to:

- Show a clear sign-in button and explain what happens next.
- Start the correct sign-in flow for the platform.
- Handle user cancellation without treating it as a system failure.
- Handle network, configuration, and account-conflict errors.
- Avoid displaying raw internal errors or tokens.
- Update the interface from Authentication state.

Example decision flow:

    User selects “Continue with provider”
        -> start provider flow
        -> if cancelled: return to sign-in screen
        -> if successful: observe signed-in Firebase user
        -> if account conflict: offer a safe account-linking or recovery path

## Test matrix

Test at least:

| Test | Expected behavior |
| --- | --- |
| First-time sign-in | Firebase user account is created and app enters signed-in state. |
| Returning sign-in | Existing Firebase user is restored. |
| User cancels provider window | App returns to a usable signed-out state. |
| Provider not enabled | App shows a clear configuration error and does not pretend sign-in succeeded. |
| Invalid redirect or domain | The failure is logged for developers without exposing secrets to users. |
| Existing account uses another provider | App follows the account-conflict and linking design. |

Use test accounts and the development project. Do not test by exposing production provider secrets.

## Example: a web provider setup checklist

For a web application that offers Google sign-in:

1. Enable the provider for the development Firebase project.
2. Confirm any required provider client configuration.
3. Add the local development domain and production domain only when needed.
4. Implement the web SDK flow and observe Firebase Auth state.
5. Test a new account, returning account, cancellation, and configuration failure.
6. Repeat the configuration review for the production project before launch.

This checklist is generic; provider-specific steps may differ.

## Common mistakes

- Enabling a provider in development but not in production.
- Using a client ID or redirect URL from a different Firebase project.
- Forgetting to add a development or production domain to the right configuration.
- Putting an OAuth client secret in browser code.
- Treating a user cancellation as a fatal application error.
- Assuming that enabling Google or Apple sign-in automatically links existing accounts.
- Testing only the successful sign-in path.

## Exercise 1: find the missing step

The provider is enabled in Firebase, but web sign-in fails with an invalid redirect error. Name two settings to compare.

### Answer

Compare the redirect URI configured with the identity provider and the callback/redirect settings expected by the Firebase project. Also verify that the app's domain is authorized and that the web client uses the correct project configuration.

## Exercise 2: distinguish credentials

Which value must remain confidential: a public OAuth client ID or a provider client secret?

### Answer

The provider client secret must remain confidential and must not be embedded in a browser or mobile app. A public client ID is commonly included in client configuration, but it still needs correct domain and redirect restrictions.

## Coding challenge: design a provider test plan

Your app offers email/password and Google sign-in. Write four tests that cover more than the successful path.

### One possible solution

1. Create a new email/password account, then sign in again with it.
2. Sign in with a new Google account and verify a Firebase user is observed.
3. Cancel the Google flow and verify the app remains usable and signed out.
4. Test an email address already associated with a different provider and confirm the app offers its designed recovery or linking flow.

Also test that disabled providers and invalid domains produce useful errors without exposing tokens or credentials.

## Quick review

- Enable and configure the provider in the correct Firebase project.
- Provider setup, Firebase configuration, and app code must agree.
- Keep provider secrets out of client applications.
- Test cancellations, configuration errors, and account conflicts as well as success.
- Repeat the setup review for each environment.

## Check your understanding

1. Does enabling a provider implement the sign-in interface? **No.** The app must start and handle the flow.
2. Should an OAuth secret be shipped in a mobile app? **No.** Keep confidential values in trusted configuration.
3. Why test user cancellation? **It is a normal outcome that should return the app to a usable state.**

## References

- [Firebase Auth providers](https://firebase.google.com/docs/auth/web/start)
