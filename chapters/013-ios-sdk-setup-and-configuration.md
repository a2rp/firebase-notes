# Chapter 013: iOS SDK Setup and Configuration

This chapter adds Firebase to an Apple-platform app. The same broad ideas apply across Apple targets, but product support and setup requirements vary. For new Apple projects, Firebase recommends Swift Package Manager; check the current product guide for supported Xcode and operating-system versions.

## Learning goals

After this chapter, you can:

- Register an Apple app with its exact bundle identifier.
- Add `GoogleService-Info.plist` to the correct Xcode target.
- Add Firebase products with Swift Package Manager.
- Initialize Firebase in a Swift app.
- Diagnose common configuration and target-membership problems.

## Step 1: check the Apple app identity

In Xcode, find the app target's bundle identifier, for example:

```text
com.example.readinglist
```

Register an Apple app in the intended Firebase project using that exact bundle ID. If your project has several bundle IDs for development, production, or other targets, register each Firebase app as needed and use its matching configuration file.

## Step 2: add the configuration file

Download `GoogleService-Info.plist` for the registered app. Add it to the Xcode project and make sure it is included in the correct app target. Confirm that the file name is exactly as expected and not an accidentally renamed download such as `GoogleService-Info (2).plist`.

The plist contains app and project identifiers; it is not an Admin service-account private key. It does not make database or storage data private. Use product security rules and trusted server validation.

## Step 3: add Firebase with Swift Package Manager

In Xcode, use the package manager to add the Firebase Apple platforms SDK repository, choose a compatible SDK version, and select only the product libraries needed by your app. Xcode resolves and downloads the selected package dependencies.

For example, an app using Authentication and Firestore should add those product libraries and the required Firebase core module as directed by the current setup. Avoid manually copying old dependency versions from an old article. Swift Package Manager is the recommended option for new Apple-platform Firebase projects; existing dependency setups may require a migration plan.

## Step 4: initialize Firebase

For a SwiftUI app, configure Firebase once when the application starts:

```swift
import SwiftUI
import FirebaseCore

@main
struct ReadingListApp: App {
    init() {
        FirebaseApp.configure()
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

For a UIKit app, initialization is commonly performed during application startup in the app delegate. Follow the setup guide for your application lifecycle and avoid configuring the default Firebase app repeatedly in every view.

## Use a product SDK

After initialization, import and use the product library. For example, Authentication can expose the current signed-in user through its SDK. A simplified access example is:

```swift
import FirebaseAuth

let currentUser = Auth.auth().currentUser
if let user = currentUser {
    print("Signed-in user ID: \(user.uid)")
} else {
    print("No user is signed in")
}
```

Do not print sensitive user information in production logs. Authentication state is not a substitute for Firestore or Storage rules; enforce access at the backend too.

## Product-specific Apple setup

Some capabilities require additional Apple configuration. Push messaging, for example, involves Apple push notification capabilities and credentials, and may require testing on a physical device. Other services may need URL schemes, entitlements, background modes, or platform-specific setup. Do not assume `FirebaseApp.configure()` alone completes every product integration.

## Verify the project and target

After setup:

1. Build the correct Xcode scheme and target.
2. Confirm the bundle identifier matches the registered Firebase app.
3. Confirm the plist is included in that target and belongs to the intended environment.
4. Run on a supported simulator or device.
5. Try a basic non-sensitive operation.
6. Test that backend rules deny an unauthorized operation.

## Common errors

| Symptom | Likely cause to check |
| --- | --- |
| Firebase cannot find configuration | Plist missing, misnamed, or not included in the app target. |
| Wrong project receives data | Wrong plist selected for the build scheme or target. |
| App identity mismatch | Bundle ID does not match the registered app. |
| Duplicate initialization or unexpected app state | `FirebaseApp.configure()` called more than once or at an unsuitable lifecycle point. |
| Push feature does not receive messages | Apple capabilities, credentials, permissions, device, or token setup may be incomplete. |

## Exercise 1: match the plist

An Xcode scheme builds `com.example.journal.dev`, but its target contains the plist downloaded for `com.example.journal`. What should you do?

### Answer

Register the development bundle ID in the intended Firebase project and add its matching plist to the development target, or change the scheme identity if the suffix is accidental. Verify the effective built bundle ID and project before testing.

## Exercise 2: does initialization secure data?

The app calls `FirebaseApp.configure()` successfully. Does that guarantee only the signed-in user can read their journal documents?

### Answer

No. Initialization only configures the SDK. Authentication identifies a user, while Firestore Security Rules or trusted backend logic must enforce which documents that user may read.

## Coding challenge: add a safety check

Extend the SwiftUI example with a debug-only check that prints the current Firebase project ID at startup, so developers can catch the wrong environment. Do not print secrets.

### Solution

```swift
import SwiftUI
import FirebaseCore

@main
struct ReadingListApp: App {
    init() {
        FirebaseApp.configure()

        #if DEBUG
        let projectID = FirebaseApp.app()?.options.projectID ?? "unknown"
        print("Firebase project: \(projectID)")
        #endif
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

The project ID helps identify the environment but is not a secret. Avoid logging user tokens, private keys, or sensitive personal data.

## Quick review

- Use the exact bundle ID for each registered Apple app.
- Add the corresponding plist to the correct target and scheme.
- Use current Swift Package Manager instructions for new projects.
- Configure Firebase once at application startup.
- Add and configure each product's platform-specific capabilities separately.

## Check your understanding

1. Does one plist automatically fit all bundle IDs? **No.** Match each app target to the correct registered app configuration.
2. Should every screen call `FirebaseApp.configure()`? **No.** Configure once during app startup.
3. Is `FirebaseApp.configure()` an access-control rule? **No.** It initializes the SDK; product rules enforce data access.

## References

- [Firebase Apple platforms setup](https://firebase.google.com/docs/ios/setup)
