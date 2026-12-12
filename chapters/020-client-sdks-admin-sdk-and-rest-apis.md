# Chapter 020: Client SDKs, Admin SDKs, and REST APIs

Firebase can be accessed through client SDKs, server-side Admin SDKs, and product-specific HTTP APIs. These options are not interchangeable: they have different authentication models, security boundaries, platform behavior, and intended uses.

## Learning goals

After this chapter, you can:

- Choose between a client SDK, Admin SDK, and REST API for a task.
- Explain how client requests are protected by Firebase Security Rules.
- Explain why privileged server libraries need careful IAM and validation.
- Recognize that different REST APIs use different authentication methods.
- Avoid putting privileged credentials in client applications.

## Client SDKs

Client SDKs run in a user's application: a browser, mobile app, or supported game client. They provide platform-aware APIs for user-facing work such as signing in, reading application data, or uploading files. For products that support Firebase Security Rules, rules evaluate client requests and can use the authenticated user identity to decide what is allowed.

Example:

```text
Signed-in mobile app -> request to read the user's private profile
Firestore rules      -> allow only if the requested document belongs to that user
```

Client code is under the user's control. A malicious client can alter parameters, call APIs directly, or skip the interface. Therefore, validate access at the backend.

## Admin SDKs and server libraries

Admin SDKs run in trusted server environments and perform administrative or backend work. They can manage users, send notifications, read or write data, and call other product APIs. For Firestore and other server libraries, requests commonly use privileged cloud credentials and are not evaluated by end-user Firestore Security Rules; access is controlled by the server identity and IAM instead.

Use a server library when you need trusted authority, such as:

- Sending a notification after verifying a business event.
- Creating accounts in an administrative workflow.
- Running a data migration.
- Validating a purchase or role change.

Keep server credentials outside browser and mobile code. Apply least privilege, validate every incoming request, and avoid granting broad access when narrower permissions are possible.

## REST APIs

REST APIs expose HTTP endpoints for specific Firebase or Google Cloud products. They can be useful for server integrations, scripts, clients without a suitable SDK, or testing. The authentication method depends on the API. Some user-facing endpoints use a Firebase user's credentials and an API key as project configuration; management or privileged APIs use OAuth and appropriate IAM permissions.

Do not assume that all Firebase REST APIs behave identically. Read the API's authentication requirements, quotas, error formats, and security behavior. A project API key is not a private password, but it can identify the project and may be subject to restrictions; a service-account private key is highly sensitive.

## Choosing the tool

| Situation | Typical choice | Why |
| --- | --- | --- |
| A user reads their own app data from a web page | Client SDK | Platform-aware and can use user identity with rules. |
| A trusted server sends an FCM message after validating a purchase | Admin SDK or secured server API | The server holds authority and can validate the event. |
| A script calls a specific product endpoint | Product REST API or supported SDK | Useful for automation; authentication and permissions must match the API. |
| Bulk database maintenance | Server/Admin SDK or cloud client library | Privileged operation that must run in a controlled environment. |

Prefer an official SDK when it fits. It often handles platform-specific behavior and can reduce manual HTTP work. Use REST when there is a clear need and you understand its authentication, retry, and error behavior.

## Example: safe server endpoint

Suppose the client asks to mark an order paid. The client should not call an Admin API directly. A safe outline is:

1. Client sends the order ID to a server endpoint with its Firebase ID token.
2. Server verifies the token.
3. Server checks that the order belongs to the user and that payment was confirmed by a trusted payment provider.
4. Server uses an Admin SDK to update the order.
5. Server returns a minimal result to the client.

The client cannot mark itself as paid merely by changing a local button or request field.

## REST request shape

A generic HTTP request often has this shape:

```text
POST /some/product/api/resource
Authorization: Bearer <credential appropriate for this API>
Content-Type: application/json

{ "field": "value" }
```

This is only a shape, not a working endpoint. The real URL, method, token type, and body are specific to the API. Never paste live bearer tokens into a repository, support ticket, or public log.

## Errors and retries

When using REST directly, inspect the HTTP status and response body. Handle timeouts and transient failures with bounded retries and backoff where the API supports retrying. Do not blindly retry a non-idempotent operation such as creating a payment or sending a notification; it might happen twice.

Use idempotency keys or application-level deduplication when the operation needs exactly-once-like behavior. An HTTP request timing out does not prove the server did not process it.

## Exercise 1: choose the boundary

Choose the safer approach for each operation.

1. A signed-in user reads their profile.
2. A server verifies an order and then updates a protected record.
3. A browser app stores an Admin private key so it can delete any account.

### Answers

1. A client SDK with rules that limit access to the user's own profile.
2. Trusted server code using an Admin SDK after validating identity and order state.
3. Unsafe. Move the privileged operation to a trusted server; never put the private key in browser code.

## Exercise 2: identify the authentication type

An endpoint's guide says it requires OAuth credentials with a cloud role. Is a Firebase user's email address enough to call it?

### Answer

No. An email address is not an authorization credential. Follow that API's OAuth/IAM requirements and run the call from an appropriately authorized environment. Verify whether the user identity should also be checked by the application.

## Coding challenge: design a retry-safe operation

A mobile app asks the server to create a one-time invitation. The request times out and the user taps “Retry.” Describe a design that prevents duplicate invitations.

### One possible solution

The client sends a stable request ID with the invitation request. The server authenticates the caller, validates the invitee and permission, then writes an invitation using that request ID as a unique key or checks an idempotency record before creating it. A retry with the same request ID returns the original result rather than creating a second invitation. The server credentials remain private.

## Quick review

- Client SDKs are for user-facing operations and should be protected by rules.
- Admin SDKs have privileged authority and belong in trusted environments.
- REST APIs differ; inspect each API's auth, permissions, quotas, and retry behavior.
- A project API key and a service-account private key are different kinds of values.
- Validate server requests and design retry behavior for non-idempotent operations.

## Check your understanding

1. Do Admin SDK Firestore requests use client security rules? **No.** Server libraries use privileged credentials and IAM controls.
2. Is every Firebase REST API authenticated the same way? **No.** Requirements depend on the specific API.
3. What should you do after a timeout on a create operation? **Use bounded retry logic and deduplication or idempotency before repeating it.**

## References

- [Firebase Admin SDK](https://firebase.google.com/docs/admin/setup)
