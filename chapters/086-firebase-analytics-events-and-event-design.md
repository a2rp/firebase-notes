# Chapter 086: Firebase Analytics Events and Event Design

## What you will learn

You will learn what an analytics event represents, how to choose names and parameters, how to log a web event, how to avoid noisy data, and how to verify that events are useful before shipping them.

## 1. What is an event?

An event is a record that something happened in an app or website. Examples include a screen being viewed, a user completing sign-up, a search being submitted, or a purchase finishing. Some events are collected automatically when Analytics is configured. You add events for important actions that automatic collection does not describe well.

Think of an event as a small sentence:

```text
Event name: search
Parameters: search_term = "blue shoes", result_count = 12
```

The name says what happened; parameters describe useful context. Define a stable event plan before instrumenting every button.

## 2. Prefer recommended events when they fit

Firebase Analytics/Google Analytics provides recommended events for common actions such as `sign_up`, `login`, `search`, `select_content`, and commerce actions like `purchase`. Use the recommended name and parameter meanings when they accurately describe your action. This improves consistency and enables relevant reports and features.

Do not rename a standard action into many variations such as `login_google`, `login_email`, and `login_apple` if a single `login` event with a `method` parameter expresses the same action. Consistent dimensions make comparisons easier.

Example conceptual web code:

```js
import { getAnalytics, logEvent } from "firebase/analytics";

const analytics = getAnalytics(app);

function trackSignUp(method) {
  logEvent(analytics, "sign_up", { method });
}

function trackSearch(searchTerm, resultCount) {
  logEvent(analytics, "search", {
    search_term: searchTerm,
    result_count: resultCount,
  });
}
```

Use the matching SDK API for your platform. Analytics may not be supported in every browser or runtime, so initialize it only after checking support and your consent requirements.

## 3. Design custom events around questions

Before adding a custom event, write the question it should answer. For example:

| Product question | Useful event | Example parameters |
| --- | --- | --- |
| Do people use saved filters? | `filter_saved` | `filter_type`, `source_screen` |
| Which onboarding step loses users? | `onboarding_step_completed` | `step_name`, `step_number` |
| Are users finding search results? | `search` | `search_term` only if safe, `result_count` |
| Do people complete checkout? | Recommended commerce events | item and transaction parameters |

Pick names that describe completed actions consistently. Use parameters for values that vary. Avoid creating a unique event name for every product, user, screen, or value.

## 4. Naming and parameter rules

Event names are case-sensitive. Use a consistent style, commonly lowercase words separated by underscores. Names and parameter keys must follow the platform's documented limits and reserved-name rules. A common practice is to start with a letter and use letters, digits, and underscores. Avoid reserved prefixes such as `firebase_`, `google_`, and `ga_` for custom keys.

For standard Analytics properties, there is a limit on distinct event names (commonly 500). Keep the taxonomy small. Parameters should use stable types: do not send `result_count` as a number on some events and a text string on others.

Good:

```js
logEvent(analytics, "filter_saved", {
  filter_type: "price_range",
  source_screen: "catalog",
});
```

Avoid:

```js
logEvent(analytics, "filter_saved_for_user_9281_at_2026_12_10", {
  email: "person@example.invalid",
  free_text: "all private notes from the screen",
});
```

The second example creates a high-cardinality event name and sends personal/free-text data that should not be collected casually.

## 5. Do not send personal or sensitive information

Do not send names, email addresses, phone numbers, raw search text that may contain personal data, authentication values, payment details, or private message contents unless you have a reviewed and appropriate data design. Prefer coarse categories, random non-identifying IDs when permitted, or counts.

For example, log `search_result_count: 0` or a safe `search_category: "shoes"` instead of a raw query that might include a person's name or health concern. Review all event parameters, including automatic values and error text.

## 6. Avoid duplicate and misleading events

An event should represent a defined point in the user journey. If both a button click and a server transaction log the same thing as `purchase`, you can double-count purchases. Prefer a trusted source for business-critical facts and use distinct names for intent versus completion:

