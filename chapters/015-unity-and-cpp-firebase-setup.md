# Chapter 015: Firebase Setup for Unity and C++

Firebase can support game projects made with Unity or C++. Setup differs from a typical web or native mobile app because a game may build for several platforms from one project. Register the platform builds, install only supported Firebase libraries, and test each final build target separately.

## Learning goals

After this chapter, you can:

- Register Unity or C++ mobile targets with a Firebase project.
- Add the correct platform configuration files.
- Understand Unity package installation and dependency checks.
- Understand the basic C++ library-linking workflow.
- Avoid treating desktop development support as a production guarantee.

## Check support before choosing a product

Not every Firebase product supports every Unity or C++ platform. Before designing a game feature, check the product's current SDK support matrix for Android, Apple platforms, and any desktop workflow. In particular, desktop support for the C++ SDK is a development workflow for a subset of products and should not be assumed suitable for publicly shipping a desktop app.

## Unity setup overview

1. Create or select the Firebase project.
2. Register the Unity project's Android and/or Apple build targets. Use the exact Android application ID and Apple bundle ID for each target.
3. Download `google-services.json` for Android and `GoogleService-Info.plist` for Apple targets.
4. Place the configuration files in the Unity `Assets` folder as directed by the setup guide.
5. Import the Firebase Unity SDK packages for the products you actually use.
6. Resolve platform dependencies and build for the intended target.

For new and existing projects, follow the currently supported installation method. Unity Firebase packages and installation paths can change; do not mix old package files with a new package-manager setup without following the migration guidance.

## Unity dependency check

On Android, some Firebase Unity products require Google Play services. Check dependencies before calling other Firebase APIs:

```csharp
using Firebase;
using Firebase.Extensions;
using UnityEngine;

public class FirebaseStartup : MonoBehaviour
{
    private FirebaseApp app;

    private void Start()
    {
        FirebaseApp.CheckAndFixDependenciesAsync()
            .ContinueWithOnMainThread(task =>
            {
                var status = task.Result;
                if (status == DependencyStatus.Available)
                {
                    app = FirebaseApp.DefaultInstance;
                    Debug.Log("Firebase is ready.");
                    // Initialize product-specific game features here.
                }
                else
                {
                    Debug.LogError($"Firebase dependencies unavailable: {status}");
                    // Do not call Firebase product APIs until setup is fixed.
                }
            });
    }
}
```

Keep a reference to the app for the application's lifetime as appropriate. Avoid blocking the Unity main thread while dependencies resolve. In production, show a useful recovery state rather than leaving the player with only a console error.

## C++ setup overview

The C++ SDK setup depends on the target platform and build system. A typical workflow is:

1. Register the Android or Apple game target with Firebase.
2. Add the matching platform configuration file.
3. Download the C++ SDK and configure the native project or CMake target.
4. Link `firebase_app` and the libraries for the Firebase products used by the game.
5. Initialize the Firebase app once and obtain product instances from it.
6. Build and test on each target platform.

The exact library names and linker configuration come from the current C++ setup guide. Some C++ product libraries require other Firebase libraries. Desktop builds, where available, have limited support and are intended for development workflows unless the product documentation states otherwise.

Conceptual initialization for non-Android C++ targets has this shape:

```cpp
#include "firebase/app.h"

firebase::App* app = firebase::App::Create(firebase::AppOptions());
if (app == nullptr) {
    // Stop Firebase-dependent initialization and report the setup error.
}
```

Android initialization uses the Android-specific overload with the JNI environment and Activity. Use the platform-specific setup example rather than copying this non-Android snippet into Android code.

## Development configuration and production builds

Game projects commonly have editor, test, and release builds. Keep the project target visible and separate test data from production data. For Unity, one Firebase project can contain multiple platform app registrations. For C++, configure each mobile build target and avoid using a development-only desktop configuration as production credentials.

Firebase client configuration is not a server secret. However, a real game's backend must still validate player identity, inventory, purchases, scores, and other valuable data. A modified client can send arbitrary requests; never trust a score or purchase amount merely because the game UI calculated it.

## Example: leaderboard design

A Unity game records player scores.

- The client may submit a score after a game round.
- A trusted backend should validate score bounds and any authoritative game results where cheating matters.
- Database rules should prevent players from editing other players' profile data.
- Rate limits and abuse detection may be needed.
- A desktop test build should use test resources and should not imply desktop product support in a shipped game.

## Exercise 1: choose the config files

Your Unity game will ship on Android and iOS. Which Firebase config files should you plan to add?

### Answer

Register the Android app and add its `google-services.json`; register the Apple app and add its `GoogleService-Info.plist`. Each must match the final build identifier and intended Firebase project.

## Exercise 2: explain the dependency check

Why should a Unity app wait for `CheckAndFixDependenciesAsync()` before using Firebase products?

### Answer

The operation checks whether required SDK dependencies are available and may attempt to fix them. The app should only initialize Firebase-dependent behavior when the result is available; otherwise, it should report or recover from the setup problem.

## Coding challenge: protect a leaderboard

Name three protections for a game leaderboard and explain why client-side score validation alone is insufficient.

### One possible solution

1. Validate score range and game state in trusted server code.
2. Use database rules to limit which player records a client may read or update.
3. Apply rate limits, abuse monitoring, or integrity checks appropriate to the game.

Client checks can be modified or bypassed by a hostile client. Backend validation is required for data that affects rankings, rewards, or competitive fairness.

## Quick review

- Check product and platform support before building a feature around it.
- Unity needs platform registrations, config files, selected SDK packages, and dependency checks.
- C++ setup is target- and build-system-specific; link only supported libraries.
- Desktop development support is not automatically production support.
- Treat game clients as untrusted when protecting scores, purchases, or valuable data.

## Check your understanding

1. Can a Unity Android config file be used for the iOS target? **No.** Register and configure each platform target separately.
2. Is every C++ desktop product library fully functional for shipping? **No.** Support is limited and product-specific; verify the current support matrix.
3. Can a client authoritatively grant itself a reward? **No.** Validate valuable actions in trusted backend logic.

## References

- [Firebase Unity setup](https://firebase.google.com/docs/unity/setup)
