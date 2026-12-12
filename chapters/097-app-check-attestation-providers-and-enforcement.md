# Chapter 097: App Check Attestation Providers and Enforcement

## What you will learn

Firebase App Check helps a backend distinguish requests from registered app instances from some unauthorized clients. This chapter explains attestation providers, what App Check does and does not protect, debug tokens, monitoring, and a safe enforcement rollout.

## 1. The problem App Check addresses

A Firebase API key identifies a project/app configuration; it is not a secret credential. A malicious script can sometimes copy client configuration and attempt to call public app APIs outside your intended app. App Check adds an app/device attestation signal to requests for supported services.

App Check can reduce abuse from unauthorized clients, but it does not prove that a legitimate user is allowed to read a particular record. Continue to use Firebase Authentication, Security Rules, and backend authorization.

| Control | Main question |
| --- | --- |
| Authentication | Who is the caller? |
| Authorization/Security Rules | What may this caller access? |
| App Check | Does the request appear to come from an authorized app/device environment? |
| Rate limiting/abuse controls | How much use is allowed? |

Use these controls together.

## 2. Providers

The attestation provider depends on platform and environment. Current web setup supports providers such as reCAPTCHA Enterprise, and other provider choices vary by platform. Mobile platforms have their own app/device attestation options. There are also debug providers for local development/CI and custom providers for specialized systems.

Choose a provider based on supported client environments, user impact, reliability, and cost. Register each production app in the Firebase console, initialize App Check early in the client, and test all supported app versions before enforcing.

## 3. Web initialization example

Illustrative web modular setup with a built-in provider:

```js
import { initializeApp } from "firebase/app";
import { initializeAppCheck, ReCaptchaEnterpriseProvider } from "firebase/app-check";

const app = initializeApp(firebaseConfig);
const appCheck = initializeAppCheck(app, {
  provider: new ReCaptchaEnterpriseProvider("YOUR_PUBLIC_SITE_KEY"),
  isTokenAutoRefreshEnabled: true,
});
```

Use the provider and key configured for your Firebase project. A public site key is client configuration; service account credentials remain server-only. Initialize according to the SDK documentation so Firebase product requests include App Check tokens.

## 4. Debug provider: development only

Local development and CI may not pass production attestation. App Check offers debug providers/tokens for trusted test environments. A debug token is effectively a bypass credential for registered development use: keep it out of source control, restrict access, rotate/revoke it when exposed, and never compile a production release that uses the debug provider.

Safer workflow:

```text
Development build → debug provider with a restricted registered token
CI build → isolated debug token stored in the CI secret manager
Production build → real attestation provider
```

Test the actual release configuration; a debug token can make an incorrectly configured app appear healthy.

## 5. Monitor before enforcement

After initializing App Check, clients can send tokens while enforcement is still off. Review request metrics for each Firebase product and backend. Identify verified, unverified, and unknown traffic. Make sure legitimate old app versions, web clients, and background jobs are understood.

Then enable enforcement for one service at a time when the evidence shows your supported clients are ready. Enforcement rejects requests without a valid App Check token, which can block real users if rollout preparation is incomplete.

## 6. Protect a custom backend

For a custom backend, the client obtains an App Check token through the SDK and sends it to the backend in a header. The backend verifies the token using the supported Admin SDK or verification method before processing the request.

Conceptual request:

```http
POST /api/save-profile
Authorization: Bearer <user-auth-token>
X-Firebase-AppCheck: <app-check-token>
Content-Type: application/json
```

Verify both the user authentication and App Check token. Authentication answers who; App Check indicates app attestation. Then validate the request body and authorize the operation.

## 7. Attestation limitations

App Check raises the cost of unauthorized use; it is not an absolute guarantee against abuse. A valid app can still contain a vulnerability, an authenticated user can misuse a feature, and tokens can be mishandled. Continue to use rules, rate limits, quotas, validation, monitoring, and least privilege.

Never trust a client-side boolean such as `appCheckPassed: true`. Verify the actual signed token on the protected server/service.

## 8. Common mistakes

- Treating App Check as a replacement for Authentication or Security Rules.
- Enabling enforcement before checking metrics and supported versions.
- Shipping a debug provider/token in production.
- Committing debug tokens or using one unrestricted token for every environment.
- Assuming a public Firebase API key is private.
- Forgetting to protect a custom backend separately.
- Ignoring legitimate clients that have not upgraded yet.
- Assuming attestation alone prevents every form of abuse.

## 9. Exercises with answers

### Exercise 1

Does App Check tell the server whether a user owns a Firestore document?

**Answer:** No. Security Rules or backend authorization must check that. App Check attests the app/request environment.

### Exercise 2

What should happen before enabling enforcement for Cloud Storage?

**Answer:** Initialize App Check in supported clients, deploy/test those clients, review App Check request metrics for Storage, identify legitimate unverified traffic, then enforce when ready.

### Exercise 3

Can a debug App Check token be committed to a public repository?

**Answer:** No. It can bypass normal attestation for registered testing, so keep it protected, rotate it if exposed, and use it only in development/CI.

### Exercise 4

What two checks should a custom backend perform for a signed-in protected operation?

**Answer:** Verify the user's authentication and verify the App Check token, then apply authorization and input validation.

### Exercise 5

Why can enforcement break older app installations?

**Answer:** Older builds may not attach valid App Check tokens or may use an unsupported provider configuration. They can be rejected after enforcement is enabled.

## 10. Solved coding challenge: staged enforcement plan

**Challenge:** Protect a Firestore-backed app with App Check without blocking legitimate users unexpectedly.

**Solution:**

```text
1. Register each production app and select supported platform providers.
2. Initialize App Check in a release-like client and run functional tests.
3. Keep enforcement off while the new client rolls out.
4. Inspect per-product App Check metrics and identify old/unverified clients.
5. Update legitimate clients and debug/CI configuration.
6. Enable Firestore enforcement after traffic is understood.
7. Monitor rejection metrics and support reports.
8. Repeat the staged review for Storage, Functions, or other services.
```

Security Rules still restrict each user's documents. Add tests that prove an authenticated user cannot read another user's data even when the client is a valid app. This verifies that App Check and authorization are separate layers.

## Chapter checklist

- [ ] I can explain App Check's role and its limits.
- [ ] I keep Authentication, authorization, App Check, and abuse controls separate.
- [ ] I use production providers in release builds and protect debug tokens.
- [ ] I monitor request metrics before enforcing each service.
- [ ] I verify App Check and user authentication on custom backend requests.

## References

- [Firebase App Check](https://firebase.google.com/docs/app-check)
