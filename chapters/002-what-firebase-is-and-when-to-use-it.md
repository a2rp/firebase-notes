# Chapter 002: What Firebase Is and When to Use It

Firebase is a set of managed services for building and operating applications. Instead of writing every backend capability from scratch, a team can use Firebase products for common needs such as user sign-in, data storage, file uploads, app delivery, and monitoring. Your app still needs thoughtful design: you choose the services, configure them, write client and server code, and decide who may access each resource.

## Learning goals

After this lesson, you can:

- Describe Firebase as a collection of services connected to a project.
- Distinguish a client SDK from a server-side Admin SDK.
- Give examples of jobs Firebase can help with and jobs your app team still owns.
- Decide whether a small example is a reasonable Firebase use case.
- Explain why a managed backend does not remove security or cost decisions.

## Backend in plain language

A backend is the part of an application that handles work beyond drawing the current screen. It may store shared data, verify a user's identity, apply business rules, or send notifications. A mobile or web app is often called the **client**. The client communicates with backend services over a network.

For example, in a shared grocery-list app:

1. The client displays the list.
2. Authentication can establish which person is signed in.
3. A database can store list items.
4. Security rules can decide whether that person may read or change a particular item.
5. A server-side function can perform trusted work, such as validating an invitation.

These pieces work together, but they have different responsibilities. A screen hiding an “Edit” button is not a security boundary; the backend must also reject unauthorized writes.

## What Firebase can provide

Firebase product families include:

- **Build capabilities:** authentication, databases, storage, server-side functions, hosting, messaging, and app integrations.
- **Release and quality capabilities:** distribution to testers, crash reporting, performance observations, and testing tools.
- **Engagement capabilities:** analytics and configurable behavior such as Remote Config.
- **Development tools:** SDKs, command-line tools, local emulators, and project configuration.

Product availability and exact features can differ by platform, product edition, and over time. Before designing around a specific feature, check its current setup, platform support, limits, and billing details in the official product documentation.

## What Firebase does not decide for you

Firebase does not automatically:

- Pick a good data model for your users and queries.
- Make every database or uploaded file private by default for your intended use.
- Prevent your app from exposing sensitive data in client code.
- Choose a safe account-recovery or authorization policy.
- Guarantee that every request is free or within quota.
- Replace backups, incident response, privacy choices, or careful testing.

Treat the service as a toolkit. Your application design determines how the toolkit is used.

## Client SDK and Admin SDK

The **client SDK** runs inside a web, Android, iOS, or other supported app. It is designed for user-facing operations. For example, a signed-in user can ask a database to load their visible tasks. Access must be protected by rules or other supported controls.

The **Admin SDK** runs in a trusted server environment. It can perform privileged operations, such as managing users or writing server-validated data. Because it has elevated authority, do not put Admin credentials or service-account private keys in a browser or mobile app. Keep privileged code on a controlled server and validate requests before acting on them.

Example distinction:

```text
Browser app: “Load the tasks I am allowed to see.”
Trusted server: “After checking the request, create an invitation record.”
```

The exact APIs vary by language and product; the important distinction is where code runs and what authority it has.

## When Firebase may fit

Firebase may be a good candidate when:

- You are building a web or mobile application and want managed identity, data, storage, or delivery services.
- You want client SDKs and local tools for rapid prototyping.
- Your data and access patterns fit the selected product's model and limits.
- Your team can configure security, monitor usage, and operate the system responsibly.

It may be a poor fit when a required feature is unsupported, a data model does not fit the service, a strict deployment constraint cannot be met, or a different system already satisfies the need more simply. Compare requirements before choosing.

## Example: a public event page

Requirement: display a fixed event schedule to everyone. The schedule changes once a year.

Possible design: publish a static page. A database and sign-in system may be unnecessary. Hosting can be considered for serving the page, but even that is a choice rather than a requirement.

Now add a requirement: organizers update schedules without changing the page, and only organizers may edit them. A database becomes more useful. You must then define organizer identity, access control, validation, and a publishing workflow.

The lesson is to start with behavior and constraints, then select services.

## Exercise 1: client or trusted server?

Classify each task as usually suitable for a client SDK, trusted server code, or either depending on design.

1. Display a user's own profile in the app.
2. Use a private service-account key to perform an administrative operation.
3. Ask the database to save a user's task after access rules validate it.
4. Calculate a final price using a trusted discount policy that clients must not alter.

### Answers

1. Usually a client SDK, with backend access controls.
2. Trusted server code only; never ship the private key in the client.
3. Usually a client SDK can request this, while database rules enforce allowed access and data shape.
4. Put authoritative pricing logic in trusted server code. The client may show an estimate, but the server should validate the final value.

## Exercise 2: is a database needed?

A portfolio page contains three paragraphs and two images. The owner edits it only when releasing a new version. Is a live database automatically needed?

### Answer

No. Content can be bundled with or built into a static site. A database is useful when content needs to change independently, be queried dynamically, or be managed by users or staff through an application. Avoid adding a service without a requirement.

## Coding challenge: write a service decision

Plan a private habit tracker. Users sign in, record a daily habit, and view only their own history. Write down (a) one possible identity service, (b) one possible data service, (c) where the access decision must be enforced, and (d) one thing to monitor.

### One possible solution

- Identity: Firebase Authentication.
- Data: Cloud Firestore or Realtime Database, selected after comparing query and synchronization needs.
- Access enforcement: the database's server-enforced security rules, tested with allowed and denied cases. Hiding another user's records in the interface is not enough.
- Monitoring: database reads and writes, error rates, and cost or quota usage. Avoid recording sensitive habit details in analytics unless there is a clear, privacy-reviewed reason.

## Quick review

- Firebase offers related managed services; you assemble the services your app needs.
- Client code is user-facing and should not contain privileged secrets.
- Trusted server code can hold elevated authority, so it needs validation and careful access control.
- Managed services still require security design, testing, privacy decisions, and cost monitoring.

## Check your understanding

1. Does Firebase automatically choose the correct database? **No.** You select one based on your data and access patterns.
2. Can a mobile app safely contain an Admin private key? **No.** Keep privileged credentials on a trusted server.
3. What should you do before choosing a product? **Write the app requirements, compare the product's model and constraints, and plan security and operations.**

## References

- [Firebase overview](https://firebase.google.com/docs)
