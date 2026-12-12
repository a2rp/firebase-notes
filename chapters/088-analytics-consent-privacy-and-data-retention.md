# Chapter 088: Analytics Consent, Privacy, and Data Retention

## What you will learn

This chapter explains how to plan Analytics collection around user choice, configure collection behavior, avoid sensitive data, set retention deliberately, and think through deletion. These notes teach implementation concepts; privacy obligations depend on the product, users, and applicable rules, so get qualified review for your situation.

## 1. Start with data purpose

Before collecting an event, ask:

1. What product question does this data answer?
2. Is the data needed, or would an aggregate/coarser value work?
3. Could the value identify or reveal something sensitive about a person?
4. What choice or consent should the user have?
5. How long should the data be retained and who can access it?
6. How will opt-out, account deletion, and data requests be handled?

Collecting less makes systems easier to explain, secure, and maintain. Avoid logging free text by default; it may contain names, health details, credentials, or other information users did not expect to send to analytics.

## 2. Consent and collection are separate decisions

Your product may need to delay or disable Analytics collection until the user makes a choice. Firebase Analytics provides platform-specific ways to disable and re-enable collection, and consent APIs for applicable consent categories. Exact configuration differs by Android, Apple, and web SDK versions.

Conceptual startup flow:

```text
1. Read the saved privacy choices before initializing/collecting where possible.
2. Apply the user's analytics and advertising consent states using supported APIs.
3. Enable collection only for the categories the user selected.
4. If the user changes a choice, update SDK state and persist the preference.
5. Test a fresh install and a returning install with each choice.
```

If you need a no-collection default before consent, configure the SDK's documented manifest/plist setting or supported runtime setting for your platform. Do not rely on a UI banner alone while the SDK is collecting in the background.

## 3. Example: user changes analytics preference

This illustrative web example uses the current modular API shape. Verify the consent type names and supported behaviors for the SDK version and platform in your application.

```js
import {
  setAnalyticsCollectionEnabled,
  setConsent,
} from "firebase/analytics";

async function applyPrivacyChoice(analytics, choice) {
  // Apply consent categories using the values supported by your SDK.
  await setConsent({
    analytics_storage: choice.analytics ? "granted" : "denied",
    ad_storage: choice.advertising ? "granted" : "denied",
  });

  setAnalyticsCollectionEnabled(analytics, choice.analytics);
  await savePrivacyChoiceToAccount(choice);
}
```

The saved preference must be available early on the next launch, before collection resumes. Do not treat the code snippet as a complete legal consent banner; explain purposes in clear language and preserve a user's choice.

## 4. User IDs and identity boundaries

Do not use an email address, phone number, or other direct personal identifier as an Analytics user ID or event parameter. If a product uses an analytics user identifier, use an appropriately scoped pseudonymous ID and follow the Analytics rules and your data design. A pseudonymous ID is still data that may be regulated or re-identifiable when combined with other information.

Also avoid sending user IDs that are reused across unrelated systems unless the design has been reviewed. Keep the mapping between an account and analytics identifier access-controlled.

## 5. Retention and data minimization

Choose the shortest retention period that still answers the intended product questions. Analytics properties expose data-retention settings for certain user-level/event data; set them intentionally and understand what each setting covers. Standard aggregate reports and exported data can have different retention and deletion behavior from raw event-level data.

For every field, specify:

```text
Purpose: what question it answers
Owner: which team uses it
Sensitivity: public / internal / personal / sensitive
Retention: when it is removed or aggregated
Deletion: what happens on account deletion or request
```

Do not assume deleting a Firebase Authentication user automatically erases every Analytics record, BigQuery export, or external copy. Deletion is a workflow that can involve multiple services and datasets.

## 6. Opt-out, deletion, and exported data

When a user withdraws a choice, stop future collection according to your design. Determine whether previously collected data should be deleted, restricted, or retained in aggregated form, then implement the supported process for the Analytics property and any exports. Firebase's general user-data deletion tools do not automatically cover every possible Analytics or BigQuery dataset; check each service's supported deletion path.

For an account deletion pipeline, maintain a clear checklist:

1. Disable or stop future data collection where applicable.
2. Delete the account's application data in Firebase services.
3. Submit Analytics deletion requests through the supported Analytics mechanism if required.
4. Delete or expire matching exported records in BigQuery and other destinations as required.
5. Record completion without retaining the very personal data that was meant to be removed.

Make deletion requests safe to retry and track each service's completion state.

## 7. Privacy-safe event examples

Better:

```text
Event: search
Parameters: category = "books", result_count = 8
```

Risky:

```text
Event: search
Parameters: search_term = "my private medical diagnosis and full name"
```

Better:

```text
Event: support_request_submitted
Parameter: support_category = "billing"
```

Risky:

```text
Event: support_request_submitted
Parameter: entire_ticket_body = "..."
```

If detailed free text is needed for customer support, collect it in the support system with clear purpose and controls rather than silently copying it into Analytics.

## 8. Common mistakes

- Showing a consent dialog while collection was already enabled.
- Assuming consent for one purpose automatically covers another.
- Sending direct identifiers or private free text as event parameters.
- Assuming pseudonymous means anonymous.
- Assuming account deletion clears Analytics, exports, and backups automatically.
- Leaving developer traffic in production reports.
- Choosing a long retention period because it is the default.
- Making privacy choices impossible to revisit.

## 9. Exercises with answers

### Exercise 1

The app needs to wait for the user's Analytics choice. Is hiding the analytics screen enough?

**Answer:** No. Configure collection to remain disabled until the choice is applied using the supported platform settings/APIs. Verify on a clean install that no unintended collection occurs before the choice.

### Exercise 2

Can the app use an email address as an Analytics event parameter to connect events?

**Answer:** Do not send direct identifiers such as email as Analytics event data. Use an approved pseudonymous design if an identifier is necessary and reviewed.

### Exercise 3

Does deleting a Firebase Authentication account necessarily remove historical Analytics events and BigQuery exports?

**Answer:** No. Those systems may require separate deletion or retention workflows. Inventory every destination and use its supported process.

### Exercise 4

Which is more privacy-preserving: raw search text or a predefined search category and result count?

**Answer:** The category and count are generally more privacy-preserving because raw text may reveal personal or sensitive information.

### Exercise 5

Why should a consent preference be applied early on the next app launch?

**Answer:** If collection starts before the saved choice is applied, data may be collected contrary to the user's selection.

## 10. Solved coding challenge: consent-aware analytics startup

**Challenge:** Start an application without Analytics collection until a stored preference is loaded. Enable or disable collection after the user chooses.

**Solution outline:**

```text
startup:
    configure platform default so collection starts disabled if required
    load stored privacy choice before analytics collection
    initialize analytics in the supported order
    apply consent categories
    enable collection only if analytics choice is granted

on choice update:
    update consent API
    update collection-enabled state
    persist choice
    confirm state to user
```

If the preference cannot be loaded, use the product's privacy-safe default rather than silently assuming consent. Add integration tests for first launch, returning user who opted in, returning user who opted out, and withdrawal after opt-in.

## Chapter checklist

- [ ] I can explain why consent, collection state, and product preference must align.
- [ ] I minimize event data and avoid direct identifiers or sensitive free text.
- [ ] I choose retention and deletion behavior deliberately.
- [ ] I know account deletion may require separate Analytics and export workflows.
- [ ] I test fresh-install and returning-user consent states.

## References

- [Google Analytics privacy](https://firebase.google.com/docs/analytics/configure-data-collection)
