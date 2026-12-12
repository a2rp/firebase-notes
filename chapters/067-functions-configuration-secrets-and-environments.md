# Chapter 067: Functions Configuration, Secrets, and Environments

Backend functions need configuration: API endpoints, feature modes, service credentials, and project-specific values. Store these values in the right place. A non-sensitive setting can be a parameter or environment value; passwords, signing keys, and private tokens belong in a secret manager.

> **Migration note:** The older `functions.config()` runtime configuration API is deprecated and scheduled for decommissioning in March 2027. New code should use parameterized configuration and Secret Manager instead. Check current Firebase release notes before planning a migration deadline.

## 1. Configuration versus secrets

| Value | Example | Appropriate storage |
| --- | --- | --- |
| Public client behavior | Feature label, API base URL | Parameter or environment config |
| Private API credential | Payment provider token | Secret Manager |
| Local test override | Fake API token for emulator | Local-only secret/config file, excluded from Git |
| Firebase web app config | Project ID and public API key | Client configuration; do not confuse public config with authorization |

An environment variable is not automatically secret. A `.env` file in a source repository can be read by anyone with repository access. A private Git repo is not a password vault.

## 2. Define ordinary parameters

Parameterized configuration gives values names and types. For example, a non-sensitive feature name can be defined as a string:

```js
const { defineString } = require("firebase-functions/params");
const { onRequest } = require("firebase-functions/v2/https");

const bannerText = defineString("BANNER_TEXT", { default: "Welcome" });

exports.status = onRequest({ region: "us-central1" }, (req, res) => {
  return res.json({ banner: bannerText.value() });
});
```

During deployment, the CLI may prompt for parameter values when needed. You can use dotenv files for project-specific non-secret values and local development overrides. Keep environment names explicit, such as development, staging, and production, and never let a test job accidentally deploy to the production project.

## 3. Store a private value in Secret Manager

Define a secret and bind it only to functions that need it:

```js
const { defineSecret } = require("firebase-functions/params");
const { onRequest } = require("firebase-functions/v2/https");

const mailApiToken = defineSecret("MAIL_API_TOKEN");

exports.sendMailHealthCheck = onRequest(
  { region: "us-central1", secrets: [mailApiToken] },
  async (req, res) => {
    const token = mailApiToken.value();
    if (!token) return res.status(500).json({ error: "Mail service is not configured." });

    // Use token with the mail provider from trusted server code.
    return res.status(200).json({ configured: true });
  },
);
```

Create or update the secret using the Firebase CLI:

```sh
firebase functions:secrets:set MAIL_API_TOKEN
```

The CLI prompts for the value. Bind the secret in the function options as shown and deploy the function. A function that does not bind a secret should not receive access to it. Never print the secret, put it in an error message, or include it in an HTTP response.

## 4. Use local values in the emulator

The Functions emulator can load local environment overrides, including `.env.local`, and local secret overrides through `.secret.local`. These files are useful for fake credentials and test configuration. Add them to `.gitignore` before writing real values. Use clearly fake values wherever possible.

```gitignore
.env.local
.secret.local
.env.*.local
```

Do not rely on a developer's machine configuration being available in CI. Configure test-only values through the CI secret store, or use fake credentials for emulator tests that never reach a real provider.

## 5. Separate development, staging, and production

Use separate Firebase projects for environments with different data sensitivity or release risk. Each project can have its own:

- Project ID and function region.
- Database and Storage resources.
- Non-secret parameters.
- Secret versions and service identities.
- Billing alerts and access policies.

Make the selected target visible in deployment commands:

```sh
firebase use staging
firebase deploy --only functions
```

Or choose the project explicitly:

```sh
firebase deploy --project staging-project-id --only functions
```

Before production deployment, confirm the selected project, the secret bindings, and the function's runtime permissions. Avoid sharing production secrets with development or preview environments.

## 6. Rotate secrets safely

When a provider token is suspected to be exposed, revoke it at the provider, create a new value, update Secret Manager, deploy or update functions that use it, and verify successful requests. Then remove the old secret version according to your retention policy. Do not just delete the local `.env` file; a credential committed earlier remains in Git history and should be treated as compromised.

Plan rotations before a crisis:

1. Know which functions use each secret.
2. Know who can create, view, and bind secret versions.
3. Have a staging test process for the new value.
4. Keep a rollback strategy that does not require restoring an exposed credential.

## 7. IAM and least privilege

Secret access is governed by cloud permissions and function binding. The runtime identity also determines what the function can do with Firebase and Google Cloud APIs. Give each environment and service the narrowest role that supports the job. Do not grant broad project-admin permissions merely to make an error disappear.

If two functions need different credentials, bind separate secrets to each rather than creating one large secret that contains every provider key. Limit who can read secret versions; source code access and secret access are different privileges.

## 8. Exercises with answers

### Exercise 1: Classify a value

Your function uses a payment provider's private API token. Should it be stored in a committed `.env` file or Secret Manager?

**Answer:** Secret Manager, with the secret bound only to the functions that need it.

### Exercise 2: Does a Firebase web API key equal a server secret?

Is the Firebase web configuration API key a substitute for authorization rules?

**Answer:** No. Client configuration identifies a Firebase project/app. Security Rules, Authentication, App Check, and server authorization control access. Never rely on a public client value as an access-control secret.

### Exercise 3: A secret reads as undefined

The function calls `MAIL_API_TOKEN.value()` but returns no value. What binding should you check?

**Answer:** Verify that the secret is declared and included in the deployed function's `secrets` options, that it exists in the selected project, and that the function deployment was updated after binding it.

### Exercise 4: Local test values

Where can the emulator load a local fake secret override, and what should Git do with that file?

**Answer:** Use `.secret.local` for local overrides and add it to `.gitignore`. Prefer fake values and never commit real credentials.

### Exercise 5: A token appeared in Git history

You remove a leaked token from the current file. Is that enough?

**Answer:** No. Treat it as compromised, revoke or rotate it with the provider, update Secret Manager, redeploy consumers, and handle repository history and access appropriately.

## 9. Coding challenge with solution

**Challenge:** Create an HTTP function that uses a secret named `REPORTING_TOKEN`, exposes only whether the token is configured, and never returns the token itself.

**Solution:**

```js
const { defineSecret } = require("firebase-functions/params");
const { onRequest } = require("firebase-functions/v2/https");

const reportingToken = defineSecret("REPORTING_TOKEN");

exports.reportingHealth = onRequest(
  { region: "us-central1", secrets: [reportingToken] },
  (req, res) => {
    const configured = reportingToken.value().length > 0;
    return res.status(configured ? 200 : 500).json({ configured });
  },
);
```

The secret is read only in server code and is bound to this function. The response contains a boolean, not the credential. Test with a fake local secret and verify logs and responses never include its value.

## Chapter checklist

- I distinguish public configuration from private secrets.
- I use typed parameters for ordinary values and Secret Manager for credentials.
- I bind secrets only to functions that require them.
- I keep local overrides out of Git and separate environment projects.
- I know how to rotate a credential and why removing a committed value is insufficient.

## References

- [Cloud Functions configuration](https://firebase.google.com/docs/functions/config-env)
