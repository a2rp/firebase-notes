# Chapter 063: Callable Functions and Client Integration

A callable function is a request/response backend endpoint designed to work with the Firebase client SDK. The SDK uses a defined protocol and can attach Firebase Authentication and App Check tokens for the function to verify. This makes callable functions convenient for app actions such as creating a checkout session or asking a trusted server to perform a privileged operation.

Callable functions are still endpoints. They do not automatically decide whether a signed-in user is allowed to do a particular thing. Your handler must validate the input and authorize the requested operation.

## 1. Callable compared with a normal HTTP function

| Callable function | HTTP request function |
| --- | --- |
| Invoked with the Firebase Functions SDK, such as `httpsCallable` | Invoked with `fetch`, a webhook provider, or another HTTP client |
| Uses Firebase's callable request/response format | You define the HTTP method, body, headers, and response format |
| Auth and App Check context can be made available by the SDK/protocol | You implement token verification and request parsing as needed |
| Convenient for Firebase app-to-backend calls | Better for webhooks and general APIs with custom HTTP contracts |

Do not send a raw `fetch` request to a callable endpoint unless you implement its protocol exactly. For a webhook, use an HTTP function because the third-party provider sends its own request format.

## 2. Write a callable function

The following 2nd-gen Node.js function requires a signed-in user, checks an input field, and returns a server-generated greeting.

```js
const { onCall, HttpsError } = require("firebase-functions/v2/https");

exports.createGreeting = onCall({ region: "us-central1" }, async (request) => {
  if (!request.auth) {
    throw new HttpsError("unauthenticated", "Sign in to continue.");
  }

  const name = request.data?.name;
  if (typeof name !== "string" || name.trim().length === 0 || name.length > 80) {
    throw new HttpsError("invalid-argument", "Provide a name from 1 to 80 characters.");
  }

  return {
    greeting: `Hello, ${name.trim()}!`,
    createdFor: request.auth.uid,
  };
});
```

In a callable function, the submitted payload is available through `request.data`; the verified user context, when present, is available through `request.auth`. Use `HttpsError` with a supported error code so the client receives a structured failure instead of an unhelpful generic error.

## 3. Call it from a web app

Initialize Functions with the same Firebase app and the same region as the deployed callable. The client must be signed in first for this example.

```js
import { getFunctions, httpsCallable } from "firebase/functions";
import { app } from "./firebase.js";

const functions = getFunctions(app, "us-central1");
const createGreeting = httpsCallable(functions, "createGreeting");

try {
  const result = await createGreeting({ name: "Asha" });
  console.log(result.data.greeting);
} catch (error) {
  console.error(error.code, error.message);
}
```

If the callable is deployed in another region, pass that region when creating the Functions instance. A region mismatch can produce confusing connection errors. Use the exact function name exported by your backend.

## 4. Validate and authorize the full action

Input validation answers “Is the request shaped correctly?” Authorization answers “May this user do this?” They are separate checks.

For a transfer of points from one account to another, the client may send:

```js
{ recipientId: "user-b", amount: 25 }
```

The server should not accept a client-supplied `senderId` as truth. It should take the sender UID from `request.auth.uid`, verify that the recipient exists, check amount and account limits, and update balances in a transaction. Otherwise, a user can modify the request and impersonate another sender.

Avoid trusting client-calculated price, role, ownership, or permissions. Fetch the authoritative values from trusted server-side data. If the operation can be repeated, use an idempotency key or persistent operation record.

## 5. App Check and authentication

Authentication identifies the signed-in user. App Check helps verify requests originate from an attested app instance. If your client initializes App Check and the product's enforcement is configured, the callable protocol can carry the token. The server can also set callable options such as App Check enforcement according to the current SDK version and product requirements.

Neither one replaces authorization. A valid app token does not prove the user may access a particular document. A valid user token does not prove that the client should be trusted to set an admin role. Combine App Check, Authentication, input validation, authorization, and server-side rules for the operation.

For optional, security-sensitive callable configurations, check the current SDK options and test behavior in the Emulator Suite and staging. A good enforcement rollout begins with monitoring and valid client coverage rather than turning on enforcement without checking existing app versions.

