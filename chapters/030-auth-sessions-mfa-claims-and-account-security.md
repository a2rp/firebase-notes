# Chapter 030: Sessions, MFA, Claims, and Account Security

After sign-in, an application must manage the user's session and protect sensitive operations. Firebase Authentication uses tokens to represent user identity. Multi-factor authentication, custom claims, reauthentication, and session revocation solve different security problems and should be used deliberately.

## Learning goals

After this chapter, you can:

- Explain the roles of ID tokens and refresh tokens.
- Revoke sessions after a security incident.
- Use custom claims for small, trusted authorization attributes.
- Understand multi-factor authentication at a high level.
- Require reauthentication for sensitive operations.

## Session tokens

After sign-in, Firebase Authentication provides a short-lived ID token and a refresh token used by the SDK to obtain updated ID tokens. Client SDKs normally manage this lifecycle. A backend should verify an ID token before trusting the user's UID or claims.

Tokens are bearer credentials: someone who steals a valid token may be able to act as the user. Do not log tokens, put them in URLs, or store them in a public repository. Use HTTPS for requests that carry tokens and follow the platform's session persistence guidance.

## Revoke sessions when needed

If a user reports a stolen device or a token leak is suspected, a trusted server can revoke the user's refresh tokens. Existing ID tokens may remain valid until they expire unless the backend or rules also checks revocation. Plan the user experience: the client may need to sign out and ask the user to authenticate again.

Revocation is not the same as deleting a user. It is a way to invalidate sessions and force reauthentication. Use a verified user identity and administrative permission before invoking it.

## Reauthentication for sensitive changes

Operations such as changing a password, changing an email address, or deleting an account may require a recent sign-in. If the SDK reports that the credential is too old, prompt the user to authenticate again through an appropriate provider, then retry the operation.

Do not ask for credentials through an insecure support channel. Do not collect passwords if a provider-based reauthentication flow can be used.

## Multi-factor authentication

Multi-factor authentication (MFA) asks the user to prove identity using more than one factor. Depending on project configuration and supported platform, Firebase Authentication with Identity Platform can provide MFA options such as SMS or time-based one-time passwords. Exact availability, setup, and billing requirements depend on the current product configuration.

MFA can reduce risk if a password is stolen, but it introduces enrollment, recovery, lost-device, and support flows. Plan:

- Which users must enroll and when.
- How a user adds or removes a second factor.
- How account recovery works if the factor is lost.
- How to prevent unauthorized factor removal.
- How verification messages and factor identifiers are protected.

Do not describe SMS as a perfect or phishing-proof factor. Select factors based on the risk and user population.

## Custom claims

Custom claims are small attributes set by a trusted server, often to represent a role or access level. Security Rules or backend code can use verified claims to make authorization decisions.

Good claim examples:

    admin: true
    supportAgent: true

Avoid storing a full user profile, sensitive personal data, or a large permission list in claims. Claims are carried in ID tokens and changes may not appear to a client until the token is refreshed. For frequently changing access, consider a server-side authorization store and an appropriate freshness strategy.

Never let a client set its own role field and trust it as an authorization claim.

## Example: protect an admin action

1. The client sends its Firebase ID token to an admin API.
2. The server verifies the token.
3. The server checks a trusted role claim or server-side permission record.
4. The server validates the action and target resource.
5. The server records a minimal audit event.
6. If the account is compromised, an authorized response can revoke sessions and review access.

Authentication answers who signed in. The server still must authorize the specific action.

## Example: response to a lost device

1. Verify the support requester's identity using the app's recovery procedure.
2. Revoke the user's sessions using a trusted administrative action.
3. Require a fresh sign-in and MFA where configured.
4. Review recent sensitive actions and offer account recovery support.
5. Avoid exposing session tokens in support logs.

This is a response pattern, not a replacement for an organization's incident process.

## Common mistakes

- Assuming that signing out on one device revokes every other session.
- Assuming token revocation invalidates every existing ID token immediately in every backend path.
- Putting tokens in URLs or logs.
- Treating custom claims as a place for profile data.
- Allowing a user to remove their only authentication factor without a recovery plan.
- Requiring MFA but providing no lost-factor recovery.
- Trusting a client field such as isAdmin.

## Exercise 1: choose the control

Which control best addresses each situation?

1. A user lost a phone with an active session.
2. Only moderators may hide a reported post.
3. A high-risk account should require another proof after password sign-in.

### Answers

1. Revoke sessions from trusted administrative code, then require reauthentication; review impact and account recovery.
2. Use verified custom claims or a trusted server-side permission check, enforced by rules or backend code.
3. Configure a supported MFA flow and test enrollment, challenge, and recovery.

## Exercise 2: stale role claim

An administrator removes a user's moderator claim, but the user's client still shows a moderation button. What should the backend do?

### Answer

The backend must verify current authorization according to its design and deny the moderation operation if the user no longer has permission. The UI can refresh the ID token or update its display, but the backend must not rely on a stale client screen.

## Coding challenge: write a security decision table

Create a table for ordinary users and moderators trying to read a public post, hide a reported post, and delete an account. Include where each decision should be enforced.

### One possible solution

| Actor | Action | Decision | Enforcement |
| --- | --- | --- | --- |
| Ordinary user | Read public post | Allow | Database rule or public read policy |
| Ordinary user | Hide reported post | Deny | Backend or database rule checks trusted moderator authority |
| Moderator | Hide reported post | Allow after validation | Verify token and role; validate report and post state |
| Ordinary user | Delete own account | Allow after recent authentication | Authentication operation plus server cleanup workflow |

## Quick review

- ID tokens identify a signed-in user; refresh tokens maintain the session.
- Revoke sessions from trusted code when required, and understand token freshness.
- MFA adds a factor but needs secure enrollment and recovery.
- Custom claims are small trusted authorization data, not profile storage.
- Reauthenticate for sensitive operations when required.

## Check your understanding

1. Is a client-side role value enough to authorize an admin action? **No.** Verify a trusted claim or permission on the backend.
2. Does MFA remove the need for secure recovery? **No.** Lost-factor recovery is part of the security design.
3. Should tokens be written to application logs? **No.** Treat tokens as sensitive bearer credentials.

## References

- [Multi-factor authentication](https://firebase.google.com/docs/auth/web/multi-factor)
