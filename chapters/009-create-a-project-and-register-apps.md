# Chapter 009: Create a Project and Register Apps

This chapter walks through the planning steps for creating a Firebase project and registering client applications. The console may change its layout, so focus on the information each step asks for and verify the selected environment before continuing.

## Learning goals

By the end, you can:

- Plan a project name and project ID before creating a project.
- Create or select the right project for an environment.
- Register web, Android, and Apple clients with the correct identifiers.
- Store platform configuration in the correct place.
- Verify that an app connects to the expected project.

## Before creating a project

Answer these questions first:

1. What application or environment does this project represent?
2. Should development and production use separate projects?
3. Which platforms will be registered now?
4. Who needs console or deployment access?
5. Which Firebase products are required for the first version?
6. Is a billing account required for the products or usage you expect?

Use clear display names such as `Reading List - Development` and `Reading List - Production`. A project ID must be unique and is used by services and tools, so choose a stable, readable ID. Avoid putting secrets or personal information in project names or IDs.

## Create or select the project

In the Firebase console, create a new project or choose an existing one after checking its project ID. Some setup flows ask about Analytics or other optional configuration. Choose based on product requirements, privacy needs, and team policy; optional choices can have their own setup and data implications.

When the project is ready, record its display name, project ID, environment, owner or team, and enabled products in a safe project inventory. Do not record private keys in this inventory.

## Register a web app

Registering a web app creates an app entry associated with the Firebase project. Give it a nickname that identifies its role, such as `reading-list-web-dev`. The web SDK setup provides configuration used by the browser app to connect to the project.

Example shape of web configuration (illustrative only):

```js
const firebaseConfig = {
  apiKey: "example-client-config-value",
  authDomain: "reading-list-dev.example-domain",
  projectId: "reading-list-dev-42ab",
  appId: "1:123456789:web:abc123"
};
```

Use the actual values for your app and the current SDK initialization method. Do not confuse client configuration with a private service-account key. Protect actual data with rules and server authorization.

## Register an Android app

Use the Android application's exact package name, for example `com.example.readinglist`. This name must match the application ID used by the Android build. Download or obtain the platform configuration file as instructed, put it in the correct module location, and complete the build-plugin steps for the current Android setup.

If the package name is wrong, the SDK may not match the registered Android app. Check the build configuration and registered app details before debugging unrelated code.

## Register an Apple app

Use the exact bundle identifier configured in the Apple app target, such as `com.example.ReadingList`. Add the platform configuration file to the correct Xcode project or target, then follow the SDK setup steps for that product and platform.

An app with multiple targets or bundle IDs may need careful registration and configuration for each target. Verify the final built application identity.

## Verification checklist

After registration, confirm:

- The selected project ID is correct.
- The registered app identifier matches the actual client build.
- The configuration file or web configuration belongs to this project and app.
- The file is included in the correct project target or build configuration.
- No private server credential has been added to client code.
- A small test operation succeeds against the intended development environment.
- Security rules reject an operation the user should not be allowed to perform.

## Example: two environments, two clients

Suppose a team has a web app and an Android app, each with development and production environments.

One straightforward plan is:

```text
Project: book-tracker-dev
  Web app: book-tracker-web-dev
  Android app: com.example.booktracker.dev

Project: book-tracker-prod
  Web app: book-tracker-web
  Android app: com.example.booktracker
```

Another arrangement may be valid for a particular team. Whichever arrangement you choose, make environment selection explicit in build configuration and deployment steps. Do not rely only on a developer remembering which project was open in a browser tab.

## Exercise 1: find the mismatch

The Firebase console has an Android app registered as `com.example.shop`, but the Gradle build uses `com.example.shop.debug`. What should you verify?

### Answer

Check which application ID is used by the build variant being tested. Register the correct app identifier or adjust the build configuration according to the intended design, then use the matching configuration. Development and production variants may intentionally use different identifiers.

## Exercise 2: configuration or secret?

Classify each value as client configuration or private credential.

1. A Firebase web app ID.
2. A service-account private key.
3. A Firebase project ID.

### Answers

1. Client setup configuration.
2. Private credential; keep it in a trusted server environment and out of source control.
3. A project identifier commonly used by client configuration and tools; it is not an authorization secret.

## Coding challenge: create a registration plan

Plan registrations for a product called “Meal Planner” with a web client and an Android client. Include a development environment and list the identifier each registration needs.

### One possible solution

```text
Project display name: Meal Planner - Development
Project ID: meal-planner-dev-63bd
Web app nickname: meal-planner-web-dev
Android package: com.example.mealplanner.dev
Verification: compare project ID and Android package with the actual local build before testing.
```

The ID and package are examples. Use values that match your real project and build.

## Quick review

- Plan the project and environments before registering clients.
- Android package names and Apple bundle identifiers must match the built app.
- Web and mobile configuration values identify the app and project; they do not replace backend access controls.
- Verify project, app, and build configuration before debugging SDK calls.

## Check your understanding

1. What should match an Android registration? **The package/application ID of the app variant being configured.**
2. Is a Firebase project ID a private password? **No.** It identifies the project; authorization must be enforced separately.
3. What is a safe first test? **Run the app against the intended development project and verify both successful and denied operations.**

## References

- [Create a Firebase project](https://firebase.google.com/docs/web/setup)
