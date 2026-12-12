# Chapter 084: Web Push Notifications and Service Workers

## What you will learn

This chapter builds a mental model for browser push, explains the service worker's role, shows how foreground and background messages differ, and covers permission, links, testing, and common failure points.

## 1. What browser push needs

Web push lets a browser receive a notification even when the site page is not currently open. The browser's push service wakes the registered service worker, which can display a notification or pass work to the page.

A Firebase web messaging setup typically needs:

- A site served in a secure context, normally HTTPS. Local development on `localhost` is usually treated as secure by browsers.
- A browser that supports the required Push API and service worker features.
- A service worker registered for the correct site scope.
- User permission for notifications.
- A configured Web Push VAPID public key and Firebase messaging registration.
- A trusted server that sends messages through FCM.

Support is not universal. Check the browser at runtime and provide a graceful fallback such as an in-app inbox.

## 2. Ask for permission in context

Do not prompt on the first page load. First explain the benefit, such as delivery updates, then let the user click a button. A browser permission request can be denied, and the application should respect that result.

```js
async function askForNotificationPermission() {
  if (!("Notification" in window)) {
    return { allowed: false, reason: "unsupported" };
  }

  if (Notification.permission === "granted") {
    return { allowed: true };
  }

  if (Notification.permission === "denied") {
    return { allowed: false, reason: "denied-in-browser-settings" };
  }

  const result = await Notification.requestPermission();
  return { allowed: result === "granted", reason: result };
}
```

Permission allows the browser to display notifications; it does not automatically enroll the user in every product category.

## 3. Register a service worker

A service worker is a script the browser can run separately from the page. It must be served from an allowed scope on the same origin. For a site hosted at the root, a common filename is `firebase-messaging-sw.js`.

```js
const registration = await navigator.serviceWorker.register(
  "/firebase-messaging-sw.js"
);
console.log("Push worker scope:", registration.scope);
```

The scope matters: a worker under `/app/` generally controls only pages in that path. Verify the actual registered worker in browser developer tools when debugging.

## 4. Register with current Firebase web messaging APIs

The Firebase JavaScript messaging API is transitioning from token-based registration to Firebase Installation ID (FID)-based registration. In current modular SDK references, `register()` establishes the FID-based registration and `onRegistered()` reports the FID. The older `getToken()` API is marked obsolete in current API references; use the API supported by the SDK version installed in your app.

Illustrative modular SDK client setup:

```js
import { getMessaging, onRegistered, register } from "firebase/messaging";

const messaging = getMessaging(app);
const stopListening = onRegistered(messaging, async (fid) => {
  await saveInstallationRegistration({
    registration: fid,
    platform: "web",
  });
});

await register(messaging, {
  vapidKey: "YOUR_PUBLIC_WEB_PUSH_VAPID_KEY",
  serviceWorkerRegistration: registration,
});

// Call stopListening() when the application no longer needs this listener.
```

This is a learning example: initialize `app` with your Firebase web configuration, check browser support before creating messaging, and handle asynchronous errors. The VAPID public key may be present in client configuration; private service-account credentials must never be.

## 5. Foreground message handling

When the site page is active, register `onMessage()` in the page. Decide whether to show an in-page banner, update an unread count, or refresh a view. Avoid showing duplicate notifications if the foreground UI already presents the update.

```js
import { getMessaging, onMessage } from "firebase/messaging";

const messaging = getMessaging(app);
const stop = onMessage(messaging, (payload) => {
  const type = payload.data?.type;
  if (type === "order_update") {
    showInAppBanner("There is an update. Open your orders to view it.");
  }
});
```

Validate message fields and avoid injecting message text into HTML. A push payload is external input even if it originated from your server.

## 6. Background message handling

When the page is in the background, the service worker handles messages. Firebase's modular SDK in a service worker may need bundling because service worker module support and project setup can vary. Follow the installed SDK's supported build approach.

Illustrative worker code for a bundled modular setup:

```js
import { initializeApp } from "firebase/app";
import { getMessaging, onBackgroundMessage } from "firebase/messaging/sw";

const app = initializeApp(firebaseConfig);
const messaging = getMessaging(app);

onBackgroundMessage(messaging, (payload) => {
  const title = payload.notification?.title ?? "You have an update";
  const options = {
    body: payload.notification?.body ?? "Open the app to view it.",
    data: { type: payload.data?.type ?? "general" },
  };

  return self.registration.showNotification(title, options);
});
```