```text
begin_checkout = user starts the checkout flow
purchase = purchase is confirmed according to the business transaction
```

For retrying client code, ensure one user action does not accidentally log twice due to duplicate event handlers or component re-renders. Analytics is for aggregate product measurement, not an accounting ledger.

## 7. Create a small event plan

Keep a table in your project with:

- Business question
- Event name and whether it is recommended or custom
- Trigger condition
- Parameters and types
- Privacy classification
- Expected owner/source
- How the team will verify it

Example:

```text
Question: Do users finish onboarding?
Event: onboarding_step_completed
Trigger: after the step is saved successfully
Parameters: step_name (string), step_number (number)
Privacy: no user-entered content
Verification: debug view in a test build
```

## 8. Debugging and verification

Analytics reports are not always instantaneous. Use the platform's debug tools during development, test on a separate development property where practical, and verify event name and parameter values. Check that the event fires once at the intended point and that consent settings behave as designed.

Troubleshooting sequence:

1. Confirm the Analytics SDK is initialized and supported in this runtime.
2. Confirm the user action reaches the intended code path.
3. Confirm the event name is valid and not reserved.
4. Inspect the debug output for the exact name and parameters.
5. Check consent and collection settings.
6. Wait for standard reporting delays before concluding the data is missing.

Never test by sending real customer personal information.

## 9. Common mistakes

- Logging every click without a product question.
- Creating a separate event name for every parameter value.
- Sending personally identifying or sensitive user-entered text.
- Treating analytics counts as authoritative financial records.
- Logging a completion event before the operation succeeds.
- Changing a parameter's type between app versions.
- Expecting regular reports to update instantly.
- Forgetting consent requirements and data collection settings.

## 10. Exercises with answers

### Exercise 1

Should `login_google` and `login_email` be two different event names?

**Answer:** Usually use the recommended `login` event with a `method` parameter, such as `google` or `email`, if those values fit the platform's documented event guidance.

### Exercise 2

An app logs `purchase` when a user taps “Pay,” before the payment provider confirms success. What is the problem?

**Answer:** It measures intent as a completed purchase and can overcount failed payments. Use an event for checkout initiation and log purchase completion only when the transaction is confirmed.

### Exercise 3

Why should custom event names remain a small, stable set?

**Answer:** A changing or very large event vocabulary is hard to analyze and can exceed distinct-name limits. Put changing values in parameters with consistent types.

### Exercise 4

A search box may contain a person's phone number. What should the event send?

**Answer:** Avoid sending raw text. Send a safe category or aggregate such as result count, after reviewing the data and consent design.

### Exercise 5

The event is present in debug output but absent from a standard report immediately. What should you check?

**Answer:** Check that the app is using the expected Analytics property and that consent/collection settings permit it, then allow for standard reporting delays.

## 11. Solved coding challenge: instrument a saved filter

**Challenge:** Track the successful save of a catalog filter without logging personal data or duplicates.

**Solution:**

```js
async function saveCatalogFilter(filter) {
  const saved = await api.saveFilter(filter);
  if (!saved.ok) throw new Error("Could not save filter");

  logEvent(analytics, "filter_saved", {
    filter_type: normalizeFilterType(filter.type),
    source_screen: "catalog",
  });

  return saved.value;
}
```

`normalizeFilterType` returns one of a small set of safe categories such as `price_range`, `brand`, or `availability`. The event runs after the server confirms the save, not on every render. It excludes user-entered text and the user's email. Add a test that invokes the save once and verifies exactly one event call after a successful response and zero calls after a failed response.

## Chapter checklist

- [ ] I can describe what a well-designed event represents.
- [ ] I prefer recommended event names and parameters when they fit.
- [ ] I can define a small, consistent custom event taxonomy.
- [ ] I avoid personal/sensitive values and duplicate completion events.
- [ ] I know how to verify events with development debug tools.

## References

- [Google Analytics for Firebase](https://firebase.google.com/docs/analytics)
