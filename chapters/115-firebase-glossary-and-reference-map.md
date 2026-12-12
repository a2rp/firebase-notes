# Chapter 115: Firebase Glossary and Reference Map

Use this chapter as a plain-language lookup while studying. Product features, limits, and names can change, so verify current project settings when making implementation decisions.

## Core Firebase terms

- **Firebase project:** A container that connects app registrations, services, configuration, access, and billing.
- **Firebase app:** A registered web, Android, Apple, or other client associated with a project.
- **Project ID:** A globally unique identifier used to target a Firebase/Google Cloud project.
- **Firebase Console:** The web interface for configuring and observing Firebase projects.
- **Firebase CLI:** A command-line tool used for local development and deployment tasks.
- **Firebase SDK:** Client or server libraries that let code use Firebase services.
- **Emulator Suite:** Local tools for developing and testing supported Firebase services without using live project data.
- **Google Cloud:** The underlying cloud environment where many Firebase project resources and controls are managed.

## Identity and security

- **Authentication (Auth):** Identifies a user and tracks sign-in state.
- **Authorization:** Decides what an identified user or service may do.
- **UID:** A stable identifier for an Auth user.
- **Provider:** A way a user signs in, such as email/password or a federated identity provider.
- **ID token:** A signed token that represents a user's authenticated identity; treat it as sensitive.
- **Admin SDK:** A privileged server library for administrative Firebase operations.
- **Security Rules:** Server-enforced access and validation policies for supported Firebase resources.
- **App Check:** Helps verify requests come from an expected app or device environment; it does not replace authorization.
- **Least privilege:** Giving an identity only the permissions it needs.
- **Service account:** A non-human Google Cloud identity used by trusted software.
- **Secret Manager:** A service for storing sensitive configuration and credentials for trusted workloads.

## Data and storage

- **Cloud Firestore:** A document database with collections, documents, indexes, queries, and real-time listeners.
- **Realtime Database:** A JSON-tree database with real-time synchronization.
- **Collection:** A group of Firestore documents.
- **Document:** A Firestore record with fields and values.
- **Subcollection:** A collection nested beneath a Firestore document.
- **Index:** A data structure that supports a query shape efficiently.
- **Snapshot listener:** A client subscription that receives initial and subsequent data changes.
- **Offline persistence:** Local caching and queued behavior that can help apps work during connectivity loss.
- **Cloud Storage for Firebase:** Object storage commonly used for files such as images or documents.
- **Object path:** The name/path of a file stored in a bucket.
- **Download URL:** A URL that can provide access to a stored object; sharing it has privacy implications.
- **Data model:** The organization of records and relationships to support product needs, queries, and rules.
- **Denormalization:** Storing selected duplicate values to make reads simpler or faster, with a plan to keep copies consistent.
- **Pagination:** Loading a bounded portion of a larger data set at a time.

## Server and messaging

- **Cloud Functions for Firebase:** Managed functions that run in response to HTTPS requests or events.
- **Callable function:** An HTTPS function invoked through a Firebase client SDK with supported auth/App Check context.
- **Event-driven function:** A function triggered by a service event, such as a Firestore write.
- **Trigger:** The event or request condition that starts a function.
- **Idempotency:** A property where repeating an operation has the same intended result as performing it once.
- **Retry:** A repeated attempt after a failure; retry only when appropriate and bound the attempts.
- **Cloud Messaging (FCM):** A service for sending messages to app installations or groups of installations.
- **Registration token:** An identifier used by FCM for a particular app installation; it can change or become invalid.
- **Topic:** An FCM grouping used to send messages to subscribed installations; not a substitute for sensitive authorization.
- **Notification:** User-visible or in-app information about an event.

## Analytics, quality, and configuration

- **Analytics event:** A recorded interaction or state change used to understand app behavior.
- **Key event:** An Analytics event marked as especially important to the product.
- **BigQuery export:** A way to analyze supported Analytics data using SQL in BigQuery.
- **Crashlytics:** Crash reporting and diagnostics for supported apps.
- **Performance Monitoring:** Measurements of app and network performance.
- **Test Lab:** Cloud-hosted testing across device configurations.
- **Remote Config:** Server-managed parameters that can change app behavior without requiring a new binary release.
- **A/B test:** A controlled comparison of variants against a defined outcome.
- **Experiment audience:** The eligible user group that may receive a configuration or experiment variant.

## Hosting, automation, and operations