If a notification payload is already handled automatically by the SDK/browser, do not display a second copy in a custom handler. Test notification-only, data-only, and combined payloads in both foreground and background states.

## 7. Handle notification clicks safely

Click actions should open a same-origin or otherwise explicitly trusted HTTPS destination. Treat a URL from notification data as untrusted: allowlist paths, reject unexpected schemes and origins, and require the user to authenticate before showing private data.

```js
self.addEventListener("notificationclick", (event) => {
  event.notification.close();

  const destination = new URL("/inbox", self.location.origin);
  event.waitUntil(clients.openWindow(destination.href));
});
```

Register custom `notificationclick` behavior before importing FCM functions if the SDK guidance for your version requires it, because library setup may install its own handler.

## 8. Local and production testing

Use HTTPS in a production-like environment. Verify each layer:

1. The browser supports the required APIs.
2. Permission status is `granted`.
3. The service worker registers and controls the intended page.
4. Firebase registration succeeds and the backend stores the current identifier.
5. The server sends a test message to that registration.
6. Foreground and background handlers behave as intended.
7. Clicking a notification opens a safe route.

Test at least one supported Chromium browser and the browsers that matter to your users. Private browsing, restrictive settings, extensions, and OS focus modes may change behavior.

## 9. Common problems

- **No service worker found:** check file path, origin, scope, and registration result.
- **Permission denied:** respect the state; the user may need to change browser settings.
- **Registration fails:** check HTTPS, VAPID configuration, browser support, and Firebase project setup.
- **Background message not handled:** confirm worker build/import format and browser console errors.
- **Works on localhost but not deployed:** compare HTTPS, scope, hosting headers, and worker path.
- **Duplicate notifications:** avoid showing a custom notification when automatic display already occurs.
- **Click opens a bad path:** use a fixed/allowlisted route and validate data.
- **FID not stored:** attach `onRegistered()` and sync it to an authenticated backend.

## 10. Exercises with answers

### Exercise 1

Why does a web push app need a service worker?

**Answer:** The worker can receive and handle push events separately from the currently open page, including when the page is in the background.

### Exercise 2

Should a site show the browser permission prompt as soon as the home page loads?

**Answer:** Usually no. Explain the feature first and request permission after a clear user action so the choice has context.

### Exercise 3

The app uses `getToken()` from an old tutorial. What should the developer do?

**Answer:** Check the installed Firebase SDK and current API reference. Current JavaScript API references mark `getToken()` obsolete and recommend the FID-based `register()`/`onRegistered()` flow where supported.

### Exercise 4

The background handler shows two identical notifications. Name two things to inspect.

**Answer:** Check whether the payload contains a notification that the SDK/browser displays automatically, and whether custom `onBackgroundMessage` code also calls `showNotification()`.

### Exercise 5

Why should a click handler not navigate to any URL included in a message without checking it?

**Answer:** The data might be malformed or unsafe. A fixed route or strict origin/path allowlist avoids opening an unexpected destination, and private content still requires authentication.

## 11. Solved coding challenge: complete web push flow

**Challenge:** Add a user-controlled “Enable order updates” flow with safe foreground and background handling.

**Solution outline:**

```text
button click:
    check browser messaging support
    explain the feature and request permission
    if not granted: show a respectful fallback
    register the correct service worker and scope
    attach onRegistered listener
    call the current FCM register API with VAPID + worker registration
    send the resulting FID to authenticated backend
    show success only after backend saves it

foreground message:
    validate data.type
    show a small in-page banner

background message:
    display one generic notification
    on click, open a fixed /orders route
    authenticate and fetch current authorized order data
```

Add loading, denied, unsupported, network-error, and retry states. Never put service-account credentials in the web bundle.

## Chapter checklist

- [ ] I can describe HTTPS, permission, service worker, VAPID, and FCM registration roles.
- [ ] I can handle foreground and background messages separately.
- [ ] I can test worker scope, registration, delivery, display, and click behavior.
- [ ] I validate notification data and use safe click destinations.
- [ ] I check current SDK APIs rather than relying on obsolete token-only examples.

## References

- [FCM web setup](https://firebase.google.com/docs/cloud-messaging/js/client)
