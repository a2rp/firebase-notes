# Chapter 069: Test Functions Locally and with Emulators

Testing Functions locally helps catch mistakes before deployment, avoids using live user data, and makes it easier to reproduce event flows. The Firebase Local Emulator Suite can run HTTP, callable, and supported background functions alongside Firebase product emulators.

The emulator is a development tool, not a perfect copy of production. IAM, billing, service quotas, region latency, and some provider integrations need separate validation.

## 1. Choose a test level

Use different tests for different questions:

| Test level | What it checks | Example |
| --- | --- | --- |
| Unit test | Pure business logic | Is a given order total valid? |
| Emulator integration test | Firebase SDK behavior and rules | Does a callable write the expected Firestore record? |
| Staging smoke test | Hosted configuration and permissions | Does the deployed function work with its runtime identity? |
| Production monitoring | Real traffic and failures | Are error rates and execution times acceptable? |

Keep business logic in small functions that can be tested without starting the cloud runtime. Then use emulators to verify the Firebase integration around that logic.

## 2. Configure the emulators you need

Use `firebase init emulators` to select services and ports. A typical project may emulate Auth, Firestore, Storage, Functions, and the Emulator Suite UI. The exact configuration belongs in `firebase.json` and should be checked into source control.

Start the relevant emulators:

```sh
firebase emulators:start --only auth,firestore,storage,functions
```

For an automated test script that should run after emulator startup and then stop the suite, use:

```sh
firebase emulators:exec --only auth,firestore,functions "npm test"
```

The `--only` list should include all services the tests use. If an app calls a Firebase API whose emulator is not running, the call may go to a live service unless project configuration and code prevent it. Prefer a demo project ID for tests.

## 3. Point the client SDK at local Functions

In a browser app, connect the Functions SDK before invoking functions:

```js
import { getFunctions, connectFunctionsEmulator } from "firebase/functions";
import { app } from "./firebase.js";

const functions = getFunctions(app, "us-central1");

if (import.meta.env.DEV) {
  connectFunctionsEmulator(functions, "127.0.0.1", 5001);
}

export { functions };
```

For callable functions, use `httpsCallable` with this `functions` instance. Ensure the emulator and client agree on project ID and region. Keep the emulator connection behind a development environment flag so a production build cannot accidentally direct user requests to a developer's machine.

## 4. Call an HTTP function on the emulator

The emulator prints function URLs when it starts. A typical local HTTP URL has this shape:

```text
http://127.0.0.1:5001/PROJECT_ID/REGION/FUNCTION_NAME
```

For example, send a request to the printed URL with `curl` or `fetch`:

```sh
curl -X POST "http://127.0.0.1:5001/demo-notes/us-central1/greet" \
  -H "Content-Type: application/json" \
  -d '{"name":"Mina"}'
```

On Windows PowerShell, `curl` may be an alias in some environments. Use `curl.exe` or call the endpoint with PowerShell's `Invoke-RestMethod` if necessary. The function URL, method, body shape, and CORS behavior should match your handler.

## 5. Test a background trigger end to end

For a Firestore-triggered function:

1. Start the Firestore and Functions emulators with the same project ID.
2. Connect the app or test code to the Firestore emulator.
3. Create or update a test document.
4. Observe the Functions emulator log.
5. Read the expected derived result from the Firestore emulator.
6. Repeat with invalid input and verify no unintended write occurs.

For a Storage-triggered function, also connect the app to the Storage emulator and upload a test object. Use a separate test path such as `incoming/test-run-123/file.txt` and clean it up after the test.

The Emulator Suite UI helps inspect data and logs, but automated assertions are more repeatable than checking the UI by hand.

## 6. Unit-test business logic separately

Suppose a function determines whether a status transition is valid. Make that logic a plain function:

```js
function canMoveStatus(from, to) {
  const allowed = {
    draft: ["submitted"],
    submitted: ["approved", "rejected"],
    approved: [],
    rejected: [],
  };
  return allowed[from]?.includes(to) ?? false;
}

module.exports = { canMoveStatus };
```

