# Chapter 087: Analytics Key Events, Audiences, and Debugging

## What you will learn

This chapter shows how to identify important outcomes, define audiences, debug incoming events, and avoid treating Analytics reports as a live transaction system. In current Google Analytics language, important outcomes are generally called **key events**; older materials may call them conversions.

## 1. Events versus key events

An event records that something happened. A key event marks an event that represents an important business outcome, such as a completed sign-up, subscription, or purchase. Not every event should be a key event. Marking too many actions as important makes the reports less useful.

Example:

```text
page_view            = ordinary event
begin_checkout       = ordinary event describing intent
purchase             = key event when payment is confirmed
```

Choose outcomes that match a measurable goal. A product team might care about `trial_started`; a marketplace might care about a valid `purchase` event.

## 2. Define audience questions first

An audience is a group of users or app instances that match criteria over time. Examples:

- People who completed sign-up but have not made a purchase.
- People who used a feature during the last 14 days.
- People who started onboarding but did not complete it.

Write the business question before building an audience. Define entry conditions, exclusions, time windows, and what action will use the audience. Audiences can be used in supported Firebase/Analytics integrations such as messaging or Remote Config; eligibility and propagation may not be instantaneous.

Example audience definition in plain language:

```text
Name: Onboarded, no purchase
Include: sign_up event occurred
Exclude: purchase event occurred
Use: show a helpful first-purchase tip
```

## 3. Key event design and validation

Before marking an event as a key event, check:

1. It describes a completed outcome, not merely a button tap.
2. It fires once per real outcome, not once per screen render.
3. Its event name and parameters are stable and correctly typed.
4. It does not include unnecessary personal or sensitive data.
5. The business team agrees what the metric means.

For payment reporting, client-side Analytics should not replace a payment ledger. Use the confirmed transaction source for financial records and reconcile discrepancies.

## 4. DebugView for development

DebugView helps inspect events from a development device with low delay. Regular event uploads are typically batched, so ordinary reports may lag. Use DebugView during instrumentation to confirm:

- the expected event name appears;
- it appears at the right moment and only once;
- parameters have the expected values and types;
- user properties change as intended;
- errors or rejected parameters are visible in the device logs.

Enable debug mode only on dedicated test devices. On Android, Firebase documentation provides an `adb` property command to enable a named app package and `.none.` to disable it. Apple and browser workflows use their platform-specific debug setup. Follow the current SDK guide for the target platform.

Developer/debug events may still be included in BigQuery export by default. Configure an Analytics developer-traffic data filter if you need to keep test traffic out of reports or exports, and verify filter behavior before relying on it.

## 5. Example: debug a sign-up funnel

Suppose the funnel is:

```text
sign_up_started → sign_up → profile_completed
```

Instrument only real transitions. If DebugView shows `sign_up` but not `profile_completed`:

1. Confirm the profile-save operation succeeds.
2. Check whether the code path calls `logEvent` after success.
3. Inspect the event spelling, case, parameters, and debug-device selection.
4. Check SDK logs for invalid names or parameters.
5. Confirm consent and collection are enabled for the test environment.

Do not add a new event every time a user retries an unsuccessful save unless that attempt itself answers a useful product question.

## 6. Key event and audience examples

For an online course:

```text
Events: course_viewed, lesson_started, lesson_completed, enrollment_completed
Key event: enrollment_completed
Audience: lesson_started but no lesson_completed in the chosen period
```

For a task app:

```text
Events: task_created, task_completed, reminder_enabled
Key event: task_completed (if this is the product's chosen success metric)
Audience: reminder_enabled and active in the last 7 days
```

The correct key event depends on the product question, not on which event sounds most impressive.

## 7. Common mistakes

- Marking `button_click` as success before the server confirms the action.
- Making dozens of events key events and losing focus.
- Assuming an audience immediately contains a specific user after an event.
- Using Analytics to decide whether a user is authorized to access data.
- Debugging in a production user account with real personal information.
- Forgetting debug traffic may be included in exports.
- Comparing metrics across app versions that changed event definitions without documenting the change.

## 8. Exercises with answers

### Exercise 1

Should `begin_checkout` normally be treated as equivalent to a completed purchase?

**Answer:** No. It represents the start of checkout. A purchase key event should reflect a confirmed completed transaction according to the business definition.

### Exercise 2

An audience is “signed up but no purchase.” What is the exclusion condition?

**Answer:** Exclude users who triggered the `purchase` event, using the intended time window and event definition.

### Exercise 3

Why does DebugView show events that are not yet in a standard report?

**Answer:** DebugView is intended for low-delay development validation; normal uploads and reports can have processing delays.

### Exercise 4

Can an audience condition grant access to a protected Firestore document?

**Answer:** No. Audience membership is an analytics/targeting classification, not an authorization check. Enforce access through authentication and security rules/backend logic.

### Exercise 5

What should you verify before using `enrollment_completed` as a key event?

**Answer:** Confirm it only fires after enrollment succeeds, fires once per actual enrollment, has stable parameters, and represents an agreed business outcome.

## 9. Solved coding challenge: validate a key event

**Challenge:** Log `enrollment_completed` only after the server confirms enrollment, then define a useful audience.

**Solution:**

```js
async function enroll(courseId) {
  const result = await api.enroll(courseId);
  if (!result.ok) return { ok: false };

  logEvent(analytics, "enrollment_completed", {
    course_category: safeCategory(result.courseCategory),
  });

  return { ok: true };
}
```

Test that a failed API response logs no completion event. After validating this in DebugView, mark the event as a key event if it is the agreed product outcome. Create an audience that includes `lesson_started` and excludes `enrollment_completed` or the relevant completion event, then use it only for an appropriate, privacy-reviewed follow-up experience.

## Chapter checklist

- [ ] I understand the current “key event” terminology and its older “conversion” name.
- [ ] I mark only meaningful, correctly triggered outcomes as key events.
- [ ] I can design an audience from a clear question, criteria, and exclusions.
- [ ] I know how to validate event data with DebugView and platform logs.
- [ ] I keep analytics targeting separate from authorization and financial records.

## References

- [Analytics events](https://firebase.google.com/docs/analytics/events)
