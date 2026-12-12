# Chapter 004: Firebase Console and Project Settings

The Firebase console is a web interface for viewing projects, registering apps, configuring products, and checking project status. It is useful for learning and administration, but it is not the only way to work: command-line tools, SDKs, and Google Cloud tools are also used in many workflows.

## Learning goals

By the end of this chapter, you can:

- Find the important kinds of project information in the Firebase console.
- Distinguish project-level settings from app-specific setup.
- Treat permissions, billing, and service-account settings carefully.
- Identify which configuration belongs in a client and which must remain secret.
- Make a repeatable pre-change and pre-deployment check.

## What the console is for

The console presents a project's configuration and product dashboards. Depending on the product, you may use it to:

- Create or select a Firebase project.
- Register web, Android, Apple, or other supported app clients.
- Enable sign-in methods and configure product behavior.
- Inspect database, storage, hosting, or monitoring status.
- Review project members, access roles, billing links, and usage information.
- Download or view app setup configuration where appropriate.

Console labels and page layout can change. Learn what kind of setting you need rather than memorizing a sequence of clicks. Before changing a setting, confirm the selected project and read the explanation shown for that setting.

## Project settings versus product settings

Project-level settings apply broadly to the project. Examples include its display name, project ID, project users and roles, or links to billing and cloud configuration.

Product settings belong to a particular capability. Examples include enabled sign-in providers, database region or rules, Storage rules, Hosting sites, or Analytics configuration. A project may have many products, and each product has its own setup and operational behavior.

App-specific setup information is tied to a registered platform client. A web app's configuration is not a replacement for an Android app's package name or an Apple app's bundle ID.

## Permissions and least privilege

Project membership determines who can administer or work with project resources. Grant only the access a person or automation needs. A teammate who needs to inspect a dashboard may not need permission to change billing, manage users, or deploy privileged services.

Before granting access:

1. Identify the exact task the person or automation must perform.
2. Choose the narrowest suitable role available for that task.
3. Confirm whether the role applies at a project or broader cloud level.
4. Remove access when it is no longer required.
5. Review automation credentials and ownership as part of regular maintenance.

Role names and available permission scopes can change. Check current role details rather than assigning a broad administrator role for convenience.

## Configuration values and secrets

Some platform configuration values are designed to be shipped with a client so the SDK knows which project and app to use. Their visibility does not provide access control. Protect backend data with product security rules and trusted server validation.

Private keys, service-account credentials, database passwords, and other server secrets are different. Do not commit them, paste them into public examples, or embed them in web or mobile apps. Use an appropriate secret-management mechanism for trusted server environments and restrict access to it.

If a secret is accidentally exposed, removing it from the latest file is not enough: treat it as compromised, rotate or revoke it, review access and logs as appropriate, and remove it from repository history where necessary.

## A safe console workflow

Use this short checklist before a significant change:

1. Read the project display name and project ID; make sure they identify the intended environment.
2. Read the setting's scope: project-wide, app-specific, or product-specific.
3. Record the old value or current behavior if rollback matters.
4. Change one related setting at a time.
5. Test the affected app and access paths, including a denied case where relevant.
6. Note who made the change and why in the team's normal change record.

For deployments, also inspect the CLI's active project or explicit deployment target. A browser tab and a terminal can point at different projects.

## Example: registering a web client

Imagine a small reading app already has a development project. The developer wants a browser client.

1. Select the development project and verify its project ID.
2. Register the web app with a recognizable app nickname.
3. Add the generated setup configuration to the correct development build configuration.
4. Initialize the web SDK in the application code.
5. Test that the app connects to the intended project.
6. Confirm that database rules do not grant unintended public access.

Registering the app does not create a secure data model or decide which users may read each record.

## Exercise 1: categorize a setting

Classify each as most likely project-level, app-specific, or product-specific.

1. Android package name.
2. Firestore security rules.
3. Project display name.
4. Email/password sign-in enabled for the project.

### Answers

1. App-specific registration information.
2. Product-specific (Firestore).
3. Project-level.
4. Product-specific (Authentication).

## Exercise 2: identify the safer permission

A teammate only needs to view monitoring dashboards. Should you give them the broadest project administrator role so they can get started quickly?

### Answer

No. Identify a suitable read-only role for the required dashboards and grant the narrowest access that works. Verify whether the role exposes other data or projects, and review access later.

## Coding challenge: deployment preflight

Write a five-item preflight checklist for deploying a change to a Firebase project. Include a project-identity check, a secret check, and a security check.

### One possible solution

```text
1. Confirm the selected project ID is the intended environment.
2. Confirm the app configuration and CLI target match that environment.
3. Check that no private key or server secret is included in the changes.
4. Review rules and test both allowed and denied access cases.
5. Review the deployment diff, then monitor errors and usage after deployment.
```

## Quick review

- The console is one interface for project and product configuration; its exact layout can change.
- Know whether a value belongs to a project, app registration, or product.
- Use least privilege for people and automation.
- Client setup values identify a project; they do not replace rules or server authorization.
- Keep privileged credentials out of client code and source control.

## Check your understanding

1. Why verify the project ID before changing settings? **Names can be similar, and the ID helps confirm the exact environment.**
2. Does an app configuration value make a database private? **No.** Use the database's access controls and test them.
3. What should happen after a private key is exposed? **Treat it as compromised, revoke or rotate it, and review the affected systems and repository exposure.**

## References

- [Firebase console](https://firebase.google.com/docs/projects/learn-more)
