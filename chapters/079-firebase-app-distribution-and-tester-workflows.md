# Chapter 079: Firebase App Distribution and Tester Workflows

Firebase App Distribution helps teams share pre-release Android and iOS builds with trusted testers. A team can upload a build, add testers or groups, include release notes, collect feedback, and repeat the cycle without publishing the app to every user.

App Distribution is for beta and QA distribution. It does not replace production publishing through Google Play or the Apple App Store.

## 1. The release cycle

A practical testing cycle looks like this:

1. Build a signed test release from a known commit.
2. Upload the APK, IPA, or supported Android App Bundle workflow.
3. Add a short release note describing changes and known issues.
4. Distribute to a focused tester group.
5. Collect installation status, feedback, and crash reports.
6. Fix issues, upload the next build, and repeat.

Use separate groups such as `internal-qa`, `design-review`, and `pilot-users`. Groups make it easier to share a release with the right people and remove access when the testing phase ends.

## 2. Register the app and prepare a build

Register the Android or iOS app in the Firebase project and select the matching Firebase App ID. The package name (Android) or bundle identifier (iOS) must correspond to the build.

For Android, distribute a signed APK directly or use an Android App Bundle workflow that integrates with Google Play's internal app sharing. For iOS, the IPA must be correctly signed. An Ad Hoc build may require the tester's device to be included in the provisioning profile; TestFlight or another distribution option may fit other testing needs.

Do not distribute a debug build that contains test credentials pointing at production. Use staging Firebase projects and test accounts when possible.

## 3. Create tester groups

In the Firebase console, create groups that match testing responsibilities. You can also manage groups and testers with the Firebase CLI. Example group creation:

```sh
firebase appdistribution:group:create "QA team" qa-team
```

Add testers to the group:

```sh
firebase appdistribution:testers:add \
  --group-alias=qa-team \
  tester1@example.com tester2@example.com
```

Use the actual tester addresses and the group's alias. Keep the list current and remove people who no longer need access. Tester email addresses are personal information; restrict access to the tester roster.

## 4. Distribute a build with the CLI

The Firebase CLI can upload a build, attach testers or groups, and add release notes:

```sh
firebase appdistribution:distribute app-release.apk \
  --app 1:1234567890:android:abcdef123456 \
  --groups "qa-team" \
  --release-notes "Added avatar upload; fixed sign-in redirect."
```

Replace the file and App ID with your real values. For iOS, provide the `.ipa` file. You can pass testers directly or use files with tester emails or group aliases. Check the CLI's current help for available flags if your installed version differs.

The CLI prints useful release links and status. Existing testers receive an update notification; new testers receive an invitation with setup instructions. Do not post signed binary download URLs publicly.

## 5. Make release notes useful

A tester should quickly understand what to test. Good release notes include:

- What changed in this build.
- Which screens or flows need testing.
- Known issues or temporary workarounds.
- How to report a problem and what details to include.

Example:

```text
Build 42
- Added profile avatar uploads.
- Please test upload, cancel, retry, and sign-out behavior.
- Known issue: large images may take several seconds on slow connections.
Send feedback from the tester app with device model and steps to reproduce.
```

Avoid vague notes such as “latest build.” Give a version or build number that testers can refer to in feedback.

## 6. Test iOS device provisioning

If using an iOS Ad Hoc IPA, a new tester's device may need to be registered. The tester shares the device identifier through the documented process; the developer updates the provisioning profile, rebuilds, and redistributes. A tester can receive an invitation and still be unable to install if the device is not included in the signed build.

Keep provisioning profiles and signing certificates protected. Limit who can access them and rotate/revoke credentials if exposed. Never commit signing private keys to the repository.

## 7. Automate distribution in CI

App Distribution can run as a final CI step after tests and a release build succeed. Example command:

```sh
firebase appdistribution:distribute app-release.apk \
  --app "$FIREBASE_ANDROID_APP_ID" \
  --groups "qa-team" \
  --release-notes-file "release-notes.txt"
```

Store the Firebase App ID and CI authentication material in protected CI configuration. Do not print authentication tokens or use a broad project administrator credential if a narrower role is available. Separate test and production projects, and only distribute builds from trusted branches.

An effective pipeline is:

```text
Pull request -> build + tests -> reviewer approval -> merge to beta branch
-> signed release build -> App Distribution -> tester feedback
```

Do not upload a build after tests fail. Include the commit hash and build number in the release notes or metadata so a reported bug can be traced to exact source.

## 8. Expiration and release retention

App Distribution releases and invitations have expiration limits. As of the current product documentation, a release is available in the dashboard for up to 150 days, and a tester invitation must be accepted within 30 days. Limits can change. Archive artifacts that must be retained longer in an approved storage location, and do not assume App Distribution is a permanent release archive.

An installed app may continue to run after its release entry expires, but testers may lose access to the hosted release download. Plan around expiration notices and distribute a fresh build when needed.

## 9. Feedback and stability signals

Ask testers for a reproducible report:

- App version/build number.
- Device and OS version.
- Steps performed.
- Expected result and actual result.
- Screenshot or screen recording when appropriate.
- Whether the issue repeats and how often.

Pairing test distributions with Crashlytics can provide crash visibility for builds. A crash-free build does not prove the feature works; combine crash metrics with task-based feedback and testing across device sizes and OS versions.

## 10. Exercises with answers

### Exercise 1: App Distribution or production store?

You need 15 QA testers to check a feature before public release. Which distribution path is appropriate?

**Answer:** App Distribution is appropriate for a trusted pre-release group. Production publication still happens through the relevant app store when the build is ready.

### Exercise 2: Android App Bundle

Can you assume an AAB is directly installable on every tester's device like an APK?

**Answer:** No. The AAB workflow uses Google Play internal app sharing integration. Confirm the project and tester setup for that path, or distribute a signed APK where suitable.

### Exercise 3: iOS tester cannot install

The tester accepted the invite but an Ad Hoc IPA installation fails. What should you inspect?

**Answer:** Check that the tester's device identifier is included in the provisioning profile and that the IPA is correctly signed and built for that profile.

### Exercise 4: How long to keep a release?

Can you use App Distribution as the only long-term archive for a release binary?

**Answer:** No. Releases have a limited availability period (currently up to 150 days). Archive important binaries in an approved long-term storage location.

### Exercise 5: Failed tests in CI

Should CI distribute the APK if unit tests failed but the build produced a file?

**Answer:** No. Make testing a required stage and distribute only after the required checks pass.

## 11. Coding challenge with solution

**Challenge:** Write a CLI command to distribute `app-release.apk` to the `qa-team` group, using an App ID from an environment variable and release notes from a file.

**Solution:**

```sh
firebase appdistribution:distribute app-release.apk \
  --app "$FIREBASE_ANDROID_APP_ID" \
  --groups "qa-team" \
  --release-notes-file "release-notes.txt"
```

In Windows PowerShell, use `$env:FIREBASE_ANDROID_APP_ID` for an environment variable. Store the ID in CI configuration and protect authentication credentials. Add the distribution command only after successful tests and signing.

## Chapter checklist

- I can prepare a signed build and select the correct Firebase App ID.
- I organize testers into focused groups and maintain access responsibly.
- My release notes give testers clear flows and known issues.
- I understand platform signing and device-registration requirements.
- I protect CI credentials, archive important builds, and account for release expiration.

## References

- [Firebase App Distribution](https://firebase.google.com/docs/app-distribution)
