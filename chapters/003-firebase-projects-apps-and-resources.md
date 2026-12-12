# Chapter 003: Firebase Projects, Apps, and Resources

Before installing an SDK, learn the three things that are easy to confuse: a **project**, a registered **app**, and a Firebase **product/resource**.

## Learning goals

After this chapter, you can:

- Explain what a Firebase project groups together.
- Describe why one project can contain more than one registered app.
- Recognize common project identifiers and app identifiers.
- Plan development and production environments deliberately.
- Avoid assuming that shared project membership means data is automatically safe.

## The three layers

### 1. Firebase project

A Firebase project is the main container for an application or a related set of applications and backend resources. It has a human-friendly display name and a project ID used by tools and services. The project is connected to a Google Cloud project, so project-level settings and resources may also appear in Google Cloud tooling.

Example display name: `Study Planner - Development`

Example project ID: `study-planner-dev-42ab`

The display name helps people recognize the project. The ID is a machine-facing identifier used in configuration and commands. Choose IDs carefully because they are used in service addresses and are not a casual label to change later.

### 2. Registered app

An app registration tells Firebase that one client application belongs to the project. A project might register a web app and an Android app that connect to the same backend. They have different platform identifiers and setup configuration.

Typical identifiers include:

- **Web app:** a Firebase app ID and web configuration values.
- **Android app:** the Android package name, such as `com.example.studyplanner`.
- **Apple app:** a bundle identifier, such as `com.example.StudyPlanner`.

Identifiers must match the actual application platform configuration. Registering the wrong package name or bundle ID can cause setup or service integration problems.

### 3. Product and resource

Products are capabilities you enable or configure for a project: for example, Authentication, a database, Storage, Functions, or Hosting. Each product can have its own resources and settings. A database instance, storage bucket, deployed function, or hosting site is a resource used by one or more registered apps.

Do not assume every app automatically has every product enabled. Setup and access configuration are product-specific.

## A picture in text

```text
Firebase project: study-planner-dev-42ab
├── Registered web app: study-planner-web
├── Registered Android app: com.example.studyplanner
├── Authentication configuration
├── Cloud Firestore database
├── Storage bucket
└── Hosting site
```

Both registered apps may use resources in the project, but each app still needs the correct platform setup. The database and storage rules must still decide which signed-in users can read or write which data.

## Separate projects for environments

An environment is a place where a version of an app runs, such as local development, testing, staging, or production. A common approach is to use separate Firebase projects for development and production:

```text
study-planner-dev-42ab   -> test accounts and sample data
study-planner-prod-8f10  -> real users and production data
```

Benefits include reduced chance of accidentally changing production data while experimenting, separate monitoring and billing visibility, and clearer deployment targets. The exact layout depends on team and product requirements. Avoid copying production data into development unless there is a reviewed reason and sensitive information is handled safely.

Project separation does not itself make the production project secure. Each product still needs appropriate rules, identity configuration, operational controls, and tests.

## Configuration is not authorization

Client configuration identifies a Firebase project and app so the SDK can connect. Some configuration values are expected to be included in client applications. They are not substitutes for server-side authorization.

Security comes from controls such as:

- Authentication, which can identify a signed-in user.
- Firestore, Realtime Database, or Storage security rules, where supported.
- Server-side validation for operations that need trusted authority.
- App Check and other abuse protections, where appropriate.

Never place a private service-account key or other server secret in client configuration. A project ID being visible does not mean rules can be skipped; a hidden project ID does not secure public access.

## Example: web and mobile clients

Suppose a recipe service has a website and an Android app. Both need to show the same public recipes and let signed-in authors manage their own drafts.

1. Create a project for the service's environment.
2. Register the web client with its web app configuration.
3. Register Android using the exact package name used by the Android application.
4. Configure the needed products.
5. Design database rules so public recipes are readable as intended and only an authorized author can edit their own draft.
6. Test both permitted and denied actions.

The shared backend can serve multiple clients; it does not mean all clients should have identical privileges.

## Exercise 1: label the layer

Classify each item as project, app registration, or product/resource.

1. `com.example.notes` for an Android client.
2. A container named `Notes - Test` with ID `notes-test-91c2`.
3. A Cloud Firestore database.
4. A website registered with Firebase.

### Answers

1. App registration identifier (Android package name).
2. Firebase project (display name and project ID).
3. Product/resource.
4. App registration.

## Exercise 2: choose an environment plan

A developer wants to try new database rules without risking the production app's data. Give one practical setup choice and one additional safeguard.

### Answer

Use a separate development or test Firebase project and point the local app configuration at that project. Also test the rules with both allowed and denied cases, and verify the selected project before deploying. A project name that includes `dev` or `test` can help a human notice the target, but labels alone are not a technical safeguard.

## Coding challenge: make an inventory

For an app named “Garden Journal,” write a simple project inventory with one web app and one Android app, plus two products it might use. Include one environment warning.

### One possible solution

```text
Project: Garden Journal Development
Project ID: garden-journal-dev-7ac1
Apps:
  - Web: garden-journal-web
  - Android package: com.example.gardenjournal
Products to evaluate:
  - Firebase Authentication for user identity
  - Cloud Firestore for journal entries
Warning: This is the development project; verify the active project before deploying or using real user data.
```

The products are candidates, not an instruction to use them without checking the app's requirements.

## Quick review

- A project is a container; an app registration identifies a particular client; products provide backend capabilities.
- Multiple client apps can use resources associated with one project.
- Development and production separation can reduce mistakes, but it does not replace access controls.
- Client setup values identify a project. They do not grant a user permission to access protected data.

## Check your understanding

1. Can a project have both web and Android app registrations? **Yes.** They have separate platform setup details.
2. Does an Android package name replace the Firebase project ID? **No.** They identify different things.
3. What should you verify before deploying? **The target project and environment, the changes being deployed, and relevant security configuration.**

## References

- [Firebase projects](https://firebase.google.com/docs/projects/learn-more)
