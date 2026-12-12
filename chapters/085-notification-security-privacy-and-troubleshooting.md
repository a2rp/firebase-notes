# Chapter 085: Notification Security, Privacy, and Troubleshooting

## What you will learn

Push messaging is useful, but it crosses app, backend, browser/operating-system, and user-preference boundaries. This chapter gives you a safe design checklist and a repeatable troubleshooting method.

## 1. Treat notifications as public surfaces

A notification can appear on a lock screen, shared computer, car display, smartwatch, or screen recording. Assume that anyone near the device may see its title and body. Prefer a neutral prompt such as “There is a new account update. Open the app to view it” over exposing an account balance, private message, medical detail, or reset code.

Do not send passwords, session cookies, access tokens, payment credentials, or private documents in an FCM payload. FCM delivery is not a replacement for your application's encrypted, authenticated data API. On click, authenticate again as required and fetch the current record from a protected service.

## 2. Separate delivery, permission, consent, and authorization

- **Delivery registration:** identifies an app installation that can be targeted.
- **System permission:** allows the OS/browser to display visible notifications.
- **Product preference/consent:** records which categories the person wants.
- **Authorization:** determines what data the signed-in person may access.

These are separate controls. Turning off one category should stop that category even if system permission remains on. An accepted registration never grants access to a database record.

## 3. Send only from trusted code

Keep Admin SDK credentials and message-sending decisions on a trusted backend. A client request should describe an allowed business event, not provide an arbitrary target and message body to send.

Safer flow:

```text
Client asks to notify about order 123
Backend verifies session and order ownership
Backend reads current eligible installations
Backend constructs a generic payload
Backend sends and inspects per-target results
```

Avoid a public endpoint such as `POST /send` that accepts any `token`, `title`, and `body`. Such an endpoint can be abused to send spam or target other people's devices.

## 4. Limit and protect registration data

Messaging registrations are routing identifiers. Store them only where needed, restrict database access, and avoid printing them in logs, analytics, crash reports, or support screenshots. Use a user-to-installation model that supports multiple devices and account switching. Provide deletion and opt-out behavior according to your data practices.

For client writes, prefer an authenticated backend that derives the user ID from a verified session. If clients write directly to a database, rules must restrict writes to the caller's own records and validate fields; never allow a client to write another user's registration document.

## 5. Protect the notification click route

Validate the message type and route. Do not directly trust a URL, document path, role, or user ID from notification data. Use an allowlisted route and then check the signed-in user's permissions against current server data.

```js
function routeForPush(data) {
  if (data?.type === "order_update" && typeof data.orderId === "string") {
    return `/orders/${encodeURIComponent(data.orderId)}`;
  }
  return "/inbox";
}
```

Encoding the identifier prevents malformed path syntax; it does not authorize the user. The order endpoint must still verify ownership.

## 6. Troubleshooting by layer

When a notification does not arrive, avoid changing random settings. Check each layer in order:

1. **Client capability:** Does this browser/device support the relevant FCM APIs?
2. **Permission:** Is the browser/OS permission granted? Is app-level preference enabled?
3. **Registration:** Did the latest supported SDK registration succeed and reach your server?
4. **Target selection:** Did your backend select the correct current installation or topic?
5. **Sender:** Did the Admin SDK accept the message? Was the payload valid for the platform?
6. **Delivery state:** Is the device online, background-restricted, or using focus/do-not-disturb settings?
7. **Handler:** Does the correct foreground, background, or service-worker handler run?
8. **Display:** Is the notification duplicated, suppressed, or missing a required channel/category setup?
9. **Click:** Does the click open the expected safe route, and can the user access the resource?

Record message IDs, timestamps, platform, redacted error codes, and aggregate counts where useful. Do not record raw registration strings or sensitive notification content.

## 7. Common delivery symptoms

| Symptom | First checks |
| --- | --- |
| Send call rejects immediately | Credentials, project match, API setup, message shape, target format |
| One device never receives | Current registration, permission, account/install association, platform handler |
| Background works but foreground appears silent | Foreground callback and in-app UI behavior |
| Duplicate display | Notification payload plus custom display handler both showing a notification |
| Topic message misses a device | Subscription result, topic name, stale registration, app instance lifecycle |
| Click opens wrong page | Click configuration, service-worker handler order, route validation |
| Only some multicast targets fail | Inspect each response in input order and classify permanent vs transient errors |

## 8. Retry policy

Retry only failures that may recover, such as temporary network or server conditions. Use exponential backoff with jitter, a maximum attempt count, and a queue or scheduled retry when needed. Do not retry invalid payloads, unauthorized sends, or permanently unregistered installations indefinitely.

If the operation is triggered by a business event, include an event ID and design for duplicate processing. The same order event may be retried after a timeout even if the first send was accepted.

## 9. Privacy checklist before launch

- Notification content is safe for a lock screen.
- User-facing categories are clear and can be controlled.
- The system permission prompt follows an explanation and user action.
- The backend authorizes every send and does not trust client-supplied user IDs.
- Registration values are access-controlled and omitted from logs.
- A sign-out/account-switch policy prevents cross-account notifications.
- Push opens a route that re-authenticates and authorizes data access.
- Retention and deletion follow the product's documented policy.
- Test messages use non-sensitive sample data.

## 10. Exercises with answers

### Exercise 1

Is “Your test result is positive: [condition]” a safe lock-screen notification?

**Answer:** Usually not. It discloses sensitive information to anyone who can see the device. Use a neutral message and show details only after authentication in the protected app.

### Exercise 2

A send succeeds but no notification appears. Does that prove FCM is broken?

**Answer:** No. The send may have been accepted while permission, device state, app handler, target registration, notification settings, or connectivity prevents visible display. Check each layer.

### Exercise 3

Why shouldn't a public client endpoint accept any target registration supplied by the caller?

**Answer:** A malicious or buggy caller could send messages to registrations they do not own. The backend should authenticate, authorize the event, and select targets from server-controlled records.

### Exercise 4

What should the backend log for a partial multicast failure?

**Answer:** Safe diagnostics such as the message/event ID, platform, aggregate counts, and documented error code. Avoid raw registration values and private message content.

### Exercise 5

A push contains `orderId=123`. Is it safe to open that order without a server check?

**Answer:** No. The identifier is only a navigation hint. The order endpoint must confirm that the current user is authorized to view order 123.

## 11. Solved coding challenge: notification incident checklist

**Challenge:** A release-update push reaches 70% of test devices. Write a small investigation plan without exposing private data.

**Solution:**

```text
1. Capture one test event ID, send time, project, target platform, and sender result.
2. Compare target counts with successful and failed per-target results.
3. For failed targets, classify errors as invalid registration, transient, or payload/configuration.
4. For accepted targets, verify registration freshness, permission, preference, and app state.
5. Inspect service-worker/native handler logs with registration values redacted.
6. Reproduce with a test account and generic content.
7. Fix the identified layer, resend to a small test set, then expand.
8. Remove only confirmed invalid registrations and bound transient retries.
```

Do not send a large campaign repeatedly while diagnosing; it can spam users and obscure the evidence.

## Chapter checklist

- [ ] I keep sensitive data out of notification text and payloads.
- [ ] I separate registration, permission, preferences, and authorization.
- [ ] I authorize sends on a trusted backend and protect registration records.
- [ ] I troubleshoot delivery one layer at a time and redact logs.
- [ ] I use bounded retries and remove only confirmed invalid targets.

## References

- [FCM security](https://firebase.google.com/docs/cloud-messaging/server-environment)
