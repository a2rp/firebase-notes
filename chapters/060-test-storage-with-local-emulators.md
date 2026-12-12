# Chapter 060: Test Cloud Storage with Local Emulators

The Cloud Storage emulator lets you try uploads, downloads, and Storage Security Rules on your computer. This is safer than experimenting in a live bucket: test files stay local and do not consume production storage or create ordinary production transfer usage.

The emulator implements a useful subset of Cloud Storage for Firebase, not every Google Cloud Storage feature. For example, bucket-level settings such as CORS, storage class, and retention policies are not fully emulated. Test those administrative behaviors separately in a controlled test project.

## 1. Why use the emulator?

Use it to:

- Build an upload screen without writing real objects to production.
- Try signed-in and signed-out behavior with the Authentication emulator.
- Check Storage Rules against allowed and denied paths.
- Test file size and metadata restrictions.
- Run repeatable integration tests in continuous integration.
- Exercise a Storage-triggered function alongside Storage and Auth emulators.

Use a **demo project ID** when possible. A demo ID has no live Firebase resources, so an accidental request that is not redirected to an emulator cannot modify a real project. If you use a real project ID, carefully confirm every required emulator is running and every app instance is connected to it.

## 2. Configure the emulator

Install the Firebase CLI, select a project ID, and initialize the emulators you need. A `firebase.json` file can include configuration similar to this:

```json
{
  "firestore": { "rules": "firestore.rules" },
  "storage": { "rules": "storage.rules" },
  "emulators": {
    "auth": { "port": 9099 },
    "firestore": { "port": 8080 },
    "storage": { "port": 9199 },
    "ui": { "enabled": true, "port": 4000 }
  }
}
```

The example includes Firestore because many apps store object metadata there. Keep the rule paths consistent with the files in your repository. Start only the services needed for a focused test:

```sh
firebase emulators:start --only auth,firestore,storage
```

Or run a one-off command for Storage alone:

```sh
firebase emulators:start --only storage
```

The Storage emulator's default port is `9199`, unless your configuration changes it. The Emulator Suite UI commonly uses port `4000`.

## 3. Connect the Web SDK to Storage emulator

In modular Firebase JavaScript, connect the Storage instance before issuing Storage operations. In local development, you can use an environment flag to keep emulator configuration out of production behavior.

```js
import { initializeApp } from "firebase/app";
import { getStorage, connectStorageEmulator } from "firebase/storage";

const app = initializeApp({
  projectId: "demo-upload-practice",
  storageBucket: "demo-upload-practice.firebasestorage.app",
  apiKey: "demo-key",
  appId: "demo-app-id",
});

export const storage = getStorage(app);

if (import.meta.env.DEV) {
  connectStorageEmulator(storage, "127.0.0.1", 9199);
}
```

The values above are example configuration for local emulator use. In a real app, use your project's web configuration and a build configuration that clearly separates development from production. Call `connectStorageEmulator` once for that Storage instance and before requests begin. A common mistake is to connect after an upload already started.

If the Storage emulator is not running, requests aimed at it fail. This is useful: the test should not silently fall back to the real bucket. Keep emulator and production initialization paths obvious in code review.

## 4. Test a basic upload

This example uploads a small text object, waits for completion, and prints its path. It can be run while the emulators are active.

```js
import { ref, uploadBytes, getBytes } from "firebase/storage";
import { storage } from "./firebase.js";

const path = "practice/user-17/hello.txt";
const message = new Blob(["Hello from the local Storage emulator."], {
  type: "text/plain",
});

const objectRef = ref(storage, path);
await uploadBytes(objectRef, message, { contentType: "text/plain" });

const downloaded = await getBytes(objectRef);
console.log(new TextDecoder().decode(downloaded));
```

Because the example has no Auth emulator setup or signed-in user, it only succeeds if the loaded Storage Rules allow it. For realistic tests, require authentication in the rules and connect the Auth emulator too.

## 5. Check Storage Rules with a test matrix

Do not test only the happy path. For a rule that allows an authenticated user to create a small image in their own folder, write cases such as:

| Test case | Expected result |
| --- | --- |
| User `alice` creates a small PNG in `users/alice/photos` | Allow |
| User `alice` creates a file in `users/bob/photos` | Deny |
| No user creates an image | Deny |
| User `alice` uploads a PDF to the image path | Deny |
| User `alice` uploads a file larger than the maximum | Deny |
| User `alice` downloads another user's private photo | Deny |

A practical automated test suite can use `@firebase/rules-unit-testing` and the Storage emulator. The exact helper setup depends on your SDK versions, but the test structure is:

```js
// Pseudocode-style outline: create the rules test environment first.
const alice = environment.authenticatedContext("alice");
const storage = alice.storage();
const photoRef = ref(storage, "users/alice/photos/photo-1");

await assertSucceeds(uploadBytes(photoRef, pngBlob));

const otherUserRef = ref(storage, "users/bob/photos/photo-1");
await assertFails(uploadBytes(otherUserRef, pngBlob));
```

Use the testing library's documented setup for your installed versions, load the same `storage.rules` file that you deploy, and clear test data between independent tests. If you hand-write a separate rule copy in a test, it can drift from production.

## 6. Connect related emulators safely

If the app uses Authentication, Firestore, or Functions, start and connect each emulator that the test touches. Use a consistent project ID across the CLI and SDK configuration so cross-service behavior is associated with the same test project.

For example, an upload flow might:

1. Sign a test user in through the Auth emulator.
2. Upload a file through the Storage emulator.
3. Trigger a local function when the object arrives.
4. Write a processing status to the Firestore emulator.
5. Assert that the client can read only the expected status and file.

If a function tries to call an un-emulated production resource, the test may make a real request. Prefer demo project IDs and inspect emulator startup output before running test suites.

## 7. Emulator limitations and production checks

The Storage emulator is excellent for app flows and rules, but it does not reproduce every IAM, bucket-level, billing, performance, and regional behavior of the hosted service. In particular:

- Bucket-level CORS and retention configuration need another test path.
- IAM and service-account behavior may not match production exactly.
- Network latency and large-file performance are not representative of production.
- App Check enforcement, billing alerts, and bucket provisioning need controlled project-level checks.
- A successful emulator test does not guarantee that a production bucket exists or that the app has the required billing setup.

Before launch, run a small smoke test against a dedicated staging project, verify its rules and region, confirm no production secrets are exposed, and clean up the test objects.

## 8. Common emulator problems

- **Connection refused:** confirm the Storage emulator is running on the configured host and port.
- **Unexpected permission denied:** confirm the emulator loaded the intended rules file and your test user is authenticated where required.
- **Request reached production:** verify `connectStorageEmulator` runs before any request; use a demo project ID to make accidental fallback safer.
- **Auth works but Storage rejects the request:** check the user UID, object path, size, and content type in the rule conditions.
- **Tests pass locally but fail in CI:** pin compatible CLI/SDK versions, make emulator startup a prerequisite, and wait for emulator readiness before running tests.
- **A function trigger never runs:** start the Functions emulator with Storage and use a shared project ID; also verify that the particular trigger is supported by the emulator.

## 9. Exercises with answers

### Exercise 1: Pick a safe project ID

Which is safer for a test that might accidentally call a live resource: a demo project ID or your production project ID?

**Answer:** A demo project ID. It has no live resources, so accidental non-emulated calls cannot alter the production project.

### Exercise 2: Explain the port

Your app connects to `127.0.0.1:9199`, but the CLI starts Storage on port `9299`. What should you do?

**Answer:** Make the two configurations agree. Either use `9199` in both places or configure the emulator to use `9299` and update `connectStorageEmulator` accordingly.

### Exercise 3: Deny another user's upload

What value should an ownership rule compare against the `{userId}` path variable?

**Answer:** Compare `request.auth.uid` with `userId`, and ensure the auth object is not null first.

### Exercise 4: What should happen for a too-large file?

The user interface blocks files over 5 MiB, but a direct SDK request uploads a 7 MiB file. What test and fix are needed?

**Answer:** Add an emulator test that expects the 7 MiB upload to fail. Enforce the maximum in Storage Rules; a client-only check can be bypassed.

### Exercise 5: Can emulator tests verify lifecycle deletion timing?

Can a local Storage emulator test prove that a bucket lifecycle rule deletes objects at the exact required time?

**Answer:** No. Bucket lifecycle management is not emulated as a full production feature and lifecycle actions are asynchronous. Use a controlled staging test for the supported administrative setup and avoid relying on exact-time deletion.

## 10. Coding challenge with solution

**Challenge:** Add a development-only Storage emulator connection and ensure it is established before exporting the Storage instance to the rest of the app.

**Solution:**

```js
const storage = getStorage(app);

if (import.meta.env.DEV) {
  connectStorageEmulator(storage, "127.0.0.1", 9199);
}

export { storage };
```

The important sequence is `getStorage`, conditional emulator connection, then export/use. Start the emulator with the same port and include a test that checks both an allowed and a denied Storage Rules request.

## Chapter checklist

- I can start the Storage emulator and connect a client before making requests.
- I use demo project IDs where possible and keep service configurations aligned.
- I test denied requests as carefully as allowed requests.
- I understand which Storage features the emulator does not reproduce.
- I use staging for production-specific billing, IAM, bucket, and lifecycle checks.

## References

- [Storage Emulator](https://firebase.google.com/docs/emulator-suite/connect_storage)