- **Firebase Hosting:** Hosting for web assets with release and preview capabilities.
- **App Hosting:** A managed deployment option for supported full-stack web frameworks.
- **Preview channel:** A temporary Hosting release used to review a proposed change.
- **CI:** Continuous integration; automated checks run against code changes.
- **CD:** Continuous delivery or deployment; automated preparation or release of verified changes.
- **GitHub Actions:** Workflow automation that can run checks and deployments based on repository events.
- **Quota:** A service usage allowance or limit, sometimes scoped by time or resource.
- **Budget alert:** A notification when measured spend reaches a configured threshold; not necessarily a shutoff.
- **Monitoring:** Collecting service, usage, latency, and error signals to detect and diagnose issues.
- **Smoke test:** A brief check of important user flows after a deployment.
- **Rollback:** Restoring an earlier deployment or configuration; it may not undo database writes.

## Product relationship map

### Sign-in and private data

    User signs in
        -> Authentication provides a UID
        -> client queries data for that UID
        -> Security Rules verify identity, path, fields, and operation
        -> Firestore or Storage returns only allowed data

### Trusted backend work

    Client sends an authorized request or writes an allowed record
        -> Cloud Function processes an event or callable request
        -> function validates data and uses a trusted service identity
        -> function writes an idempotent result
        -> logs and monitoring reveal safe outcome details

### Release workflow

    pull request
        -> CI checks, tests, and build
        -> preview for review
        -> protected merge
        -> production deployment with limited credentials
        -> smoke test and monitoring

## Choose a service by the job

- User sign-in and identity: Authentication.
- Structured documents with indexed queries: Cloud Firestore.
- Deep JSON tree with real-time synchronization: Realtime Database.
- Images and binary files: Cloud Storage for Firebase.
- Backend logic triggered by events or HTTPS requests: Cloud Functions for Firebase.
- Static web assets and preview releases: Firebase Hosting.
- App installation notifications: Firebase Cloud Messaging.
- Abuse resistance for supported services: App Check, alongside authorization.
- Product usage measurement: Analytics, with suitable privacy and consent controls.

## Exercises with answers

### Exercise 1

Which term answers “Who is signed in?”

**Answer:** Authentication. Authorization answers what that signed-in user may do.

### Exercise 2

Which term describes repeating an event handler without creating duplicate outcomes?

**Answer:** Idempotency.

### Exercise 3

Does a preview channel automatically create an isolated backend database?

**Answer:** No. It is a Hosting release. Use a separate Firebase project when backend isolation is required.

### Exercise 4

What does App Check establish, and what does it not establish?

**Answer:** It helps attest that a request came from an expected app/device environment. It does not establish that the user is authorized to read a particular document.

### Exercise 5

Does a budget alert guarantee that a service stops spending at the threshold?

**Answer:** No. It is a notification mechanism, not necessarily an enforcement limit.

### Exercise 6

Which service is a common choice for storing user-uploaded images?

**Answer:** Cloud Storage for Firebase, protected by Storage Rules and an ownership design.

### Exercise 7

Why is a download URL a privacy decision?

**Answer:** Anyone with a usable URL may be able to access the object depending on how it is configured and shared. Avoid exposing sensitive files through publicly shared links.

### Exercise 8

Where should a server service-account credential be placed?

**Answer:** In a protected server environment or secret-management system, never in a browser bundle or public repository.

## Solved capstone: draw your Firebase architecture

**Challenge:** An app has sign-in, user profiles, private photos, chat messages, push notifications, and a web release. Name the services and one key control for each.

**Solution:**

    Authentication: identify users and establish UID
    Firestore: profiles and chat records, with owner/member rules
    Storage: private photo objects, with UID-based path and size/type rules
    Cloud Functions: trusted notification work, made idempotent
    Cloud Messaging: deliver messages to valid installations, without trusting client recipient claims
    App Check: help limit requests to expected app instances
    Hosting: serve reviewed web releases and temporary previews
    CI workflow: run tests and deploy only from protected branches
    Monitoring: observe errors, latency, quotas, and unexpected usage
    deletion workflow: remove profile records, photos, push links, and tracked copies

## Final checklist

- [ ] I can explain the core Firebase service names in plain language.
- [ ] I know the difference between identity, authorization, and app attestation.
- [ ] I can trace a client request through rules and backend processing.
- [ ] I can select likely Firebase services for common product needs.
- [ ] I know that quotas, prices, product names, and capabilities should be checked against current project settings.

## Course completion

You have reached the end of the Firebase notes course. Revisit chapters alongside a small development project, keep emulator tests for both allowed and denied access, and review your security, privacy, monitoring, and deployment decisions before launching to real users.

## References

- [Firebase product documentation](https://firebase.google.com/docs)