Unit tests can check `draft -> submitted` is allowed, `draft -> approved` is not, and an unknown state is rejected. The callable or trigger then handles Firebase input/output and calls this pure function. This separation makes tests fast and easier to reason about.

## 7. Secrets and external services in local tests

Do not connect a routine test run to a real payment, email, or analytics provider. Use a provider sandbox or a fake adapter. Give the emulator fake secrets in a local-only configuration file excluded from Git. Never print secret values while debugging.

When a function uses Admin SDK to access services beyond the emulators, review the exact SDK behavior and credentials. Local execution may use developer credentials for a non-emulated API. This is another reason to use a demo project and to keep test code from calling production services.

## 8. Emulator limitations and staging checks

Before release, test hosted behavior that local emulators cannot faithfully reproduce:

- Runtime service-account IAM permissions.
- Actual billing, quotas, and provider rate limits.
- Production region and cross-region latency.
- External authentication, payment, and email integrations.
- Bucket lifecycle, IAM, and other administrative configuration.
- App Check enforcement and production app registration.

Use a staging Firebase project with synthetic data and restricted permissions. Run a small, safe smoke test, inspect logs and billing, and clean up resources afterward.

## 9. Common test failures

- **Function not discovered:** confirm the exported function is in the configured source directory and restart/reload the emulator.
- **Wrong function URL:** use the URL printed by the emulator; verify project ID, region, and function name.
- **Auth context missing:** connect to the Auth emulator and sign in a test user before calling a protected callable.
- **Trigger not firing:** confirm the source emulator is running, the resource path matches the trigger pattern, and all services use the same project ID.
- **Production was contacted:** check emulator initialization order and environment flags; change to a demo project ID and avoid live credentials.
- **Tests are flaky:** wait for emulator readiness, reset or isolate test data, and avoid relying on exact event timing.

## 10. Exercises with answers

### Exercise 1: Which emulators are needed?

A callable reads Firestore and requires a signed-in user. Which emulators should your integration test start?

**Answer:** At minimum, Functions, Firestore, and Authentication. The project IDs must match, and the client must connect to each local service it uses.

### Exercise 2: Local HTTP URL

What information must match between a function's emulator URL and the deployed configuration?

**Answer:** Project ID, region, and function name. The request method and body must also match the handler.

### Exercise 3: Test a rejection

Why include invalid input in a callable integration test?

**Answer:** To verify that malformed or unauthorized requests fail safely and do not create partial or unintended writes.

### Exercise 4: The Storage trigger doesn't run

You upload to a production bucket while only Functions emulator is running. Why might the local function not receive the event?

**Answer:** The Storage emulator is not running and the upload went to the real bucket. Start the Storage emulator, connect the app to it, and use a demo project ID.

### Exercise 5: Does a green emulator test prove IAM is correct?

Does a successful local Admin SDK Firestore operation prove the deployed function's production IAM permissions are correct?

**Answer:** No. Emulator credentials and hosted IAM behavior can differ. Verify runtime identity and permissions in staging.

## 11. Coding challenge with solution

**Challenge:** Write a small test plan for an HTTP function that accepts a JSON `name` and returns a greeting. Include one happy path and four failure cases.

**Solution:**

| Request | Expected result |
| --- | --- |
| `POST` with `{ "name": "Mina" }` | `200`, greeting contains `Mina` |
| `GET` request | `405` |
| `POST` with missing `name` | `400` |
| `POST` with `name: 42` | `400` |
| `POST` with blank or overly long name | `400` |

Run these against the Functions emulator, assert both status and response JSON, and confirm invalid cases do not write data. Add authentication tests if the endpoint requires a user.

## Chapter checklist

- I know the difference between unit, emulator, staging, and production tests.
- I start only the required emulators and use a shared demo project ID.
- I connect SDKs before making local requests.
- I test success, invalid input, authorization failures, and event behavior.
- I verify IAM, billing, regions, and external integrations separately in staging.

## References

- [Functions Emulator](https://firebase.google.com/docs/emulator-suite/connect_functions)
