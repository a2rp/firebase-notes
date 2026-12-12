# Chapter 083: FCM Topics, Delivery, and Message Priorities

## What you will learn

This chapter explains FCM topics, when they are a good fit, how to subscribe and unsubscribe, what delivery priority means, and why a topic must never become an access-control system.

## 1. What is a topic?

A topic is a named group of app installations. An installation that subscribes to `product-news` can receive messages sent to that topic. FCM handles fanout to subscribers, so your app does not need to look up and message every installation individually.

Good topic examples:

- `public-weather-alerts`
- `product-release-notes`
- `sports-team-blue`

Poor topic examples:

- `private-account-12345`
- `admins-only`
- `patient-diagnosis-...`

Topics are designed for broad, throughput-oriented distribution of information that subscribers may receive. They are not a secure filter for confidential or account-specific content. For a personal message or a small audience requiring precise authorization, target verified installation registrations from trusted server code.

## 2. Client subscription example

The exact API name varies by platform and SDK. In Android client SDKs, a typical operation resembles:

```kotlin
FirebaseMessaging.getInstance().subscribeToTopic("product-news")
    .addOnCompleteListener { task ->
        if (task.isSuccessful) {
            // Update the UI to show the selected subscription.
        } else {
            // Show a retry option; do not claim success.
        }
    }
```

Subscription should match a clear user choice. If the user turns off a topic in settings, unsubscribe and persist the preference in your own app data. A topic subscription at FCM is delivery routing state; your preference database helps your product explain and restore the choice.

Topic names are part of your system design. Use stable, non-sensitive names, validate any dynamic topic name, and avoid embedding personal data in a topic name.

## 3. Subscribe and unsubscribe through a trusted backend

For product categories that require server-side policy, let the client request a preference change from a trusted endpoint. The server verifies the signed-in user, checks policy, then uses the Admin SDK to subscribe or unsubscribe the user's current eligible installations.

```text
POST /api/preferences/topics
Body: { topic: "product-news", enabled: true }

Server:
1. Verify the authenticated user.
2. Check that topic is in the allowlist.
3. Load only that user's current eligible installations.
4. Apply subscription change through the supported Admin SDK API.
5. Save the preference and return the result.
```

Do not accept an arbitrary topic string and blindly subscribe a caller to internal campaigns. Check the SDK's current limits and result shape; batch large subscription jobs and handle failures per installation.

## 4. Send to a topic from the Admin SDK

Example using Node.js Admin SDK:

```js
import { getMessaging } from "firebase-admin/messaging";

async function sendPublicReleaseNote() {
  return getMessaging().send({
    topic: "product-news",
    notification: {
      title: "New release",
      body: "A new version is available. Open the app to see what's changed.",
    },
    data: { type: "release_note" },
  });
}
```

Send from trusted code. Keep the notification safe for anyone who may be subscribed. An installation can remain subscribed after a user signs out or changes accounts, so a topic should not reveal private account facts.

## 5. Topic conditions

The Admin SDK can send to a boolean condition involving topic memberships, such as a message for users subscribed to one topic and not another. Conditions are convenient for simple combinations, but complex targeting can be hard to reason about and debug.

Conceptual example:

```text
'product-news' in topics && !('quiet-mode' in topics)
```

For a frequent combination of topics, it may be clearer to create a dedicated combined topic and manage membership carefully. Topic-condition syntax and limits vary by API; validate them against the current SDK before production use.

## 6. Delivery priority is not a display guarantee

Message priority influences delivery urgency and device behavior; it does not guarantee immediate arrival, visible display, or that a person reads it. Platform power management, connectivity, notification permission, app state, and user settings all matter.

Use normal priority for routine synchronization hints and non-urgent updates. Reserve high priority for genuinely time-sensitive, user-visible events that justify waking a device. Do not mark every marketing message high priority. Platforms can apply quotas or deprioritize messages that do not result in user-visible notifications.

If your app receives a message, handle it quickly. A background handler has limited execution time. Use the message as a cue to refresh data rather than performing long-running work inside the delivery callback.

## 7. A sensible subscription lifecycle

1. Explain what the topic will send.
2. Ask the user to opt in.
3. Subscribe the current installation or eligible installations.
4. Reflect the saved choice in settings.
5. Unsubscribe when the user opts out.
6. Reconcile subscriptions when installation identity changes or an installation is re-created.
7. Periodically clean stale installations and their topic mappings where your design requires it.

Topic subscription is associated with an app instance, not automatically with a human account. Account sign-out and installation changes need an explicit policy.

## 8. Common mistakes

- Using a topic to send a private message to one account.
- Putting emails, user IDs, health information, or other sensitive data in topic names.
- Subscribing users without telling them what the topic means.
- Assuming unsubscribe changes operating-system notification permission.
- Treating high priority as a guarantee of immediate display.
- Using topics for precise, confidential, low-latency delivery when a targeted send is more appropriate.
- Ignoring subscription failures and displaying “enabled” anyway.
- Forgetting old installations and topic memberships during lifecycle cleanup.

## 9. Exercises with answers

### Exercise 1

Should a topic called `bank-account-uid-98` be used to send a private balance alert?

**Answer:** No. Topic membership is not authorization and can outlive account sessions. Use a trusted backend and target only the user's currently eligible installations with a generic message; fetch the balance after authentication.

### Exercise 2

What is an appropriate topic for optional announcements that apply to all subscribers?

**Answer:** A stable, non-sensitive topic such as `product-news`, provided users clearly opt in and can opt out.

### Exercise 3

Does high priority guarantee that the notification will appear immediately?

**Answer:** No. It influences delivery urgency, but connectivity, device policies, app state, permission, and platform behavior still affect delivery and display.

### Exercise 4

The UI says “Subscribed” after sending an asynchronous subscription request, before the request finishes. What is wrong?

**Answer:** The UI claims success before it is known. It should show a pending state, then confirm only when the operation succeeds and provide a retry or error state if it fails.

### Exercise 5

What should happen when a user unsubscribes from `product-news` in app settings?

**Answer:** Update the user's preference and unsubscribe the relevant installation(s) through the appropriate SDK/API. This is separate from changing the operating-system permission.

## 10. Solved coding challenge: opt-in release topic

**Challenge:** Add an “Product news” setting that safely subscribes or unsubscribes an installation.

**Solution outline:**

```text
onUserChangesProductNews(enabled):
    show state = "saving"
    request backend preference update for allowlisted topic "product-news"

backend:
    authenticate caller
    verify topic is allowed
    resolve eligible installation(s) from server-owned records
    subscribe or unsubscribe using current supported Admin SDK API
    persist preference only after successful operation

client:
    on success: show saved preference
    on failure: restore previous switch state and offer retry
```

If the app supports anonymous topic opt-in, document that policy and avoid sending anything that assumes a signed-in account. If a device changes accounts, reconcile subscriptions according to the saved preferences.

## Chapter checklist

- [ ] I can explain when to use a topic and when to target specific installations.
- [ ] I keep topic names non-sensitive and membership user-controlled.
- [ ] I can describe the difference between app subscription and OS permission.
- [ ] I understand that priority affects urgency but does not guarantee delivery.
- [ ] I handle opt-out, failures, and stale installations deliberately.

## References

- [FCM topic messaging](https://firebase.google.com/docs/cloud-messaging/topic-messaging)
