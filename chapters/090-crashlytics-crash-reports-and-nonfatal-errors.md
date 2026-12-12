# Chapter 090: Crashlytics Crash Reports and Non-Fatal Errors

## What you will learn

Crashlytics helps a team find stability problems in supported mobile and cross-platform apps. This chapter explains crashes, non-fatal errors, useful context, privacy-safe reports, and how to turn an issue into a fix.

## 1. What does Crashlytics tell you?

A crash is an unexpected failure that terminates an app process. Crashlytics groups related crash reports into issues and shows stack traces, affected app versions, device/OS details, and trends. This helps answer:

- What code failed?
- Which app versions are affected?
- How many users or sessions are impacted?
- Did the issue start after a release?

Crashlytics is not a replacement for reproducing the bug, unit tests, or your server logs. A stack trace is evidence, not the whole explanation.

## 2. Crashes versus non-fatal errors

Crashes usually arrive through automatic crash reporting once the SDK is set up. A non-fatal error is a recoverable exception or unexpected condition that the app catches and reports while continuing to run.

Examples that might be worth reporting:

- A data parser rejects a response after retry fallback.
- A local cache entry is corrupt but the app recovers from the network.
- A background task fails after its bounded retries.

Do not report every expected validation failure as an error. That creates noise and hides important failures. Avoid repeatedly recording the same issue inside a hot loop.

## 3. Android example: record a handled exception

After adding and initializing the Crashlytics SDK in an Android project, Kotlin code can record a caught exception:

```kotlin
try {
    decodeSavedDraft(rawJson)
} catch (error: DraftFormatException) {
    Firebase.crashlytics.recordException(error)
    showRecoveryMessage()
}
```

Only report an error when it helps diagnose a real product problem. If the exception is expected, low-value, or triggered by untrusted input at high frequency, consider a counter or structured event instead.

## 4. Add useful, limited context

Custom keys and logs add context to a report. Use stable values such as screen name, feature name, app state, or a coarse error category. Keep the context concise.

```kotlin
Firebase.crashlytics.setCustomKey("screen", "checkout")
Firebase.crashlytics.setCustomKey("payment_state", "confirmation_pending")
Firebase.crashlytics.log("Checkout confirmation request started")
```

Avoid setting keys to email, full name, access token, payment card information, full request body, or user-generated private text. Never log secrets. Use a safe, pseudonymous diagnostic identifier only if your privacy and security design allows it.

## 5. Reproduce and verify a report

Use a dedicated test build or test device to verify Crashlytics setup. A deliberate test crash should be guarded so it cannot run for real users. After triggering the test, relaunch if the platform/SDK needs it to send the report, then confirm the issue appears in the expected Firebase project and app.

Example test-only pattern:

```kotlin
if (BuildConfig.DEBUG && debugMenuEnabled) {
    throw RuntimeException("Crashlytics setup test")
}
```

Do not ship an easily accessible test-crash control in production. Check release build mapping/symbol upload too; a report with an unreadable obfuscated stack trace is much less useful.

## 6. Read a stack trace

A stack trace is a sequence of calls leading to the failure. Start with the exception type and message, then find the first relevant frame in your own application code. Trace the input and state that reached that line. Compare affected and unaffected app versions and devices.

For obfuscated release builds, upload the matching mapping/symbol files produced by that exact build. A mapping from another version may decode names incorrectly. Keep build artifacts tied to version/build number.

## 7. Issue management

For each important issue:

1. Confirm it affects a real app version and is not only a test report.
2. Estimate affected users and sessions.
3. Look at first/last seen trends and release timing.
4. Reproduce using the same device/OS/app version when possible.
5. Fix the root cause and add a regression test.
6. Release a fix and watch the issue trend.

Use Crashlytics alerts and release monitoring to catch regressions early, but set thresholds that suit the application's traffic.

## 8. Common mistakes

- Reporting every caught exception, including ordinary validation.
- Adding personal data or secrets to custom keys and logs.
- Testing crashes on a production account.
- Forgetting symbol/mapping files for release builds.
- Uploading symbols that do not match the exact app build.
- Assuming one report equals one affected user.
- Fixing a stack-trace line without understanding the bad input/state.
- Leaving old test issues mixed with real release triage.

## 9. Exercises with answers

### Exercise 1

The app catches a JSON parsing error, shows a fallback screen, and continues. Is that a crash?

**Answer:** No. The process did not terminate. If the error indicates a real defect worth diagnosing, record it as a non-fatal with safe context.

### Exercise 2

Should a Crashlytics custom key contain a user's password to reproduce a login failure?

**Answer:** Never. Do not record passwords, credentials, or other secrets. Use a coarse failure category and reproduce with a dedicated test account.

### Exercise 3

What should you upload to make an obfuscated release stack trace readable?

**Answer:** The matching mapping/symbol artifact produced by that exact build, through the supported Crashlytics build integration.

### Exercise 4

The same expected input-validation exception is reported thousands of times. What should the team do?

**Answer:** Stop recording it as an error or sample/aggregate it appropriately. Keep Crashlytics focused on actionable defects and avoid noisy hot paths.

### Exercise 5

Why check affected users as well as crash count?

**Answer:** A single user may experience repeated crashes, and a crash count alone does not reveal the breadth of impact. User/session context helps prioritize severity.

## 10. Solved coding challenge: safe non-fatal diagnostics

**Challenge:** A draft parser can fail, but the app recovers. Report actionable errors without including the draft text.

**Solution:**

```kotlin
fun loadDraft(rawJson: String): Draft? {
    return try {
        decodeDraft(rawJson)
    } catch (error: DraftFormatException) {
        Firebase.crashlytics.setCustomKey("feature", "draft_restore")
        Firebase.crashlytics.setCustomKey("recovery", "fallback_used")
        Firebase.crashlytics.recordException(error)
        null
    }
}
```

Do not log `rawJson`, which could contain private user content. Add a test for valid JSON and malformed JSON. If malformed drafts are a normal result of unsupported old versions, classify and sample them rather than flooding the error dashboard.

## Chapter checklist

- [ ] I can distinguish a crash from a recoverable non-fatal error.
- [ ] I report only actionable failures and include safe context.
- [ ] I keep personal information and secrets out of reports.
- [ ] I can verify a test report and read a stack trace.
- [ ] I upload symbol files that match the released build.

## References

- [Firebase Crashlytics](https://firebase.google.com/docs/crashlytics)
