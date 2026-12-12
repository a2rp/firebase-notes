# Chapter 018: Firebase Local Emulator Suite Overview

The Firebase Local Emulator Suite runs local versions of several Firebase services so you can develop and test without writing to live project data. It is useful for prototyping, integration tests, and continuous integration. Emulators are development tools, not self-hosted production replacements.

## Learning goals

After this chapter, you can:

- Explain what an emulator does and why it is useful.
- Identify the main services that can be emulated.
- Start only the emulators a project needs.
- Understand the important risk of using a non-emulated live service.
- Choose a safe project ID and local test workflow.

## What is an emulator?

An emulator is a local service that imitates supported behavior of a Firebase product. Your app's SDK connects to a local address rather than to the live service. For example, the app can write test documents to the Firestore emulator, and emulator-aware functions can react to those writes.

The Emulator Suite can support local workflows for products such as Authentication, Cloud Firestore, Realtime Database, Cloud Storage, Cloud Functions, Hosting, and other listed tools. Exact product support and cross-product behavior vary; check the current emulator support table before planning a test.

Emulators are designed for development and test fidelity, not production performance, security, or reliability. Do not expose emulator ports as public services or use them as a production backend.

## Why use emulators?

- Test with disposable accounts and data.
- Check security rules using both allowed and denied requests.
- Exercise interactions between emulated products, such as database writes triggering local functions.
- Run repeatable integration tests in CI.
- Prototype without creating production records.
- Inspect local activity in the Emulator Suite UI where available.

## Initialize the local setup

From the app's root directory, choose the products you need during Firebase CLI initialization. This creates local configuration, commonly including `firebase.json` and rules or function files. Review those files and commit the intended configuration to version control.

Start selected emulators with a command such as:

```sh
firebase emulators:start --only auth,firestore,functions
```

Use the product names and options supported by the installed CLI. Starting only needed emulators makes the local workflow simpler and faster.

## Important: non-emulated products may be live

If your app connects to a product that you did not start as an emulator, that connection may still reach a live Firebase resource. Starting the Firestore emulator does not automatically redirect Authentication, Storage, or Messaging.

For example:

```text
Firestore calls -> local Firestore emulator
Storage calls   -> live Storage bucket (if not redirected)
```

Use a dedicated development or demo project ID, configure every relevant SDK to connect to the intended emulator, and avoid real credentials or sensitive data in tests. Verify the app's emulator connection at startup. A demo project ID beginning with `demo-` can help ensure that unconfigured emulator workflows do not silently target a real project; still configure and check the emulator setup deliberately.

## One project ID across connected emulators

For cross-product behavior, use the same project ID in your app's Firebase configuration and in the CLI emulator session. This helps emulators recognize that Authentication, Firestore, Storage, and Functions belong to the same logical project. A mismatch can prevent events or rules from working as expected.

## Local test workflow

1. Start the required emulators.
2. Confirm the CLI output identifies emulator endpoints and the intended project ID.
3. Configure the client SDKs to use those local endpoints in development only.
4. Seed test data or create test accounts.
5. Run allowed and denied operations.
6. Inspect emulator logs and UI.
7. Stop the emulators and discard or export test data intentionally.

Keep the emulator-only configuration out of production builds. A runtime flag or separate development build configuration can help make the environment explicit.

## Example: create and inspect a local user

A web development build can be connected to the Authentication emulator. The exact host differs for browser, device, container, and CI setups; `127.0.0.1` works only when the app and emulator share that machine's network namespace.

```js
import { getAuth, connectAuthEmulator } from "firebase/auth";
import { app } from "./firebase.js";

const auth = getAuth(app);
connectAuthEmulator(auth, "http://127.0.0.1:9099");
```

Do this only in a development/test build. For Android emulators, containers, or remote devices, the correct host address may be different. Keep emulator connection code separate from production initialization.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| App writes appear in production | Confirm the SDK was connected to the local emulator before requests were made. |
| Emulator starts but functions do not trigger | Confirm the related product emulator is running and project IDs match. |
| Device cannot reach `127.0.0.1` | Use the host address appropriate to the device or container network. |
| Rules behave differently than expected | Verify the emulator is using the expected rules file and test the exact request. |
| Port is already occupied | Identify the process or configure another supported port. |
| Emulator data disappears | Export/import data if persistence is required for the workflow. |

## Exercise 1: find the live-service risk

Your test app uses the Firestore emulator but uploads images through the regular Storage client. What could happen?

### Answer

The image upload may go to the live Storage bucket because Storage was not redirected to its emulator. Start and connect to the Storage emulator or use a clearly isolated test project and bucket. Confirm the destination before testing uploads.

## Exercise 2: choose emulator services

A feature signs a test user in, writes a document, and triggers a function. Which emulator services should you investigate?

### Answer

Authentication, Firestore, and Functions. Configure all three with the same project ID and test their interactions. If the function reads or writes other products, those may also need emulators or a safe isolated test setup.

## Coding challenge: build a local smoke-test plan

Write a three-step smoke test for a note app using Authentication and Firestore emulators. Include one negative access check.

### One possible solution

```text
1. Start Auth and Firestore emulators with a demo project ID and confirm both local endpoints.
2. Create a test user, sign in, and create/read that user's note in the local Firestore emulator.
3. Sign in as a different test user and verify the first user's private note read is denied.
```

The test passes only if the unauthorized request is rejected by the rules, not merely hidden from the second user's screen.

## Quick review

- Emulators provide local development and testing for supported Firebase products.
- They are not production services.
- Products that are not emulated may still connect to live resources.
- Use matching project IDs and explicitly connect each client SDK to its emulator.
- Test access denial as well as successful behavior.

## Check your understanding

1. Does starting one emulator redirect every Firebase product? **No.** Configure each product you intend to emulate.
2. Are emulators suitable as public production servers? **No.** They are designed for development and testing.
3. Why is a demo project ID useful? **It helps prevent local test workflows from accidentally targeting a real Firebase project when configured appropriately.**

## References

- [Firebase Local Emulator Suite](https://firebase.google.com/docs/emulator-suite)
