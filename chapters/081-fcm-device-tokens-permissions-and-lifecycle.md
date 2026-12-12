# Chapter 081: FCM Device Tokens, Permissions, and Lifecycle

## What you will learn

In this chapter, you will learn how an app instance becomes addressable for push messaging, how permission differs from registration, how to save refreshed identifiers safely, and how to remove registrations that no longer work.

## 1. A device registration in plain language

An app installed on a phone or browser needs an address that the messaging service can use to route a message to that particular installation. Traditionally, client SDKs expose an FCM registration token. Firebase is also moving toward Firebase Installation ID (FID)-based registration flows in some SDKs. Treat either value as a changing delivery address for one app installation, not as a permanent user ID.

This gives us three separate concepts:

| Concept | What it means | Example |
| --- | --- | --- |
| User identity | Which signed-in account is using the app | `user_42` |
| App installation | One installed copy of the app on one device/browser profile | `install_7` |
| Messaging registration | Current identifier used to address that installation | A current FCM token or supported FID registration |

One user can have several installations: a phone, tablet, and laptop. A device can also be shared by accounts at different times. Therefore, a notification system should model installations explicitly instead of storing one token field on a user and overwriting it at every sign-in.

## 2. Permission and registration are different

Registration tells the messaging service where an app instance can receive messages. Notification permission is the operating system or browser user's choice about whether visible notifications may be shown. Permission does not prove that a token is current, and a current token does not mean the user wants every kind of alert.

A typical flow is:

1. Explain what notifications are for in context.
2. Ask the user at an appropriate time for operating-system/browser permission.
3. If allowed, obtain the current registration using the API for the selected Firebase SDK and platform.
4. Send the identifier and limited installation metadata to your authenticated server.
5. Update the server record whenever the SDK supplies a new identifier.
6. Let the user change notification preferences or turn notifications off.

Do not repeatedly prompt after a denial. Show a clear in-app explanation and let the user visit device settings if they choose.

## 3. Web example: request access after a user action

For web apps using the token-based JavaScript flow, register a messaging service worker and request permission from a meaningful user action, such as clicking an “Enable order updates” button. The SDK may prompt when `getToken` is called if permission is not already granted. Supply the project's public Web Push VAPID key. A VAPID public key is configuration, not a server secret.

```js
import { getMessaging, getToken } from "firebase/messaging";

async function enableOrderNotifications(app) {
  if (!("Notification" in window) || !("serviceWorker" in navigator)) {
    return { enabled: false, reason: "unsupported" };
  }

  const permission = await Notification.requestPermission();
  if (permission !== "granted") {
    return { enabled: false, reason: permission };
  }

  const registration = await navigator.serviceWorker.register("/firebase-messaging-sw.js");
  const messaging = getMessaging(app);
  const token = await getToken(messaging, {
    vapidKey: "YOUR_PUBLIC_WEB_PUSH_VAPID_KEY",
    serviceWorkerRegistration: registration,
  });

  await saveInstallationRegistration({ token, platform: "web" });
  return { enabled: true };
}
```

`saveInstallationRegistration` represents your own authenticated HTTPS endpoint or callable function. Do not put a privileged Admin SDK credential in browser code. Handle permission denial and registration errors in the UI; do not report success before the server has accepted the registration.

The Firebase JavaScript messaging API is evolving. If a project SDK version exposes an FID-based `register()` and `onRegistered()` flow, follow that SDK's current API and store the registration form it specifies. Avoid starting a new implementation around an API marked obsolete in the version you use. The data model and lifecycle principles in this chapter still apply.

## 4. Android and Apple platform lifecycle

On Android, the current token is delivered through the messaging service's token callback (commonly `onNewToken`). Send a changed token to your backend from that callback and also make sure a signed-in app can associate its current installation with the account. On Apple platforms, obtain and forward the current Firebase registration token using the messaging delegate callback provided by the SDK, while also handling Apple notification authorization and APNs setup.

The exact callback and permission APIs depend on platform and SDK versions. The durable rule is: read the current registration through the supported SDK, and synchronize it whenever it changes. Do not assume installation, backup restore, app-data clearing, SDK refresh, or a user changing devices will preserve the same value.

Pseudo-code for a client callback:

```text
whenMessagingRegistrationChanges(currentRegistration):
    if a user is signed in and the user opted in:
        send currentRegistration to the authenticated backend
```

If the user is signed out, the app can hold the current installation state locally and associate it after sign-in, subject to your consent design. Do not attach one person's registration to another account just because the device is shared.

## 5. A practical server-side data model

Store one record per installation. For example:

```text
users/{uid}/notificationInstallations/{installationId}
  registration: "<current registration value>"
  platform: "android" | "ios" | "web"
  notificationsEnabled: true
  topics: ["product-updates"]
  createdAt: server timestamp
  updatedAt: server timestamp
  lastSeenAt: server timestamp
```

Use a random installation document ID generated by the app or backend. Do not use the raw token as a document path: token changes would then require moving documents and can expose the token in paths, logs, and debugging screens. Restrict writes to the authenticated server or enforce that a user can modify only their own installation record. Validate allowed fields and platform values.

If your product supports signed-out notifications, use a deliberately designed anonymous installation record with consent and account-linking rules. Avoid silently keeping a device subscribed to a previous account after logout.

