# Chapter 012: Android SDK Setup and Configuration

This chapter connects a native Android app to a Firebase project. Firebase setup involves both the Firebase project and the Android build: register the app, download its configuration file, configure the Google services Gradle plugin, and add only the product SDKs that the app uses.

## Learning goals

After this lesson, you can:

- Match a Firebase Android registration to an Android application ID.
- Place `google-services.json` in the correct module.
- Understand the role of the Google services Gradle plugin and Firebase BoM.
- Add a Firebase library without copying stale version numbers.
- Troubleshoot common setup and variant mismatches.

## Prerequisites

Have Android Studio and an Android project that builds successfully before adding Firebase. You should know which build variant you are testing and its application ID. Product minimum SDK and toolchain requirements can vary, so check current requirements for the chosen Firebase product.

## Step 1: register the Android app

In the intended Firebase project, add an Android app and enter the exact Android package/application ID used by the build. For example:

```text
com.example.studyplanner
```

The application ID identifies the installed app. A debug or flavor-specific variant may use a different ID, such as `com.example.studyplanner.debug`. If so, register and configure variants deliberately.

## Step 2: add the configuration file

Download `google-services.json` for the registered Android app and place it in the Android app module, commonly:

```text
project-root/
├── app/
│   ├── google-services.json
│   └── build.gradle.kts
└── build.gradle.kts
```

Do not rename the file with an extra suffix such as `google-services (2).json`. For multiple build variants, use the appropriate variant-specific configuration location supported by the Android build setup.

The file provides Firebase app configuration. It is not a service-account private key. Still, keep your repository policy intentional: configuration files identify the client project, while backend rules enforce access.

## Step 3: configure the Google services plugin

With a modern Gradle Kotlin DSL plugins block, the root project file may declare the plugin version, and the app module applies it. Use the current compatible plugin version from the official Android setup instructions; the value below is a placeholder, not a version recommendation.

Root `build.gradle.kts`:

```kotlin
plugins {
    id("com.android.application") version "YOUR_ANDROID_PLUGIN_VERSION" apply false
    id("com.google.gms.google-services") version "CURRENT_PLUGIN_VERSION" apply false
}
```

App module `app/build.gradle.kts`:

```kotlin
plugins {
    id("com.android.application")
    id("com.google.gms.google-services")
}
```

Existing projects may use a different Gradle syntax or version catalog. Follow the setup instructions that match your project's build system rather than mixing syntaxes.

## Step 4: add product libraries

Use the Firebase Android BoM (Bill of Materials) to align Firebase library versions. Choose a current BoM version from the official setup/release information; do not copy old numbers from a tutorial.

```kotlin
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:CURRENT_BOM_VERSION"))

    // Add only the Firebase products your app uses.
    implementation("com.google.firebase:firebase-auth")
    implementation("com.google.firebase:firebase-firestore")
}
```

With the BoM, individual Firebase library declarations generally omit their own version. Sync Gradle after changing dependencies. Firebase Android KTX modules stopped receiving new releases in 2025 and were removed from the BoM; new Kotlin code should use the main Firebase modules and current product guidance.

## Step 5: initialize and use a product

Many Android Firebase products can access the default `FirebaseApp` configuration after the plugin processes the JSON file. Product APIs differ. For example, Authentication can be obtained from the SDK in application code:

```kotlin
import com.google.firebase.auth.FirebaseAuth

val auth: FirebaseAuth = FirebaseAuth.getInstance()
```

Initialize or obtain a product client only where needed, and use the current API reference for the operation. Do not put an Admin SDK or service-account key in the Android app.

## Verify the build

1. Sync Gradle and resolve dependency errors.
2. Build the intended variant.
3. Confirm the variant's application ID matches the registered Firebase Android app.
4. Confirm the matching `google-services.json` is used for that variant.
5. Run on a supported device or emulator.
6. Try a harmless development operation.
7. Confirm an unauthorized database operation is denied by rules.

Some SDKs depend on Google Play services. An emulator image without Google Play can cause failures for affected products. Check each product's device requirements.

## Common errors

| Symptom | Likely check |
| --- | --- |
| No matching client found | Compare the app's application ID to registered package names in the JSON configuration. |
| Plugin not found | Verify root plugin declaration, repositories, Gradle syntax, and compatible plugin version. |
| JSON file not found | Check filename and app-module or variant-specific location. |
| SDK call fails but build succeeds | Check product setup, network, device support, authentication, and security rules. |
| Wrong project receives data | Verify the selected JSON file and build variant. |

## Exercise 1: identify the package mismatch

Firebase has `com.example.catalog` registered. Your debug build uses `com.example.catalog.debug`. Why might Firebase setup fail, and what should you do?

### Answer

The configuration may not contain a matching client for the debug application ID. Register the debug variant if appropriate and provide the matching configuration, or change the variant ID if it was unintended. Confirm the exact ID of the built variant.

## Exercise 2: choose dependencies

Your app currently signs users in and stores records in Firestore. Which Firebase product libraries should be added to the BoM-managed dependencies?

### Answer

Add the Authentication and Firestore libraries. Do not add every Firebase library preemptively. Add another product only when the app needs it and its setup is understood.

## Coding challenge: review a setup diff

You see a pull request adding `google-services.json`, the Google services plugin, Firebase BoM, Firestore, Authentication, and a service-account JSON file under `app/src/main/assets`. What should you approve, and what should you block or change?

### Solution

- Confirm the client configuration file belongs to the intended Firebase project and package/variant.
- Keep the Google services plugin and BoM setup if they match current Gradle instructions.
- Keep only libraries the app actually uses, such as Firestore and Authentication in this example.
- Block the service-account private key in the Android assets. Remove it from the repository and rotate/revoke it if it was real. Perform privileged operations on a trusted server instead.
- Review database rules and test both authorized and unauthorized operations.

## Quick review

- The Android application ID must match a registered Firebase app.
- `google-services.json` belongs in the correct app module or variant directory.
- Use the current Google services plugin and Firebase BoM setup.
- Add only needed Firebase libraries; new Kotlin work should use main modules rather than retired KTX modules.
- Never bundle privileged service-account credentials in the Android app.

## Check your understanding

1. What does the Google services plugin do? **It makes the Firebase Android configuration available to the Android build and SDK setup.**
2. Why use the Firebase BoM? **It aligns versions of Firebase Android libraries.**
3. Does a successful Gradle build prove Firestore rules are safe? **No. Test the rules with allowed and denied access cases.**

## References

- [Firebase Android setup](https://firebase.google.com/docs/android/setup)
