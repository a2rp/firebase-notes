# Chapter 062: HTTP Functions and Webhooks

An HTTP function runs when an HTTP request reaches its URL. It is useful for a small API endpoint, a backend task called by your app, or a webhook sent by an outside service. The handler reads the request and must send a response that tells the caller what happened.

An HTTP URL is not automatically private. Anyone who knows or discovers it may be able to send requests unless the function checks authentication and authorization. Hiding the URL is not security.

## 1. Request and response basics

An HTTP request has a method, path, headers, and sometimes query parameters and a body. Common methods include:

- `GET`: retrieve information.
- `POST`: submit information or request an action.
- `PUT` or `PATCH`: replace or update data.
- `DELETE`: request deletion.

The response includes a status code, headers, and usually a body. For example, return `200` for a successful read, `201` for a created resource, `400` for invalid input, `401` for missing authentication, and `500` for an unexpected server error.

## 2. Build a small JSON API endpoint

The following 2nd-gen example accepts JSON containing a name, validates it, and returns a JSON greeting. It uses an explicit CORS origin for a browser app. Replace the example origin with the exact production origin you control.

```js
const { onRequest } = require("firebase-functions/v2/https");

exports.greet = onRequest(
  {
    region: "us-central1",
    cors: ["https://app.example.com"],
  },
  async (req, res) => {
    if (req.method !== "POST") {
      return res.status(405).json({ error: "Use POST." });
    }

    const name = req.body?.name;
    if (typeof name !== "string" || name.trim().length === 0 || name.length > 80) {
      return res.status(400).json({ error: "Provide a name from 1 to 80 characters." });
    }

    return res.status(200).json({ message: `Hello, ${name.trim()}!` });
  },
);
```

The handler returns after sending each response. This prevents later code from accidentally attempting to send a second response. CORS controls which browser origins can read a response; it does not authenticate callers and does not block scripts or server-to-server requests.

## 3. Call the endpoint from a browser

```js
const response = await fetch("https://REGION-PROJECT.cloudfunctions.net/greet", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "Riya" }),
});

const result = await response.json();
if (!response.ok) {
  throw new Error(result.error ?? "The request failed.");
}
console.log(result.message);
```

Use the URL printed after deployment. In local development, point the request to the Functions emulator. Do not copy a live production URL into tests that should run locally.

## 4. CORS is not access control

Cross-Origin Resource Sharing (CORS) is a browser policy. It determines which web pages may make certain cross-origin calls and read the response. It does not prevent a command-line tool, another server, or a modified client from calling the endpoint.

For an endpoint used by your own web app:

- Allow only the origins you control when possible.
- Allow only the HTTP methods and headers that the app needs.
- Still authenticate and authorize sensitive actions on the server.
- Validate every body field and enforce size limits.

For an external webhook, the caller is a server, not a browser, so CORS is normally irrelevant. Do not turn on permissive CORS as a workaround for an authentication or network issue.

## 5. Webhooks from other services

A webhook provider sends an HTTP request when an event happens. A safe handler should:

1. Accept only the expected method and content type.
2. Verify the provider's signature using the exact raw request bytes and a secret.
3. Reject invalid signatures before trusting the body.
4. Validate event type and required fields.
5. Process the event idempotently, since providers may retry delivery.
6. Return a response promptly; offload long work to a queue or background task.

Many providers sign the raw request body using HMAC. Parsing and re-serializing JSON can change whitespace or key order and therefore break signature verification. The example below demonstrates the shape of verification; adapt the header format and signed message construction to the provider's official specification.

```js
const crypto = require("node:crypto");
const { onRequest } = require("firebase-functions/v2/https");
const { defineSecret } = require("firebase-functions/params");

const webhookSecret = defineSecret("PAYMENT_WEBHOOK_SECRET");

function verifyHmacSha256(rawBody, signatureHeader, secret) {
  if (typeof signatureHeader !== "string") return false;

  // This example expects a header like: sha256=<hex digest>.
  const suppliedHex = signatureHeader.startsWith("sha256=")
    ? signatureHeader.slice("sha256=".length)
    : "";
  if (!/^[a-f0-9]{64}$/i.test(suppliedHex)) return false;

  const expected = crypto.createHmac("sha256", secret).update(rawBody).digest();
  const supplied = Buffer.from(suppliedHex, "hex");
  return supplied.length === expected.length && crypto.timingSafeEqual(supplied, expected);
}

exports.paymentWebhook = onRequest(
  { region: "us-central1", cors: false, secrets: [webhookSecret] },
  async (req, res) => {
    if (req.method !== "POST") return res.status(405).send("Method not allowed");
    if (!req.is("application/json")) return res.status(415).send("Expected JSON");

    const signature = req.get("x-provider-signature");
    if (!verifyHmacSha256(req.rawBody, signature, webhookSecret.value())) {
      return res.status(401).send("Invalid signature");
    }

    const event = req.body;
    if (!event || typeof event.id !== "string" || typeof event.type !== "string") {
      return res.status(400).send("Invalid event");
    }

    // Store/process event.id idempotently before applying important side effects.
    console.log("Verified webhook event", event.id, event.type);
    return res.status(200).json({ received: true });
  },
);
```

