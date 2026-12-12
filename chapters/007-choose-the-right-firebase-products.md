# Chapter 007: Choose the Right Firebase Products

Firebase has many products, but a well-designed app usually starts with a small set. Product selection should follow the app's requirements, data shape, security needs, supported platforms, and expected usage.

## Learning goals

You will learn to:

- Turn an app requirement into a capability rather than a product name.
- Compare likely Firebase products at a high level.
- Ask questions that reveal whether a product fits.
- Avoid enabling services “just in case.”
- Document tradeoffs before implementation.

## Begin with verbs

Write down what people need to do. Examples:

```text
Visitor reads public information.
Member signs in.
Member creates a private record.
Member uploads an image.
Staff publishes an update.
The team sees crashes and usage patterns.
```

These verbs point to capabilities. Only then compare services that could provide them.

## A product-selection map

| Requirement | Product area to evaluate | Questions before choosing |
| --- | --- | --- |
| Identify users and sign them in | Firebase Authentication | Which providers, account flows, and recovery methods are needed? |
| Store structured app records | Cloud Firestore or Realtime Database | What queries, data relationships, offline behavior, and synchronization are required? |
| Store uploaded files | Cloud Storage | What file types, access paths, size limits, and delivery patterns are expected? |
| Run trusted backend logic | Cloud Functions or another server option | What triggers the work, and how will secrets, retries, and cost be handled? |
| Serve a static website | Firebase Hosting | Does the build output and routing model fit? |
| Deploy a full-stack web app | Firebase App Hosting or another hosting approach | Are the framework, build, runtime, and region requirements supported? |
| Send app notifications | Firebase Cloud Messaging | Which platforms and user permissions are involved? |
| Measure product events | Google Analytics for Firebase | Which questions will events answer, and what privacy consent is required? |
| Observe failures and latency | Crashlytics or Performance Monitoring | Which platforms and signals are needed? |

This table is a starting point. Product capabilities, platform support, prices, and configuration can change. Verify them for the intended platform and release.

## Compare data products by access pattern

Do not choose a database only because its name is familiar. Describe how the app reads and updates data:

- Do users need flexible queries across many fields?
- Does the app mainly listen to a small, synchronized tree of current values?
- Are records independent documents, hierarchical paths, or relational tables?
- What should work while offline?
- How will data be secured and migrated?
- What operations and limits affect the expected workload?

Later chapters compare Firestore and Realtime Database in more detail. SQL Connect and other Google Cloud data services may also be relevant for some applications. A requirement-driven comparison is safer than choosing by habit.

## Keep the first version small

For a prototype that displays public announcements, a database, sign-in, file storage, and server functions may all be unnecessary. If a second version adds private authoring, then add identity and a data source with a tested access policy.

Small designs are easier to understand, secure, test, and monitor. Keep a list of future needs instead of enabling unrelated services early.

## Example: classroom assignment tracker

Requirements:

1. Students sign in.
2. Students see assignments for their class.
3. Teachers create and edit assignments.
4. Students upload completed work.
5. The team wants to know whether the app crashes.

Candidate product areas:

- Authentication for identity.
- A database for classes, assignments, and submission metadata.
- Storage for submitted files.
- Security rules and possibly trusted server logic for role and ownership checks.
- Crashlytics for crash reporting on supported platforms.

Before choosing, determine how roles are assigned, whether files need malware scanning or retention controls, how class membership is verified, and what platform constraints apply. A user-editable `role: teacher` field alone must not grant teacher authority.

## Exercise 1: requirement or product?

Classify each as an app requirement or a product name.

1. “A customer can reset a forgotten password.”
2. “Cloud Storage for Firebase.”
3. “Only the document owner can edit a draft.”
4. “Send a notification after a delivery status changes.”

### Answers

1. Requirement.
2. Product name.
3. Requirement and authorization rule.
4. Requirement; messaging and trusted event handling may be product areas to evaluate.

## Exercise 2: remove unnecessary services

A one-page site displays a fixed opening-hours table. It has no accounts, no uploads, and no interactive data. Which product capabilities might be unnecessary for its first version?

### Answer

Authentication, a database, Storage, and server functions may be unnecessary. A static hosting option may be enough, depending on how the site is published. Revisit the choice if the requirements change.

## Coding challenge: create a decision record

For a recipe app where everyone can browse recipes but only authors can edit their own recipes, write a short decision record with: requirements, candidate products, open questions, and one rejected shortcut.

### One possible solution

```text
Requirements: public recipe reading; author accounts; private draft editing.
Candidates: Authentication; Firestore or another suitable database; Hosting for the web client.
Open questions: Do recipes need complex filters? Are images needed? How is authorship verified? What content moderation is required?
Rejected shortcut: Hiding the edit button for other authors without enforcing ownership in backend rules.
```

The product selection remains provisional until queries, rules, platform support, and cost are checked.

## Quick review

- Start from user actions and requirements.
- Compare products by data shape, operations, security, platform, and cost.
- Enable only what the current version needs.
- Verify the current feature set and plan constraints before committing to a product.

## Check your understanding

1. Should you select a database before writing down the app's queries? **No.** Understand access patterns first.
2. Does a user-interface check enforce ownership? **No.** Enforce access in a trusted backend control as well.
3. Why avoid enabling every product at the beginning? **It adds configuration and operational work without solving a current requirement.**

## References

- [Firebase products](https://firebase.google.com/products-build)
