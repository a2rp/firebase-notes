# Chapter 082: Send Notifications with the Admin SDK and Targeting

## What you will learn

You will learn where sending code belongs, how to target a single installation or a small set of installations, how to handle partial failures, and how to design a useful notification payload.

## 1. Send from a trusted server

The Firebase Admin SDK can send Firebase Cloud Messaging messages from trusted server code, such as a Cloud Function or backend service. Never include Admin credentials or server-only sending code in a browser or mobile app. A client can ask your backend to send an allowed notification; the backend verifies the caller, checks authorization, and builds the message.

Typical flow:

```text
User completes an action
        ↓
Client calls authenticated backend
        ↓
Backend checks permission and loads current registration(s)
        ↓
Admin SDK sends a minimal message
        ↓
Backend records outcome and removes confirmed invalid registrations
```

## 2. Notification payload and data payload

A notification payload provides user-visible title/body fields. A data payload carries string key/value data that app code can use to decide what to do. You can use either or both. Keep data small and avoid secrets or sensitive personal information. A push is a delivery hint, not the source of truth; the app should load current authorized data from your backend after the user opens it.

Example conceptual payload:

```json
{
  "notification": {
    "title": "Order update",
    "body": "There is a new update on your order."
  },
  "data": {
    "type": "order_update",
    "orderId": "order_123"
  }
}
```

Treat all values delivered to a client as untrusted input. Validate `type` against known values and authorize access to `orderId` after the app opens.

## 3. Node.js Admin SDK example

Initialize Admin SDK once in a trusted server environment using Application Default Credentials or another supported credential setup. Do not commit service-account JSON keys.

```js
import { getMessaging } from "firebase-admin/messaging";

export async function sendOrderUpdate(registration, orderId) {
  const message = {
    token: registration,
    notification: {
      title: "Order update",
      body: "Open the app to see the latest status.",
    },
    data: {
      type: "order_update",
      orderId: String(orderId),
    },
  };

  return getMessaging().send(message);
}
```

The Admin SDK and Firebase messaging identifier APIs are evolving from registration tokens toward Firebase Installation ID (FID)-based targeting. Check the current Admin SDK type supported by the installed version; use its FID-specific property where your client and SDK use that registration mode. Do not silently treat an arbitrary string as a valid identifier.

## 4. Send to a small list and inspect each result

When the same message should reach multiple installations, the Admin SDK multicast API accepts up to 500 targets in one invocation. The result list corresponds to the input order, which lets you remove only registrations that failed permanently.

```js
import { getMessaging } from "firebase-admin/messaging";

async function sendToInstallations(registrations, orderId) {
  const response = await getMessaging().sendEachForMulticast({
    tokens: registrations,
    notification: {
      title: "Order update",
      body: "Open the app to see the latest status.",
    },
    data: { type: "order_update", orderId: String(orderId) },
  });

  const invalid = [];
  response.responses.forEach((result, index) => {
    if (!result.success && isConfirmedUnregistered(result.error)) {
      invalid.push(registrations[index]);
    }
  });

  await removeInvalidRegistrations(invalid);
  return { sent: response.successCount, failed: response.failureCount };
}
```

`isConfirmedUnregistered` and `removeInvalidRegistrations` are application helpers. Match documented error codes carefully. An invalid payload is a server bug; do not delete every target just because the same malformed message failed for all of them.

For more than the per-call target limit, chunk the list and apply backpressure. Do not start hundreds of requests at once. Respect send quotas and retry only transient errors with bounded exponential backoff and jitter.

## 5. Choose the correct target

- **One installation:** use its current supported registration identifier when the message is personal or transactional.
- **A small explicit group:** load authorized installations and use a multicast send; inspect individual results.
- **A broad opt-in audience:** a topic can be appropriate for public or non-sensitive information; see the topic chapter.
- **A user account with several devices:** load every eligible installation associated with that user, then target those installations.

Never target a user's devices just because the request body says they belong to that user. Derive the user from verified authentication and query the server-owned registration records.

## 6. Data-only messages and client handling

Data-only messages give the app more control, but background execution rules vary by platform and operating system. Do not assume a background handler can run indefinitely or that every message will be delivered immediately. Keep handling fast, safe to repeat, and able to recover by fetching current server state.

```js
// Pseudocode: validate the message before acting.
function handlePush(data) {
  if (data.type !== "order_update") return;
  if (typeof data.orderId !== "string") return;

  // Show a generic alert, then fetch authorized details on app open.
  scheduleRefresh("order", data.orderId);
}
```

## 7. Common mistakes

- Sending from the client and exposing privileged credentials.
- Putting order totals, private messages, passwords, or access tokens in payload data.
- Assuming send success proves that a person saw the notification.
- Assuming delivery is exactly once; handlers and business logic should tolerate duplicates.
- Sending one message per token without checking the SDK's multicast option and target limit.
- Ignoring per-target failures in a multicast response.
- Retrying permanent errors forever or deleting registrations for transient failures.
- Using a notification to grant access instead of checking authorization in the app/backend.

## 8. Exercises with answers

### Exercise 1

Where should the Admin SDK send operation run?

**Answer:** In trusted backend code, such as a server or Cloud Function, never in an untrusted browser or mobile client.

### Exercise 2

You have 1,200 registrations and need to send the same alert. What should the sender do?

**Answer:** Divide the targets into batches within the current Admin SDK multicast limit (currently up to 500 per invocation), send with controlled concurrency, and process each response. Confirm limits for the SDK version in use.

### Exercise 3

An FCM send succeeds. Can the app conclude that the user read the alert?

**Answer:** No. A successful send response means the messaging service accepted the request, not that a device displayed it or a person read it.

### Exercise 4

Should a payload contain the full private order record?

**Answer:** No. Include a minimal event type and opaque record identifier if needed. Fetch the current record after authentication and authorization.

### Exercise 5

In a multicast response, one installation is unregistered and another times out transiently. What should happen?

**Answer:** Remove the confirmed unregistered installation. Retry the transient failure only according to a bounded retry policy; do not delete it as invalid.

## 9. Solved coding challenge: secure order notification

**Challenge:** An authenticated customer creates an order. Notify only installations currently associated with that customer.

**Solution outline:**

```text
onOrderCreated(order):
    uid = order.customerId  // trusted server-side order record
    installations = queryServerRecords(uid, notificationsEnabled = true)
    targets = installations with a current supported registration

    for each bounded batch of targets:
        send a generic title/body plus { type: "order_update", orderId }
        inspect each result
        delete only confirmed invalid registrations
        record counts and redacted error codes, never raw registration values
```

The client validates the event type, opens the order screen, and asks the backend for the order. The backend checks that the current signed-in user owns the order. Repeated order events do not change ownership or grant access.

## Chapter checklist

- [ ] I send from trusted server code and protect Admin credentials.
- [ ] I can choose a single target, multicast, or a broad topic appropriately.
- [ ] I keep payloads small and free of secrets.
- [ ] I process partial failures and retry transient errors safely.
- [ ] My app re-fetches sensitive data and checks authorization after opening a notification.

## References

- [Send messages with Admin SDK](https://firebase.google.com/docs/cloud-messaging/send/admin-sdk)