## 6. Return useful errors

Common callable errors include:

- `unauthenticated`: the caller needs to sign in.
- `permission-denied`: the caller is signed in but not allowed to do this.
- `invalid-argument`: input is missing or malformed.
- `not-found`: a requested resource does not exist or should not be revealed.
- `resource-exhausted`: the caller exceeded an allowed quota.
- `internal`: an unexpected server error occurred.

Do not include secret information or internal stack traces in client-facing messages. Log diagnostic details on the server, with care not to expose personal data. The client should show a concise message and provide a sensible next action.

## 7. Test callable functions

Use the Functions emulator and Authentication emulator to test signed-in and signed-out behavior. Test valid data, missing data, malformed types, unauthorized resource IDs, repeated requests, and server failures. Set up a demo project ID where possible.

A useful test checklist:

1. Signed-out caller invokes a user-only callable → `unauthenticated`.
2. Signed-in user submits valid values → expected result.
3. Signed-in user sends a string where a number is required → `invalid-argument`.
4. User sends another user's resource ID → denied.
5. User repeats the same operation ID → no duplicate side effect.

## 8. Common mistakes

- **Wrong region:** client Functions instance points to a different region from the callable deployment.
- **Using `request.body`:** callable payload is `request.data`; the protocol handles the transport details.
- **Trusting `senderId` in the payload:** take identity from verified `request.auth` instead.
- **Returning raw errors:** map expected failures to `HttpsError` and keep private diagnostics in server logs.
- **Treating CORS as authorization:** callable and HTTP security still depend on authentication, validation, and permission checks.
- **Putting Admin SDK work in the client:** privileged code and service credentials belong only in trusted server code.

## 9. Exercises with answers

### Exercise 1: Where is the callable's input?

In a 2nd-gen callable handler, where do you read the client payload?

**Answer:** From `request.data`.

### Exercise 2: Which user ID is authoritative?

The client sends `{ senderId: "admin", recipientId: "me" }`, but the verified request UID is `student-7`. Which identity should be used as the sender?

**Answer:** `request.auth.uid`, which is `student-7`. Do not trust an identity supplied in the payload.

### Exercise 3: Pick an error code

A signed-in user asks to edit a document owned by another user. Which kind of error should the callable return?

**Answer:** `permission-denied`, assuming you do not intentionally conceal whether the document exists. If existence itself is sensitive, a `not-found` response may be part of the product's privacy design.

### Exercise 4: The callable appears missing

The function is deployed to `asia-south1`, but the client calls the default Functions region. What should you verify?

**Answer:** Initialize the client's Functions service with `asia-south1`, confirm the function name, and verify that deployment completed in that region.

### Exercise 5: Does App Check identify the user?

What does App Check prove compared with Authentication?

**Answer:** App Check helps attest that a request is from an expected app instance. Authentication identifies a signed-in user. The function still needs authorization rules for specific actions and data.

## 10. Coding challenge with solution

**Challenge:** Create a callable `addOne` that requires authentication, accepts an integer `value` from 0 through 999, and returns the incremented value. Use clear callable errors.

**Solution:**

```js
const { onCall, HttpsError } = require("firebase-functions/v2/https");

exports.addOne = onCall({ region: "us-central1" }, (request) => {
  if (!request.auth) {
    throw new HttpsError("unauthenticated", "Sign in to continue.");
  }

  const value = request.data?.value;
  if (!Number.isInteger(value) || value < 0 || value > 999) {
    throw new HttpsError("invalid-argument", "value must be an integer from 0 to 999.");
  }

  return { value: value + 1 };
});
```

Call it with `httpsCallable(functions, "addOne")({ value: 41 })`; the returned result's data is `{ value: 42 }`. Add tests for signed-out, valid, string, negative, and overly large values.

## Chapter checklist

- I know when a callable function is a better fit than a custom HTTP endpoint.
- I initialize the client Functions SDK in the deployed function's region.
- I read payloads from `request.data` and verified identity from `request.auth`.
- I validate inputs and authorize resources independently.
- I use structured callable errors and test both allowed and denied cases.

## References

- [Callable functions](https://firebase.google.com/docs/functions/callable)