This is a teaching pattern, not a universal webhook protocol. Providers differ in signature header names, timestamp checks, signed payload format, and encoding. Read the provider's requirements, reject stale timestamps when supported, and use a secret in Secret Manager rather than hard-coding it. Add the secret to the function when deploying and set a local test value with the emulator's supported local secret mechanism.

## 6. Authentication and input validation

For a custom HTTP API, Firebase Authentication is not automatically checked just because a request comes from a Firebase app. One approach is to send a Firebase ID token in an `Authorization: Bearer ...` header, verify it with the Admin SDK, and use the verified UID to authorize the operation. An ID token proves a user identity; your code must still check whether that user may perform the requested action.

Treat all request data as untrusted. Validate:

- The method and content type.
- The size and shape of the body.
- Required fields and allowed values.
- User identity, ownership, and role.
- Any resource IDs against server-side records.

Do not return stack traces, secret values, or raw database errors to the caller. Log enough context to debug, while avoiding unnecessary personal or sensitive data.

## 7. Errors, retries, and response time

Return clear status codes and stable error messages. Do not keep an HTTP request open while doing long video conversion, bulk data processing, or repeated external API calls. Verify the incoming request, record the task, return an accepted response, and process the task with a reliable background mechanism.

Webhook providers may retry when they do not receive a successful response. If the function charges a card or sends an email and then crashes before responding, the provider may deliver the same event again. Use the provider event ID as an idempotency key and persist processed state before repeating an irreversible action.

## 8. Exercises with answers

### Exercise 1: Does CORS protect an endpoint from scripts?

The endpoint allows only `https://app.example.com`. Does this stop a Python script from sending a request?

**Answer:** No. CORS is enforced by browsers. The server must authenticate, authorize, and validate requests independently.

### Exercise 2: Choose the status code

The endpoint supports only `POST`, but a client sends `GET`. Which response code is appropriate?

**Answer:** `405 Method Not Allowed`, optionally with an `Allow: POST` header.

### Exercise 3: Why verify raw bytes?

Why can parsing webhook JSON and then serializing it again break an HMAC signature?

**Answer:** The re-serialized body can have different whitespace, escaping, or key order. The signature is based on the exact bytes sent by the provider.

### Exercise 4: What does a valid webhook signature prove?

Does a valid signature prove the event should be applied to any user account in your app?

**Answer:** No. It indicates the payload matches a request signed with the shared secret, according to the provider's protocol. Your handler must still validate event content, account mapping, and allowed actions.

### Exercise 5: Why might the provider send the same event again?

The function completed an action but timed out before returning `200`. What might the provider do?

**Answer:** It may retry delivery. Use a persisted event ID or another idempotency strategy to avoid repeating side effects.

## 8. Coding challenge with solution

**Challenge:** Create an HTTP endpoint that accepts only `POST`, validates that `req.body.count` is an integer from 1 to 100, and returns JSON with the doubled value.

**Solution:**

```js
const { onRequest } = require("firebase-functions/v2/https");

exports.doubleCount = onRequest({ region: "us-central1", cors: false }, (req, res) => {
  if (req.method !== "POST") {
    return res.status(405).json({ error: "Use POST." });
  }

  const { count } = req.body ?? {};
  if (!Number.isInteger(count) || count < 1 || count > 100) {
    return res.status(400).json({ error: "count must be an integer from 1 to 100." });
  }

  return res.status(200).json({ result: count * 2 });
});
```

For a public endpoint, add authentication or a suitable abuse-control plan. Test success, invalid JSON, missing `count`, values outside the range, unsupported methods, and unauthorized requests.

## Chapter checklist

- I can read a request's method, headers, query, and body and send one complete response.
- I understand CORS and know it is not authentication.
- I validate input and authorize every sensitive action on the server.
- I verify webhook signatures using raw bytes and a secret.
- I account for duplicate webhook delivery and return promptly.

## References

- [HTTP functions](https://firebase.google.com/docs/functions/http-events)
