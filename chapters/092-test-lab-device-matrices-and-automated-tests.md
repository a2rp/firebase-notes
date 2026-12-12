# Chapter 092: Test Lab Device Matrices and Automated Tests

## What you will learn

Firebase Test Lab runs Android tests on hosted physical and virtual devices. This chapter explains test matrices, available test styles, choosing device coverage, running a test with the CLI, and reading results.

## 1. Why test on more than one device?

An app can behave differently across Android versions, screen sizes, device manufacturers, locales, and orientations. A test that passes on one developer phone may still fail elsewhere because of layout, permissions, performance, or OS behavior.

Test Lab runs selected test executions across a **matrix** of dimensions. A device configuration can include:

- model;
- Android OS version;
- locale;
- screen orientation.

Think of a matrix as a set of combinations: selected devices multiplied by selected test executions. A large matrix gives broader coverage but takes longer and can consume quota or incur cost. Choose a representative, risk-based set rather than every possible combination for every commit.

## 2. Common Android test types

- **Instrumentation test:** your Espresso/UI Automator or AndroidJUnit tests run on the device and make explicit assertions.
- **Robo test:** automated exploration crawls app screens to find crashes and potential issues; it does not replace assertions for business rules.
- **Game Loop test:** runs a game through configured loop scenarios.

Use local unit tests for fast logic feedback, instrumentation tests for critical UI flows, and Test Lab for compatibility and device-specific coverage.

## 3. Find available devices

Device catalogs change over time. Use the CLI to inspect current options instead of copying an old device name from a tutorial.

```powershell
gcloud firebase test android models list
gcloud firebase test android versions list
gcloud firebase test android locales list
```

Inspect one model:

```powershell
gcloud firebase test android models describe MODEL_ID
```

Use available model and OS identifiers returned by the command. A selected model/version/locale combination must be compatible.

## 4. Run a Robo test from the CLI

Build an APK, authenticate/configure the Google Cloud CLI for the correct project, then run a small matrix. Example (replace the identifiers and path):

```powershell
gcloud firebase test android run --type robo --app .\app-debug.apk --device model=MODEL_ID,version=OS_VERSION_ID,locale=en,orientation=portrait --timeout 2m --client-details matrixLabel="smoke-test"
```

The CLI returns a matrix result link and an exit code. A Robo test explores automatically; review its video, logs, screenshots, and discovered issues. Do not treat “Robo passed” as proof that checkout, account security, or business rules work correctly.

## 5. Run an instrumentation test

An instrumentation run usually needs both the app APK and a test APK produced by the Android build:

```powershell
gcloud firebase test android run --type instrumentation --app .\app-debug.apk --test .\app-debug-androidTest.apk --device model=MODEL_ID,version=OS_VERSION_ID,locale=en,orientation=portrait --client-details matrixLabel="checkout-smoke"
```

Use real test accounts and test data. Avoid placing production credentials in the test package or command line. If tests need backend resources, provide an isolated test environment and clean it up safely.

## 6. Build a useful matrix

Start from risk:

1. Identify the oldest Android version your app supports.
2. Add a recent Android version.
3. Select a common physical device family and a virtual device where useful.
4. Include landscape, locale, or screen sizes that matter to your UI.
5. Run critical instrumentation tests on the most important combinations.
6. Use broader matrices on scheduled/nightly runs or before release.

Example plans:

```text
Pull request: one virtual device + Robo smoke test
Nightly: two OS versions + phone and tablet + core instrumentation suite
Release candidate: representative physical devices, locales, orientations, and payment/login flows
```

Your actual device choices should reflect users and product risk, not this sample list.

## 7. Sharding and test isolation

If a large test suite takes too long, Test Lab can shard tests across devices/executions depending on test type and configuration. Sharding can speed up a suite but may expose hidden shared-state assumptions.

Make each test independent:

- create unique test data;
- do not depend on test execution order;
- clean up safely;
- avoid shared mutable accounts when parallel execution is possible;
- use stable waits for UI state rather than fixed long sleeps.

## 8. Read the matrix result

The matrix view summarizes each device execution. If one execution fails, the matrix can be marked failed. Inspect the individual device result, test logs, video/screenshots, crash reports, and stack trace. Classify the failure:

- app defect;
- flaky test;
- incompatible test dimension;
- environment/setup issue;
- infrastructure failure.

Rerun only when useful to distinguish transient infrastructure problems from reproducible app/test failures. Repeated reruns without investigation hide flakiness.

## 9. Quotas, cost, and data handling

Test Lab usage is subject to current quotas and pricing. A matrix with many devices and repetitions can multiply execution time. Check the current project's quota/pricing, use smaller pull-request matrices, and reserve broad tests for appropriate runs.

Test artifacts can include screenshots, videos, logs, and app data. Keep test accounts synthetic and ensure artifacts do not contain real personal or payment information. Review artifact access and retention.

## 10. Common mistakes

- Copying a device model that is no longer available.
- Running every test on a huge matrix for each small change.
- Assuming Robo exploration proves all business logic.
- Forgetting the test APK for instrumentation tests.
- Using production credentials in a test build.
- Writing tests that depend on order or shared account state.
- Treating an infrastructure error as an app regression without examining details.
- Ignoring quota, cost, and sensitive test artifacts.

## 11. Exercises with answers

### Exercise 1

What does “device matrix” mean?

**Answer:** A batch of test executions over selected device configurations such as model, OS version, locale, and orientation.

### Exercise 2

Which test type is best for asserting that checkout displays a confirmed receipt after a successful test payment?

**Answer:** An instrumentation/UI test with explicit assertions. Robo exploration may help discover issues but does not encode that business expectation.

### Exercise 3

Why should a pull request avoid a matrix of dozens of devices for every trivial change?

**Answer:** Each selected combination adds execution time and may consume quota or cost. Use risk-based smoke coverage and reserve broad matrices for nightly or release runs.

### Exercise 4

An instrumentation test fails only when run in parallel with another test. What should you inspect?

**Answer:** Shared test accounts/data, execution-order assumptions, cleanup, and mutable global state. Make each test isolated and repeatable.

### Exercise 5

Should test videos contain real customer account information?

**Answer:** No. Use synthetic test accounts and data, because artifacts may capture screens and logs.

## 12. Solved coding challenge: choose a compact release matrix

**Challenge:** Design a starter matrix for an app that supports a range of Android versions and has login plus checkout flows.

**Solution:**

```text
1. Query current available models and OS versions with gcloud.
2. Select one supported older OS and one recent OS.
3. Choose a common phone model on each, using compatible device dimensions.
4. Run login and checkout instrumentation tests on both.
5. Add a tablet/landscape execution if layout risk is significant.
6. Run a Robo smoke test on a separate representative device.
7. Label the matrix "release-candidate" and review every failed execution.
```

Example CLI invocation for one device is shown above; repeat or provide multiple `--device` flags using currently listed model identifiers. The matrix size is four executions if two tests are run across two devices. Use synthetic accounts and check current quota before scaling up.

## Chapter checklist

- [ ] I can explain device configurations and test matrices.
- [ ] I know the difference between Robo and assertion-based instrumentation tests.
- [ ] I can inspect current device/OS options and run a CLI test.
- [ ] I choose coverage based on risk, runtime, and quota.
- [ ] I isolate test data and keep real user data out of test artifacts.

## References

- [Firebase Test Lab](https://firebase.google.com/docs/test-lab)
