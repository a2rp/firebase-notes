# Chapter 093: App Quality Insights and Release Monitoring

## What you will learn

This chapter connects testing, crash reporting, performance, and release decisions. You will learn how to monitor a rollout, prioritize issues by user impact, use alerts thoughtfully, and make a decision to continue, pause, or roll back.

## 1. App quality is more than “no crashes”

Quality includes stability, responsiveness, compatibility, accessibility, correct behavior, and a good recovery path when a service is unavailable. Use several signals together:

- Crashlytics crashes and non-fatal issues.
- Crash-free users/sessions where supported by the SDK and product configuration.
- Performance traces and network latency.
- Test Lab and automated test results.
- Support reports, reviews, and product metrics.

A low crash rate does not prove the app is correct. A login button that silently does nothing may create no crash and still be a serious defect.

## 2. Monitor a release in stages

Before release:

1. Run automated tests and a representative Test Lab matrix.
2. Confirm Crashlytics is receiving reports and release symbols are uploaded.
3. Verify important performance traces and alerts.
4. Write a release checklist and identify a person who can pause the rollout.

During a gradual rollout:

1. Watch version uptake and crash-free trends.
2. Look for new or regressed issues and spikes in a single issue.
3. Compare with previous releases using equivalent metrics.
4. Inspect device/OS/version clusters and reproduce the top issue.
5. Continue only when signals are acceptable.

After full release, continue watching trends and keep a known-good rollback or hotfix plan.

## 3. Release Monitoring dashboard

Firebase's Release Monitoring dashboard is powered by Crashlytics and focuses on recent mobile app releases. It can show release uptake, stability metrics, comparisons, and issues. It is not supported for web apps, and some metrics/features require minimum Crashlytics SDK versions and sufficient release activity. Check the current dashboard prerequisites for your platform and SDK rather than assuming a blank dashboard means there are no crashes.

The dashboard may show a waiting state when a build has not reached the required activity threshold or when the SDK does not provide the necessary session data. Confirm app configuration, SDK version, and report ingestion first.

## 4. Understand crash-free metrics

Crash-free users and crash-free sessions answer different questions:

- **Crash-free users:** proportion of users who did not experience a crash in the selected period.
- **Crash-free sessions:** proportion of sessions that did not end in a crash.

One person can have many sessions. A small group of people with repeated crashes can affect user-based and session-based metrics differently. Always include the time window and population when discussing a number.

Metrics can also vary with app version adoption. Compare the same release cohorts or use the release dashboard's comparison tools rather than comparing unrelated date ranges.

## 5. Alerts and ownership

Crashlytics can alert for new issues, regressions, trends, and (for supported mobile apps) increasing issue velocity. Some features require SDK support and explicit alert configuration. Web alerting options differ. Configure a route to the person or team that can act, and ensure someone owns triage.

An alert is a signal, not an automatic incident classification. Create a simple response rule:

```text
New severe issue → check affected users and release version
Issue above impact threshold → pause rollout and investigate
Regression after prior fix → reopen issue and verify regression test
Transient test-only issue → label and keep out of customer incident queue
```

## 6. Prioritize by impact and reproducibility

When several issues appear, prioritize using:

- number and percentage of affected users/sessions;
- severity of lost or corrupted user work;
- whether the feature is critical (login, payment, safety);
- which versions and devices are affected;
- ability to reproduce and availability of a workaround;
- timing relative to a new release.

Do not prioritize solely by the number of stack traces. One severe crash in a critical flow may be more urgent than many low-impact reports.

## 7. Example release decision

Suppose a new version has a modest rollout and a new issue affects a growing share of users during sign-in:

1. Confirm the issue is from the new production build, not a debug build.
2. Check affected user/session rate and platform/version breakdown.
3. Reproduce using a test account and relevant device/OS.
4. If sign-in is blocked for a meaningful group, pause expansion while investigating.
5. Prepare a fix or rollback based on the release process.
6. Validate the correction in a test build and watch the next rollout stage.

The threshold depends on product impact. A safety-critical app may need a much lower tolerance than a cosmetic feature.

## 8. Common mistakes

- Looking only at total crash counts without affected-user context.
- Treating a blank release dashboard as proof of perfect stability.
- Comparing releases with different SDK/metric support without noting it.
- Ignoring ANRs, slow startup, or network failures because crash rate is good.
- Sending alerts to a channel nobody monitors.
- Expanding a rollout while a critical issue is still unexplained.
- Rolling back based on one noisy test-device report without checking impact.
- Failing to verify the fix after rollout.

## 9. Exercises with answers

### Exercise 1

Why should a team look at crash-free users and crash-free sessions?

**Answer:** They measure impact from different perspectives. One user can have multiple sessions, so the metrics can reveal whether a smaller group is repeatedly affected.

### Exercise 2

The Release Monitoring page says it is waiting for more users. Does that prove the build has no issues?

**Answer:** No. The dashboard may require a supported SDK version and sufficient activity. Check prerequisites and Crashlytics ingestion.

### Exercise 3

A new release has a crash in a non-critical settings screen affecting one test device; another has a smaller crash rate that blocks sign-in for a subset. Which deserves priority?

**Answer:** The sign-in issue usually has higher user impact because it blocks a critical flow. Confirm affected users and reproducibility before deciding.

### Exercise 4

Why must an alert have an owner?

**Answer:** An alert without a person or team responsible for triage may be ignored, even when it signals a real regression.

### Exercise 5

Should a crash count be compared between a 1% rollout and a full rollout without normalization?

**Answer:** No. The exposed user population differs. Compare rates, cohorts, time windows, and relevant version data.

## 10. Solved coding challenge: a release go/no-go checklist

**Challenge:** Create a repeatable quality gate for a mobile release candidate.

**Solution:**

```text
GO only when:
  required unit/integration/UI tests pass
  representative device matrix has no unexplained critical failure
  symbols/mappings for the exact build are uploaded
  Crashlytics receives a test report in the correct project
  critical startup/login/checkout performance is within agreed limits
  support/on-call owner and rollback procedure are known

During rollout:
  compare crash-free and performance metrics by build/cohort
  inspect new/regressed issues and affected-user percentage
  pause expansion if a critical flow is materially affected
  verify the fix after shipping it
```

Write thresholds for your product before a real incident. Test the process with a tabletop scenario so the team knows who pauses the rollout and where the evidence is found.

## Chapter checklist

- [ ] I understand the difference between crash-free users and sessions.
- [ ] I know which current SDK prerequisites apply to the release dashboard.
- [ ] I combine stability, performance, test, and product signals.
- [ ] Alerts have an owner and an actionable response.
- [ ] I can pause, fix, or continue a rollout based on user impact and verified evidence.

## References

- [Firebase App Quality](https://firebase.google.com/docs)
