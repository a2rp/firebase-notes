# Chapter 105: API Keys, Configuration, Secrets, and Service Account Safety

## What you will learn

This chapter separates public Firebase configuration from private credentials, explains API key restrictions, introduces Secret Manager and Application Default Credentials, and gives a response plan for leaked keys.

## 1. Firebase API keys are project identifiers

Firebase API keys used with Firebase services are public by design: they identify the project/app and are safe to include in client configuration when correctly restricted. They do not authorize reading Firestore or Storage. Access is controlled by Authentication, Security Rules, App Check, IAM, and other service-specific controls.

Do not confuse a Firebase web API key with a private service credential or an API key for a billable third-party/Google Cloud API.

## 2. Use separate, restricted keys for other APIs

For APIs outside Firebase services, create a separate key, restrict it to the needed API, and apply suitable application restrictions (HTTP referrer, app package/signature, or platform equivalent). Never add a billable generative AI API to a broadly accessible Firebase client key. Test restriction changes in a non-production app before changing production keys.

Also set quotas where available. A public key can still be abused for endpoints that accept it, such as authentication requests; monitor usage and tune quotas based on real traffic.

## 3. What is a secret?

Treat these as private credentials:

- service-account private key JSON;
- third-party API secrets;
- signing keys and database passwords;
- tokens that grant privileged access;
- provider credentials for server-side AI or payment services.

Never place them in a web bundle, mobile app, public repository, screenshots, issue reports, or logs. Anything shipped to a client can be extracted.

## 4. Prefer Application Default Credentials

On Google-managed server environments, use Application Default Credentials and the function/runtime service identity rather than downloading a long-lived service-account key. Assign the runtime identity only the IAM permissions needed for its job.

For local development, use an approved developer identity or a protected local credential outside source control. Do not copy a production key to every developer machine.

## 5. Store function secrets with Secret Manager

Cloud Functions for Firebase integrates with Secret Manager. Define a secret, store its value through the CLI, and bind it only to functions that require it. Environment-specific non-sensitive settings can use parameterized configuration; passwords and credentials belong in secret storage.

Example CLI command:

    firebase functions:secrets:set PAYMENT_PROVIDER_SECRET

Do not put the secret value in the command text, shell history, or a committed .env file. Review the CLI prompt and access policy. Rotate secrets periodically and whenever exposure is suspected.

## 6. Configuration files and environments

Keep separate development, staging, and production configuration. Use project aliases and verify the active project before deploys. Commit non-sensitive project structure and documented placeholders, but exclude local secret files from Git. Use CI secret stores for deployment-only credentials.

Make production selection explicit in CI. A successful deploy to the wrong project is still a serious incident.

## 7. If a credential leaks

1. Revoke or rotate the credential immediately.
2. Remove it from active systems and update consumers.
3. Review audit logs and usage for unauthorized access.
4. Check Git history, build logs, CI artifacts, and backups for copies.
5. Add restrictions, quotas, and monitoring.
6. Notify affected owners according to the incident process.
7. Add secret scanning and tests to prevent a repeat.

Deleting a line from the latest commit does not erase it from Git history or clones.

## 8. Service-account key hygiene

If a downloadable key is unavoidable, create a dedicated service account with minimum permissions, store the key in a managed secret store, limit access, document an owner and expiry/rotation plan, and delete it when no longer required. Do not reuse a project owner credential in application code.

## 9. Common mistakes

- Treating every Firebase API key as a password.
- Treating a non-Firebase API key as safe to publish.
- Putting a service-account JSON file in a client app.
- Committing local .env files or secret-bearing config.
- Granting Owner to a function service account.
- Sharing one production credential across dev, staging, and production.
- Assuming deleting a leaked file from the last commit revokes it.
- Rotating a production key without testing dependent apps.

## 10. Exercises with answers

### Exercise 1

Is a Firebase web API key the credential that authorizes Firestore reads?

**Answer:** No. It identifies the Firebase project/app. Firestore access is governed by Security Rules and the request's identity/authorization context.

### Exercise 2

Should a server-side payment secret be stored in a public repository?

**Answer:** Never. Store it in Secret Manager or another protected secret store and bind access only to the service that needs it.

### Exercise 3

Why restrict a key for a separate billable Google API?

**Answer:** A copied key could be used outside the intended app/API and generate unauthorized usage or charges. Separate keys and restrictions reduce that exposure.

### Exercise 4

What should you do if a service-account key was pushed publicly?

**Answer:** Revoke/rotate it immediately, inspect logs and usage, update consumers, search history/artifacts for copies, and improve prevention. Removing the file alone is insufficient.

### Exercise 5

Why prefer a runtime service identity over a long-lived JSON key in Cloud Functions?

**Answer:** The platform provides credentials without distributing a portable private key, and IAM can grant narrowly scoped permissions to the runtime.

## 11. Solved coding challenge: split public config and secrets

**Challenge:** A web app uses Firebase Firestore and a server-side mailing API. Decide what belongs where.

**Solution:**

    Client bundle: Firebase app config and Firebase project API key
    Client controls: Authentication, Security Rules, App Check
    Backend only: mailing provider secret, service credentials, send logic
    IAM: function service identity can call only the required service
    CI: deployment identity stored in protected CI credentials
    Git: config templates and placeholders; secret files ignored

Create a separate restricted key for any non-Firebase API that must be called from a client, and never embed a privileged API key. Test rules with the emulator and rotate the mailing secret if it was previously exposed.

## Chapter checklist

- [ ] I can distinguish Firebase project keys from authorization secrets.
- [ ] I restrict keys for non-Firebase APIs and monitor their usage.
- [ ] I keep service-account keys and provider secrets off clients and Git.
- [ ] I prefer ADC/runtime identities with least-privilege IAM.
- [ ] I know how to rotate a leak and why a Git revert alone is insufficient.

## References

- [Firebase API keys](https://firebase.google.com/docs/projects/api-keys)
