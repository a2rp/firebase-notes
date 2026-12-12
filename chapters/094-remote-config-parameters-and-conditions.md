# Chapter 094: Remote Config Parameters and Conditions

## What you will learn

Remote Config lets an app read remotely managed values so a team can adjust supported behavior without publishing a new app version. This chapter covers parameters, defaults, conditions, fetching, activation, and safe use.

## 1. What Remote Config is for

Remote Config supplies values to client apps, such as a welcome message, a content limit, a feature flag, or a UI theme choice. Your app still contains behavior that reads those values. Changing a parameter cannot add new code that was never shipped.

Example:

```text
Parameter: welcome_message
Default value: "Welcome!"
Conditional value for app version 5+: "Welcome back!"
```

Remote Config values are available to the client. Do not store passwords, private API credentials, service-account keys, or other secrets in the template. A client can inspect values delivered to it.

## 2. Define in-app defaults

Always add a safe default in the app. The app must work offline, before the first fetch, and if a parameter is missing or has the wrong type.

Web example:

```js
import {
  fetchAndActivate,
  getBoolean,
  getRemoteConfig,
  getString,
} from "firebase/remote-config";

const remoteConfig = getRemoteConfig(app);
remoteConfig.defaultConfig = {
  welcome_message: "Welcome!",
  new_catalog_enabled: false,
  max_items_per_page: 20,
};

await fetchAndActivate(remoteConfig);
const welcome = getString(remoteConfig, "welcome_message");
const newCatalogEnabled = getBoolean(remoteConfig, "new_catalog_enabled");
```

Check browser support and handle fetch failures in production code. SDK API names can vary by platform; use the matching platform reference.

## 3. Fetching and activating

Fetching downloads values into a local cache. Activating makes the fetched values available to your app's getters. The SDK enforces a minimum fetch interval to reduce requests; the recommended production default for many SDKs is 12 hours. Development may use a shorter interval, but do not ship a development-only low interval to a large audience.

Two common approaches:

- **Fetch and activate at startup:** simple for non-disruptive values such as a message or flag that can be applied immediately.
- **Fetch now, activate next launch:** avoids changing a layout while the user is interacting with it.

For critical UI changes, fetch in the background and activate at a stable point, such as when the user returns to the home screen. Real-time updates are available in supported SDKs and can complement normal fetches.

Do not make the app depend on a successful fetch. Use bundled defaults and test offline behavior.

## 4. Create useful parameters

Choose names that make the value's purpose clear and define its type and safe default. Examples:

```text
welcome_message            string, default "Welcome"
new_catalog_enabled        boolean, default false
max_items_per_page         number, default 20
support_email_label        string, default "Contact support"
```

Avoid a generic key such as `value1` or encoding many unrelated settings into one undocumented string. Keep parameters small, typed, and versioned carefully. Do not use Remote Config as a general database or to deliver high-volume user-specific data.

## 5. Conditions and precedence

Conditions let the Firebase console or supported backend APIs assign values to segments, such as app version, platform, language, country, or Analytics audience. A parameter can have a default value plus one or more conditional values. When conditions overlap, the template's priority order determines which matching value is selected.

Example:

```text
Parameter: new_catalog_enabled
Default: false
Condition A: Android app version >= 5 → true
Condition B: internal testers → true
```

Review condition priority so a broad condition does not unintentionally override a narrow one. Include a fallback default for every parameter. Test each segment with a test device or supported debug mechanism before publishing.

## 6. Safe feature-flag design

Remote Config can turn on a feature only if the released client contains the feature code and is ready for it. Keep a safe fallback path. A flag should be treated as configuration, not as a security boundary.

Bad:

```text
if remoteConfig says userIsAdmin:
    allow administrative operation
```

Good:

```text
if remoteConfig says showNewAdminScreen:
    show screen only after backend authorization confirms admin role
```

The server and database rules must still enforce access.

## 7. Fetch throttling and troubleshooting

If an app fetches too often, Remote Config can throttle requests. Use the SDK's cache, minimum fetch interval, and real-time update mechanisms as designed. On a throttle error, do not immediately loop; use bounded backoff and keep the last activated/default values.

Debug checklist:

1. Confirm the app is connected to the intended Firebase project.
2. Confirm the parameter exists and is published.
3. Check app version/platform and condition match.
4. Confirm fetch completes and activation occurs.
5. Inspect typed getter and key spelling.
6. Check minimum fetch interval and throttle state.
7. Test with bundled defaults and without network.

## 8. Common mistakes

- Forgetting in-app defaults and breaking offline startup.
- Storing secrets in a client-readable template.
- Expecting a parameter to create functionality absent from the shipped binary.
- Changing UI abruptly while the user is interacting.
- Fetching on every screen or button tap.
- Using a feature flag as authorization.
- Overlapping conditions without reviewing priority.
- Shipping a low development fetch interval to production.

## 9. Exercises with answers

### Exercise 1

What should the app do if Remote Config cannot be reached on first launch?

**Answer:** Use safe bundled defaults and continue to work. Network availability must not be required for essential startup.

### Exercise 2

Can a Remote Config parameter contain a private service-account key?

**Answer:** No. Values reach client apps and should be treated as inspectable configuration, not secret storage.

### Exercise 3

What is the difference between fetch and activate?

**Answer:** Fetch downloads values into the SDK cache; activate makes fetched values available to the app's getters.

### Exercise 4

Can `show_admin_tools=true` safely grant an admin role?

**Answer:** No. It may control visibility, but backend authorization and database rules must enforce the actual permission.

### Exercise 5

Two Remote Config conditions match the same device. What decides the value?

**Answer:** The template's condition priority order. Review and test that order explicitly.

## 10. Solved coding challenge: safe catalog flag

**Challenge:** Add a remotely controlled catalog screen with a safe default and no abrupt mid-session switching.

**Solution outline:**

```text
bundled default: new_catalog_enabled = false
startup: show last activated config immediately
background: fetch according to production interval
stable transition: activate fetched config on next app launch/home entry
render: show new catalog only when flag true and client version supports it
authorization: backend still validates every protected operation
```

Test the default offline, the flag disabled, the flag enabled, an unsupported app version, and a fetch failure. Provide a rollback value that restores the old catalog while keeping the client functional.

## Chapter checklist

- [ ] I can explain parameters, in-app defaults, fetch, and activation.
- [ ] I define typed values and test condition precedence.
- [ ] I keep secrets and authorization decisions out of Remote Config.
- [ ] I handle offline, cache, throttling, and activation timing safely.
- [ ] I know that Remote Config can change shipped behavior but cannot ship missing code.

## References

- [Firebase Remote Config](https://firebase.google.com/docs/remote-config)
