# Chapter 014: Firebase Setup in a Flutter App

Flutter lets one Dart application target multiple platforms, but Firebase still needs platform-specific app registrations and configuration. The FlutterFire CLI helps generate cross-platform Firebase options, while each Firebase product is added through its Flutter plugin.

## Learning goals

After this chapter, you can:

- Prepare a Flutter project for Firebase.
- Use the Firebase CLI and FlutterFire CLI to register supported targets.
- Initialize Firebase before starting the Flutter application.
- Add a Firebase product plugin and refresh configuration.
- Understand why each platform still needs separate setup and testing.

## Prerequisites

Install Flutter and Dart, create a Flutter project, and install the Firebase CLI. Sign in with the Firebase CLI in the development environment. Platform-specific prerequisites still apply: Android needs an Android toolchain, Apple targets need Apple tooling, and web needs a working Flutter web setup.

## Step 1: install the FlutterFire CLI

Install the command-line tool using Dart's global package mechanism:

```sh
dart pub global activate flutterfire_cli
```

Make sure the Dart global executable directory is on your shell's `PATH`. Confirm the Firebase CLI is installed and authenticated as well. The FlutterFire CLI uses Firebase project access to list projects and register app targets.

## Step 2: configure target platforms

From the root of the Flutter application, run:

```sh
flutterfire configure
```

Choose the Firebase project and the platforms your application will actually support. The CLI registers or matches platform apps and generates `lib/firebase_options.dart` with options for those targets.

Review the selected project before accepting changes. The generated file contains client configuration identifiers, not a private Admin service-account key. It should be included with the Flutter app build when required. Never place server private keys in the Flutter project.

Re-run `flutterfire configure` when you add a new target platform or begin using a product that requires additional platform configuration. Review the generated diff rather than blindly accepting every change.

## Step 3: add Firebase Core and initialize

Add the core plugin:

```sh
flutter pub add firebase_core
```

Then initialize Firebase before `runApp`:

```dart
import 'package:firebase_core/firebase_core.dart';
import 'package:flutter/material.dart';

import 'firebase_options.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const MyApp());
}
```

`WidgetsFlutterBinding.ensureInitialized()` prepares Flutter's bindings before the asynchronous initialization. `DefaultFirebaseOptions.currentPlatform` selects the generated options for the active target. If initialization fails, do not start using Firebase services as if setup succeeded; inspect the error and selected configuration.

## Step 4: add a product plugin

Add only the product plugin your app needs. For example, a Firestore app can add its Flutter package:

```sh
flutter pub add cloud_firestore
```

Then refresh platform configuration when the product's setup requires it:

```sh
flutterfire configure
```

Rebuild the app and import the plugin in Dart code:

```dart
import 'package:cloud_firestore/cloud_firestore.dart';

final firestore = FirebaseFirestore.instance;
```

This obtains a client instance; it does not prove a read or write is authorized. Authentication and Firestore Security Rules must be designed separately.

## Platform-specific checks

Before testing a cross-platform release, check each target:

- **Android:** application ID, Gradle configuration, config file, and emulator/device requirements.
- **Apple:** bundle ID, Xcode target, plist membership, capabilities, and device requirements.
- **Web:** generated options, browser configuration, and required web setup.

Push messaging, Analytics, Crashlytics, Performance Monitoring, and other services may need extra setup. A successful Android build does not prove iOS or web setup is complete.

## Environments

Development and production builds should select the correct Firebase project deliberately. A Flutter app may use generated options for multiple Firebase apps or maintain environment-specific generated configurations. Keep the chosen environment visible in build configuration and verify it before testing or publishing.

Do not rely on a tester remembering which project was selected in the Firebase console. For development, use test data and local tools where suitable.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `flutterfire` command not found | Confirm global activation and the Dart executable directory on `PATH`. |
| Project not listed | Confirm Firebase CLI login and account permissions. |
| Firebase initialization fails | Confirm generated options, selected platform, and core plugin. |
| A product works on Android but not web | Check that product's web support and target-specific setup. |
| New platform has missing configuration | Re-run `flutterfire configure` and rebuild. |
| Permission denied from database | Inspect Authentication state and Firestore rules; setup success is separate from authorization. |

## Exercise 1: put the steps in order

Arrange these actions: initialize Firebase, add a product plugin, configure platform apps, install FlutterFire CLI.

### Answer

1. Install the Firebase CLI and FlutterFire CLI and authenticate.
2. Run `flutterfire configure` to select project and platforms.
3. Add `firebase_core` and initialize Firebase before `runApp`.
4. Add the required product plugin, refresh configuration if needed, and rebuild.

## Exercise 2: diagnose the target problem

The Android build succeeds, but the app fails to initialize on web after web support was added. What should you check first?

### Answer

Re-run `flutterfire configure` with web selected, verify that generated options include the web target, confirm the web platform is enabled in the Flutter project, and rebuild. Then investigate browser-specific errors and product support.

## Coding challenge: add an Authentication plugin

Add Firebase Authentication to the Flutter project and write a small Dart snippet that obtains the current user without assuming someone is signed in.

### Solution

Install the plugin:

```sh
flutter pub add firebase_auth
flutterfire configure
```

Then:

```dart
import 'package:firebase_auth/firebase_auth.dart';

final User? currentUser = FirebaseAuth.instance.currentUser;
if (currentUser == null) {
  print('No user is signed in');
} else {
  print('A user is signed in');
}
```

Avoid logging private profile data. Authentication state can guide the interface, but backend rules still need to enforce which records this user may access.

## Quick review

- Configure each Flutter target with FlutterFire CLI.
- Initialize Firebase asynchronously before calling `runApp`.
- Add a plugin for each product and refresh platform configuration when required.
- Treat generated options as client configuration, not a secret or access policy.
- Test every target separately.

## Check your understanding

1. What file does FlutterFire configuration commonly generate? **`lib/firebase_options.dart`.**
2. When should Firebase initialization finish? **Before the app starts using Firebase services, commonly before `runApp`.**
3. Does adding a Flutter plugin secure a database? **No.** Configure and test the database rules separately.

## References

- [FlutterFire setup](https://firebase.google.com/docs/flutter/setup)
