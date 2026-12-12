# Chapter 008: Supported Platforms and Frameworks

Firebase can be used from several client platforms and from trusted server environments. The exact products and features available vary by SDK, platform, operating-system version, and product. Always check the support table for the specific Firebase product you plan to use.

## Learning goals

After this chapter, you can:

- Recognize the main Firebase client SDK families.
- Distinguish client SDKs from Admin SDKs and command-line tools.
- Plan a multi-platform app without assuming every feature works everywhere.
- Identify the setup information each platform needs.
- Verify platform and version support before implementation.

## Main client SDK families

Firebase provides official client SDK families for common application platforms, including:

| Platform or framework | Typical project setup | Key idea |
| --- | --- | --- |
| Web with JavaScript or TypeScript | Register a web app and initialize the web SDK | Browser code is public and must rely on server-enforced access controls. |
| Android | Register the Android app using its package name and add Android configuration | Build tooling and Gradle configuration are part of setup. |
| Apple platforms | Register the app using its bundle identifier and configure the Apple SDK | Xcode, app targets, and platform-specific capabilities may matter. |
| Flutter | Configure each target platform and use Firebase Flutter plugins | A cross-platform framework still has platform-specific setup. |
| Unity | Configure Firebase SDK packages and platform build targets | Product support differs across Android, Apple, and editor workflows. |
| C++ | Add the relevant C++ SDK and platform configuration | Library and operating-system support varies by product. |

There are also server-side Admin SDKs for privileged environments, including Node.js, Java, Python, and Go. Admin SDKs are for trusted backend code, not browser or mobile clients. Firebase CLI is a command-line tool for project and deployment workflows, not an app runtime SDK.

## Product support is not identical

Do not infer that because Firebase Authentication works on a platform, every other Firebase product has the same support. For a concrete feature, verify:

1. The product's supported client platforms.
2. Supported operating-system and toolchain versions.
3. Whether the feature requires extra setup, permissions, or platform capabilities.
4. Whether local emulator support exists for the product and client SDK.
5. Whether behavior differs between development and production builds.

Support can change as SDKs evolve. Treat the product-specific compatibility information as the source of truth for implementation.

## Cross-platform app planning

For a web and mobile application, you may use one Firebase project with multiple registered apps. Each client needs its own platform configuration, while backend product rules should be designed consistently across all clients.

Create a platform matrix before coding:

| Concern | Web | Android | iOS |
| --- | --- | --- | --- |
| App registration identifier | Web app registration | Package name | Bundle identifier |
| Setup/config file | Web config in build | Android config file | Apple config file |
| User permission prompts | Browser permissions | Android runtime permissions | Apple permission flows |
| Product support | Verify web SDK support | Verify Android support | Verify Apple support |

The table is a checklist, not a claim that all products need a permission prompt or configuration file. Fill in the product-specific details for your application.

## Example: a shared task app

A team builds the same task app for a browser and a phone.

1. Register a web app and a mobile app in the intended Firebase project.
2. Configure each client independently using its platform setup guide.
3. Use the same identity and data design where supported.
4. Test the rules from both clients; do not assume that a UI restriction on one platform protects the other.
5. Verify push notification, offline, and background behavior separately on each platform.

Even if the data model is shared, platform capabilities and lifecycle behavior differ.

## Common setup mistakes

- Registering the wrong Android package name or Apple bundle identifier.
- Copying a configuration file into the wrong app target.
- Assuming a Flutter plugin removes native setup requirements.
- Using an Admin SDK in a client application.
- Assuming a product or feature is supported because another Firebase feature is.
- Testing only on a simulator when the feature needs a real device or platform credential.

## Exercise 1: choose the SDK family

Which SDK family should you investigate first?

1. A browser app written in TypeScript.
2. A native Android app.
3. A Python server that needs to create user accounts administratively.
4. A mobile app built with Flutter for both Android and iOS.

### Answers

1. Firebase JavaScript SDK.
2. Firebase Android SDK.
3. Firebase Admin SDK for Python, used in a trusted server environment.
4. Firebase Flutter plugins and the platform setup for both Android and Apple targets.

## Exercise 2: spot an unsafe choice

A developer puts a service-account JSON key inside a web application's public assets so the browser can call the Admin SDK. What is wrong?

### Answer

The key and elevated authority would be exposed to every user who can inspect the web app. Move privileged operations to a trusted server, protect its credentials, and validate each request. A browser should use an appropriate client SDK and backend access controls.

## Coding challenge: make a support checklist

Your app uses Authentication, Firestore, and Cloud Messaging on Android, iOS, and web. Write five checks to complete before promising that all features work on every platform.

### One possible solution

```text
1. Check each product's current platform and SDK support matrix.
2. Check minimum operating-system and toolchain versions for each target.
3. Confirm app registrations and platform-specific configuration are correct.
4. Check permission, push-token, and service setup requirements separately per platform.
5. Run product-specific tests on supported emulators and representative physical devices.
```

## Quick review

- Firebase has client SDKs for major platforms and Admin SDKs for trusted server environments.
- The Firebase CLI is a development and deployment tool, not an in-app SDK.
- Support varies by product and platform; verify the exact feature before coding.
- Cross-platform projects need separate client setup and shared, carefully tested backend rules.

## Check your understanding

1. Does Flutter eliminate all Android and iOS configuration? **No.** Each target can still need native platform setup.
2. Is the Admin SDK safe to bundle in a web app? **No.** It belongs in a trusted server environment.
3. Where should you verify whether a product supports a platform? **In the current support information for that exact Firebase product and SDK.**

## References

- [Firebase platforms](https://firebase.google.com/docs/web/learn-more)
