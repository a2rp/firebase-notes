# Chapter 095: Remote Config Rollouts and Safe Client Updates

## What you will learn

Remote Config rollouts expose a feature to a controlled portion of users, measure results, and let a team expand or roll back. This chapter explains safe rollout design, monitoring, compatibility, and recovery.

## 1. What is a rollout?

A rollout gradually changes a Remote Config parameter for a target population. The application must already contain the feature and read the parameter. Firebase assigns installations to rollout/control groups and provides results for supported configurations.

Example flag:

```text
new_checkout_enabled = false (control/default)
rollout value for selected group = true
```

The rollout can answer whether enabling the feature changes stability or key product metrics compared with a control. It is not a substitute for tests, staged app-store release, or a security review.

## 2. Prepare before exposing users

Before creating the rollout:

1. Ship the feature code behind a safe default-off flag.
2. Test both the old and new paths.
3. Ensure the backend remains compatible with both client versions.
4. Add Crashlytics and Analytics instrumentation for meaningful outcomes.
5. Decide the user segment, rollout percentage, primary metrics, guardrails, and rollback owner.
6. Confirm the current SDK requirements for rollout monitoring.

Do not assume a remote flag can instantly update every device. Clients fetch and activate configuration according to their SDK behavior, cache, and connectivity.

## 3. Increase exposure gradually

A sensible rollout may proceed through steps such as:

```text
Internal testers → small production cohort → larger cohort → 100%
```

For each step, wait long enough to observe real behavior, compare against the control, and check guardrails. Remote Config rollout behavior may reserve an equal-sized control group. In current guidance, a rollout percentage must be 50% or less unless rolling out to 100%, due to control-group allocation. Check the current console/API restrictions when configuring it.

Small samples can be noisy. Do not declare success after only a handful of users unless the issue is a clear severe crash or security failure.

## 4. Define metrics and guardrails

Primary metrics show whether the feature meets its goal, for example `checkout_completed` or successful task creation. Guardrails protect quality, such as crashes, ANRs, failed requests, or abandonment.

Example plan:

```text
Goal: increase successful checkout completion
Primary metric: confirmed purchase key event per eligible user
Guardrails: crash-free sessions, payment API failure rate, support contacts
Rollout stages: 5% → 20% → 50% → 100% after review
Pause condition: material rise in payment failures or critical crashes
```

Use metrics with consistent definitions and enough volume. Analytics data can be delayed and is not a transaction ledger.

## 5. Monitor and make a decision

After publishing, review:

- how many eligible installations fetched the rollout value;
- enabled, control, and not-yet-fetched groups;
- Crashlytics issues and stability comparison;
- Analytics key events and engagement metrics;
- app version and device breakdown;
- qualitative user/support feedback.

If results indicate a regression, stop expanding the rollout and revert the parameter to its previous value or use the rollout rollback action. If a bug affects all users or the code is fundamentally unsafe, ship a code fix as well. A flag cannot remove a vulnerability from code that still runs.

## 6. Safe rollback design

The old path must remain usable while the new path is rolled out. Keep the flag behavior conservative if config is unavailable, and ensure the server API accepts both clients during rollout. Avoid deleting old server fields or changing data formats until the new version is widely adopted and compatibility is verified.

Rollback is easier when:

- the feature flag is checked at one central boundary;
- both states are tested;
- no irreversible data migration happens just because a user saw the flag;
- a kill switch has a safe default;
- rollout ownership and response thresholds are agreed in advance.

## 7. Real-time updates and activation timing

Real-time Remote Config can fetch published changes promptly in supported SDKs and configurations. It does not mean every visual change should apply immediately. Do not change a critical form halfway through a user's interaction. Fetch in the background, then activate at an intentional point such as next launch or a safe navigation boundary.

## 8. Common mistakes

- Enabling code that was not shipped in the client.
- Starting at a large percentage without a control/guardrail plan.
- Measuring success with an event that fires before the action succeeds.
- Ignoring SDK prerequisites for rollout monitoring.
- Assuming every device has fetched the latest template.
- Forgetting backend compatibility with old and new clients.
- Treating a flag as a security control or a full rollback of shipped code.
- Expanding despite a rising critical issue.

## 9. Exercises with answers

### Exercise 1

Can a Remote Config rollout deliver an entirely new checkout implementation that was never included in the app binary?

**Answer:** No. The app must already contain both the feature implementation and logic for reading the parameter.

### Exercise 2

Why is a control group useful?

**Answer:** It provides a comparison population so the team can estimate whether the feature changed metrics rather than confusing general traffic variation with feature impact.

### Exercise 3

The new feature increases the purchase event but also causes payment API failures. Should the rollout expand?

**Answer:** No. A guardrail is worsening. Pause expansion and investigate before continuing.

### Exercise 4

Why should backend APIs support both old and new clients during a rollout?

**Answer:** Users adopt app updates gradually and some devices may not fetch the new config. Both code paths can coexist for a while.

### Exercise 5

Does reverting a feature flag fix a security flaw in code already shipped to every device?

**Answer:** It may disable the affected path for clients that receive the config, but it is not a complete code removal or guaranteed instant fix. Ship a corrected version and enforce security on the backend.

## 10. Solved coding challenge: staged safe rollout

**Challenge:** Prepare a new catalog experience with a default-off flag and a measurable rollout.

**Solution:**

```text
Client release:
  include old and new catalog paths
  bundled default new_catalog_enabled = false
  use stable activation point and handle fetch failure
  log catalog_viewed and catalog_action_completed consistently

Backend:
  keep old and new request formats compatible
  authorize every catalog operation normally

Rollout:
  target a test cohort first
  expose a small eligible percentage and preserve control group
  monitor crashes, request errors, and completion key event
  expand only after guardrails hold
  pause and roll back parameter on regression
```

Test config unavailable, old clients, new clients, and a rollback before launch. Define who watches results and how quickly the team will respond.

## Chapter checklist

- [ ] I know that the feature code must already be shipped before a rollout.
- [ ] I define a control, success metric, guardrails, and owner.
- [ ] I increase exposure gradually and account for delayed config fetches.
- [ ] I keep backend contracts compatible through the rollout.
- [ ] I can pause/rollback configuration and understand when a code fix is still required.

## References

- [Remote Config rollouts](https://firebase.google.com/docs/remote-config/rollouts)
