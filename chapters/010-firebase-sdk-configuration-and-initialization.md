# Chapter 010: Firebase SDK Configuration and Initialization

An SDK is a library that lets an application call Firebase services. Before the app can use a service, it needs the right platform configuration and an initialized Firebase app instance. Initialization is a small step, but configuration mistakes are a common source of confusing errors.

## Learning goals

By the end of this chapter, you can:

- Explain what Firebase SDK configuration does.
- Initialize the JavaScript modular SDK in a web app.
- Avoid creating duplicate Firebase app instances.
- Keep development and production configuration separate.
- Distinguish client configuration from private server credentials.

## Configuration identifies the app

Firebase configuration contains values that identify the Firebase project and registered app. Depending on the platform and enabled products, it can include a project ID, app ID, API key, authentication domain, database URL, storage bucket, or measurement ID.

Use the exact configuration generated for the registered app and environment. If you enable a service after initial setup, that service may require additional configuration values. Follow that service's setup instructions.

Client configuration is not an authorization policy. A browser user can inspect browser-delivered code. Protect data with the service's security rules, authentication, App Check where appropriate, and trusted server validation.

## JavaScript modular SDK example

For a web project using npm and a module bundler, install the Firebase package using the current setup instructions. A typical initialization looks like this:

```sh
npm install firebase
```

Create a small module such as `src/firebase.js`:

```js
import { getApp, getApps, initializeApp } from "firebase/app";
import { getAuth } from "firebase/auth";
import { getFirestore } from "firebase/firestore";

const firebaseConfig = {
  apiKey: "YOUR_WEB_APP_CONFIG_VALUE",
  authDomain: "YOUR_PROJECT_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  appId: "YOUR_WEB_APP_ID"
};

const app = getApps().length === 0
  ? initializeApp(firebaseConfig)
  : getApp();

export const auth = getAuth(app);
export const db = getFirestore(app);
```

Replace placeholders with values for the correct registered web app. Some projects and products require additional fields. The `getApps()` check helps avoid initializing the default app more than once during development workflows such as hot reload. In a simple application that initializes once, a direct `initializeApp(firebaseConfig)` may be sufficient.

## Initialize once and export services

Keep initialization in one module and import the configured service from that module. Avoid calling `initializeApp()` independently in every screen or component. Multiple Firebase app instances can be useful when deliberately connecting to multiple projects, but they should be named and configured intentionally.

```js
// In a feature module:
import { db } from "./firebase.js";
// Use db with the Firestore functions needed by this feature.
```

This pattern creates a single place to inspect configuration and helps tests replace or isolate dependencies.

## Environment configuration

Development, test, and production builds often need different project configuration. Choose an approach that makes the target explicit:

```text
development build -> development Firebase project
production build  -> production Firebase project
```

Build tools may load values from environment-specific files, but anything exposed to a browser bundle is public to users. Environment files help select configuration; they do not make client values secret. Keep private server keys out of all client build files.

Before building or deploying, check the project ID in the effective configuration. A configuration file can be syntactically valid and still point to the wrong project.

## Platform-specific configuration files

Mobile SDKs commonly use platform-specific setup files or configuration steps. Put these files in the exact application module or target described by the current platform setup guide. If the app has multiple flavors, targets, or bundle IDs, verify which configuration is applied to each build.

Do not assume a single configuration file works for every platform. Do not put an Admin SDK service-account key in an Android or Apple app.

## Server-side initialization is different

The Admin SDK runs in a trusted server environment and uses server credentials or an attached service identity. It has privileged access. Initialize it on the server according to the hosting environment's credential guidance, give it only the required permissions where possible, and validate incoming requests before using it.

```text
Web client SDK -> end-user operations protected by product rules
Admin SDK      -> trusted server operations with elevated authority
```

Never copy a service-account JSON file into a public repository or a browser/mobile bundle.

## Troubleshooting initialization

When Firebase does not connect, check in this order:

1. Is the SDK package installed and imported from the correct module?
2. Does the configuration belong to the registered app being run?
3. Does the project ID match the intended environment?
4. Is initialization happening before the service is accessed?
5. Is the same default app being initialized repeatedly?
6. Does this service require an additional field, enabled product, or platform capability?
7. Is a network, browser, device, or permission issue blocking the call?
8. Do security rules deny the operation even though initialization succeeded?

Separate connection setup errors from permission-denied errors. A successful initialization does not prove that a database read is authorized.

## Exercise 1: identify the secret

Which item must never be included in a public web bundle?

1. Firebase project ID.
2. Web app ID.
3. Service-account private key.

### Answer

The service-account private key. Project IDs and client app configuration values identify the client setup; they do not replace authorization. A service-account key grants privileged server authority and must remain protected.

## Exercise 2: initialization occurs twice

The browser console shows an error that the default Firebase app already exists after a hot reload. Name one improvement.

### Answer

Move initialization into a shared module that runs once and, if the development setup can re-evaluate that module, check the existing app with `getApps()`/`getApp()` before initializing. Do not scatter initialization calls through components.

## Coding challenge: add a service safely

Using the example above, add Cloud Storage initialization and export it from the shared Firebase module. Do not add any server credentials.

### Solution

```js
import { getStorage } from "firebase/storage";

// Keep the existing app initialization above.
export const storage = getStorage(app);
```

The import and `getStorage(app)` call belong in the same shared module as `app`. Configure Storage and its rules in the project, and confirm the app's actual upload/download permissions separately.

## Quick review

- Use the registered app's configuration for the selected environment.
- Initialize a client Firebase app once and reuse its service instances.
- Client configuration is public setup information, not access control.
- Keep Admin SDK initialization and private credentials on trusted servers.
- Verify the target project and rules when troubleshooting.

## Check your understanding

1. Does `initializeApp()` grant a user permission to read Firestore? **No.** Rules and the user's request determine access.
2. Why centralize initialization? **It avoids repeated setup and makes the chosen project and service instances easier to inspect.**
3. Is an environment variable in a web build always secret? **No.** Values bundled for a browser can be inspected by users.

## References

- [Firebase initialization](https://firebase.google.com/docs/web/setup)
