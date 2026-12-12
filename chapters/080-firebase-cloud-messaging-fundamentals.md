# Chapter 080: Firebase Cloud Messaging Fundamentals

Firebase Cloud Messaging (FCM) lets a trusted server send messages to an app instance on Android, iOS, or the web. A message can display a notification, tell the app that new data is available, or carry small data fields that the app handles.

FCM is a delivery service, not a database or a guarantee that a device is online. Design your app so important information can still be fetched from its database when a message is delayed, duplicated, or not received.

## 1. The FCM message path

FCM delivery has four main parts:

1. Your app registers with FCM and obtains an app-instance registration token.
2. A trusted server builds a message for a token, topic, or other supported target.
3. The FCM backend accepts and routes the request.
4. A platform transport delivers to the device, and the client app displays or handles it.

The transport differs by platform: Android uses Google's Android transport, Apple devices use APNs, and web apps use the web push protocol. Platform settings and permission requirements matter even though you send through a shared Firebase product.

For automated and privileged sending, use a trusted backend such as Cloud Functions with the Firebase Admin SDK or the FCM HTTP v1 API. Never put service account credentials or server authorization in a mobile/web client.

## 2. Notification and data messages

FCM supports two common payload styles:

| Message | Purpose | Typical handling |
| --- | --- | --- |
| Notification payload | Contains user-visible title/body | SDK/platform can display it automatically when the app is backgrounded |
| Data payload | Contains custom key/value fields for app logic | App code handles it |
| Combined | Contains both notification and data fields | Platform may display notification while app handles data depending on app state |

Example conceptual payload:

```json
{
  "notification": {
    "title": "Your order is ready",
    "body": "Open the app to view the pickup details."
  },
  "data": {
    "type": "order_ready",
    "orderId": "order-482"
  }
}
```

Treat data fields as hints for navigation or synchronization, not as permission to reveal data. When a user opens the notification, fetch the authoritative order from the backend and verify that the signed-in user may read it.

## 3. App state changes how messages are handled

Message behavior can differ when an app is foregrounded, backgrounded, or not running. In the foreground, client code often receives the message and decides whether to show an in-app banner or local notification. In the background, notification messages may be displayed by the platform automatically. Data messages rely on application handling and have platform-specific delivery constraints.

Web apps need a service worker for background push behavior. Foreground messages can be handled by the page's Messaging SDK callback. Apple apps must configure APNs credentials and platform notification permissions. Android notification behavior depends on OS version and user permission settings.

Do not design a critical workflow that only works when a background callback executes. Use push to notify or wake the user, then retrieve current data from your backend.

## 4. Ask for permission respectfully

On iOS and web, users control whether notifications are allowed. Request permission at a meaningful time, such as after the user enables a notification-related feature. Explain the value first. If the user declines, keep the main application usable and provide a settings path when appropriate.

Do not show the permission prompt repeatedly. Keep a local state that records whether the user has already made a choice, and follow platform guidance about when the system allows prompting again.

## 5. FCM does not store application data

A push message should be small and short-lived. Do not send full account records, private documents, passwords, or secrets in a notification payload. Push content may appear on a locked screen and could be visible to someone holding the device.

Use an opaque identifier such as `orderId` and fetch details after authentication. Notification body text should avoid sensitive information. If a device receives a message while offline, delivery timing depends on message options, platform rules, and device state.

## 6. Choose message targets

- **Registration token:** send to one app installation/device. Tokens rotate and must be maintained; Chapter 081 covers this in detail.
- **Topic:** send to a group of subscribed app instances, such as users interested in a public news category. Do not use a topic as authorization for private data.
- **Condition or targeted audience:** use when supported and appropriate for broad campaigns; carefully validate who should receive it.

For a private user notification, keep a server-side mapping between a user and that user's current installation tokens. Apply access checks before sending, and remove tokens that are no longer valid.

## 7. Delivery options and limits

Messages may include platform-specific options such as priority, expiration/TTL, collapse behavior, or deep links. These settings affect how messages are delivered, but do not turn FCM into a guaranteed real-time channel. Respect platform delivery policies and avoid high-priority messages for routine background synchronization.

Payload size is limited and platform-specific. Keep messages compact, send only the fields needed to route or refresh the app, and retrieve larger content from authenticated APIs.

## 8. Test a notification safely

Start with a test app instance and a non-sensitive message. Verify:

- Permission state and platform setup.
- Foreground, background, and terminated behavior.
- Notification tap routing.
- Message handling when the app is signed out.
- Invalid/expired tokens and offline devices.
- That private data is fetched only after authorization.
- That sending credentials exist only in trusted server configuration.

Use a staging project and test users. A successful send response means FCM accepted the request; it does not prove that a user saw or opened the notification.

## 9. Exercises with answers

### Exercise 1: Pick a message type

You want the app to receive `orderId` and fetch current order details from the server. Which payload style can carry this small routing value?

**Answer:** A data payload, optionally combined with a user-visible notification. The app must fetch the authoritative order and verify access.

### Exercise 2: Is FCM a database?

Can you rely on a push payload as the only stored copy of a user's notification history?

**Answer:** No. Store important application events in an appropriate database. FCM is a delivery transport, not your durable application data store.

### Exercise 3: Send a password reset link in notification data?

Should a private reset token be included in a push payload?

**Answer:** No. Push payloads can be exposed on lock screens or device logs. Use a secure authentication flow and avoid sending secrets in notification content.

### Exercise 4: What does a send success mean?

FCM returns a message ID. Does that prove the recipient read the notification?

**Answer:** No. It indicates the request was accepted/processed for delivery; it does not prove display, delivery at a specific time, or user interaction.

### Exercise 5: Which target for private account alerts?

Should a private account alert be sent through a broad topic or a verified user's current device tokens?

**Answer:** Use server-managed tokens associated with the intended user's account, and verify the authorization before sending. A topic is not a private access-control boundary.

## 10. Coding challenge with solution

**Challenge:** Design a minimal notification message for a “new comment” event. Include a short title, a generic body, and a comment ID for routing. Explain what the client must do after the tap.

**Solution:**

```json
{
  "notification": {
    "title": "New comment",
    "body": "Open the app to view the conversation."
  },
  "data": {
    "type": "comment_created",
    "commentId": "comment-29"
  }
}
```

After the tap, the app should sign the user in if needed, fetch the comment from the server, verify that the user may read its parent conversation, and then open the right screen. The payload itself must not be treated as proof of permission.

## Chapter checklist

- I can describe the FCM backend, transport layer, and client SDK roles.
- I understand notification, data, and combined payloads.
- I account for different app states and platform permissions.
- I use a trusted server to send messages and keep payloads small.
- I treat push as a signal to fetch current authorized data, not as durable storage.

## References

- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