## 6. Logout, opt-out, and account switching

An installation registration is not authorization to read user data. Every message must be safe if delivered to the wrong device, and every deep link opened from a notification must re-check the user's authentication and access rights.

When a user signs out, choose and implement one policy:

- Remove the registration-to-user association from your backend.
- Keep an anonymous installation registration only for explicitly permitted general messages.
- Delete the local messaging token/registration if the platform and SDK flow support that action and the user is opting out completely.

When a user disables a notification category, update their preference and stop targeting that category even if platform permission remains granted. Distinguish app-level preferences from system permission.

## 7. Refresh, freshness, and invalid registrations

Registration identifiers can change. Synchronize the latest value to your server whenever the SDK reports a change and periodically update `lastSeenAt` when the app successfully opens and syncs. Use server timestamps for server-owned freshness data.

The Firebase guidance describes registrations inactive for about a month as stale by default, but a product can choose another retention window. Android FCM registrations may be considered expired after 270 days of inactivity; other platforms have their own behaviors. Do not rely on one expiration number as your cleanup strategy.

After a send, remove a registration when the FCM response unambiguously says it is unregistered/expired, such as HTTP v1 `UNREGISTERED`. `INVALID_ARGUMENT` can also indicate a bad message payload, so delete a registration for that response only after confirming the payload itself is valid. Prune old records according to your product's chosen policy and data-retention rules.

## 8. Example: authenticated registration endpoint

The following is language-neutral pseudocode for a server endpoint:

```text
POST /api/notification-installations
Authorization: authenticated user session
Body: { registration, platform, notificationsEnabled }

1. Verify the user's session and derive uid on the server.
2. Validate platform, size, and requested preference fields.
3. Never trust a uid supplied in the request body.
4. Find or create this user's installation record.
5. Store the current registration and server-side updatedAt timestamp.
6. Return success without echoing the registration in logs or response text.
```

For repeated requests, make the update idempotent: sending the same current registration twice should leave one correct record rather than create duplicate installation rows.

## 9. Common mistakes

- **Treating a token as permanent:** it may rotate; synchronize changes.
- **Storing one token per user:** it loses other devices; model installations.
- **Prompting on the first page load:** users do not yet understand the value; ask in context.
- **Assuming permission equals consent to all campaigns:** keep category preferences.
- **Trusting a client-supplied user ID:** derive the user from verified authentication.
- **Logging registration values:** avoid exposing delivery addresses through logs or analytics.
- **Deleting on every `INVALID_ARGUMENT`:** first distinguish an invalid payload from an invalid registration.
- **Sending sensitive content in a notification:** lock-screen text can be visible to others; send a generic prompt and fetch protected details after authentication.

## 10. Exercises with answers

### Exercise 1

Mina signs in on a phone and a tablet. How many installation records should the backend keep?

**Answer:** Two records, one for each app installation. Both can be associated with Mina's account, and either may refresh independently.

### Exercise 2

A user denied browser notification permission. Should the app keep calling `requestPermission()` on every visit?

**Answer:** No. Explain the feature in the UI and offer instructions to change browser settings. Repeated prompts are intrusive and may not be shown by the browser.

### Exercise 3

Why should the backend derive `uid` from the verified session rather than accept `{ "uid": "..." }` from the request?

**Answer:** A caller could replace the value with another person's ID and try to attach or alter that person's device registration. The authenticated identity must be verified server-side.

### Exercise 4

The messaging service returns `UNREGISTERED` for a registration. What should the send worker do?

**Answer:** Mark or delete that installation registration so future campaigns do not keep targeting it. Preserve any audit data only if the retention policy requires it, and do not log the raw registration.

### Exercise 5

Why is a push token not proof that a user may access the order named in a notification?

**Answer:** The token only routes a message to an app installation. The device may be shared, the user may have signed out, and access may have changed. The app must authenticate and authorize again when opening the order.

## 11. Solved coding challenge: safe registration sync

**Challenge:** Design a client-to-server sync operation that saves the current registration without trusting client identity or duplicating records.

**Solution outline:**

```text
async function syncRegistration(currentRegistration, platform, session):
    if session is missing:
        return "defer until sign-in"

    response = POST "/api/notification-installations/current"
        with session credential
        body = {
            registration: currentRegistration,
            platform: platform,
            notificationsEnabled: true
        }

    if response is unauthorized:
        clear signed-in association locally
        return "sign in again"

    if response is invalid input:
        show a non-sensitive error and record a redacted diagnostic
        return "not saved"

    return "registration synchronized"
```

On the server, verify the session, derive the user ID, validate the body, and upsert one record for the authenticated installation. Update the server timestamp. Repeating the request updates the same record. On logout, remove or anonymize the association according to the product's stated policy.

## Chapter checklist

- [ ] I can explain the difference between a user, app installation, registration, and notification permission.
- [ ] I know how to handle registration changes on my target platform.
- [ ] I can model multiple installations per account and enforce authenticated writes.
- [ ] I can explain opt-out, logout, stale-record cleanup, and invalid-send cleanup.
- [ ] I know that opening a notification must not bypass normal authentication or authorization.

## References

- [FCM registration tokens](https://firebase.google.com/docs/cloud-messaging/manage-tokens)
