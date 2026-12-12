# Chapter 061: Cloud Functions Overview, Generations, and Regions

Cloud Functions for Firebase lets you run backend code without managing a server machine. A function can respond to an HTTPS request, a Firebase product event, or a scheduled task. You write the behavior; the platform provisions and scales the runtime.

The browser or mobile app is an untrusted environment. A function is useful when work needs a trusted server boundary: checking a payment event, validating a complex action, cleaning up files, sending a privileged notification, or coordinating several services.

## 1. A function in plain language

Think of a function as a named backend job with:

1. A **trigger** that says when the job should run.
2. A **handler** that contains the code.
3. **Configuration** such as region, memory, timeout, and concurrency.
4. A runtime identity that determines which cloud resources the code may access.

Examples:

- A user creates a Firestore document; a function checks it and sets a status.
- A client sends an HTTPS request; a function validates the request and returns JSON.
- A new Storage object arrives; a function generates a thumbnail.
- A schedule starts every night; a function removes expired temporary records.

Functions are not a replacement for every client operation. A simple, authorized read from Firestore should usually use the client SDK and well-designed Security Rules. A function adds a network hop, execution time, and cost, so reserve it for server-side logic and privileged work.

## 2. First generation and second generation

Firebase has 1st-generation and 2nd-generation Cloud Functions. The original 1st gen remains supported, but Firebase recommends choosing 2nd gen for new functions where possible. Second gen uses Cloud Run and Eventarc infrastructure, offering broader event options and more runtime configurability. It also supports concurrent requests per instance, while 1st gen handles one request per instance.

| Topic | 1st gen | 2nd gen |
| --- | --- | --- |
| Infrastructure | Original Functions platform | Built on Cloud Run and Eventarc |
| Concurrency | One request per instance | Configurable concurrency; multiple requests can share an instance |
| Event support | Earlier set of triggers | Broader event integration |
| Typical Node import | `firebase-functions/v1` | `firebase-functions/v2/...` modules |
| New projects | Existing compatibility use cases | Preferred starting point when supported |

Do not assume a 2nd-gen function is automatically faster or cheaper in every situation. Concurrency can improve resource use, but shared process state must be safe for simultaneous requests. Compare the options for your workload and check current limits before relying on a particular timeout, memory size, or concurrency value.

Some features have generation-specific support. For example, Analytics event triggers are not supported in 2nd gen, so a project may need a 1st-gen function for that trigger while using 2nd gen for other work. Both generations can coexist, but avoid mixing them without a reason and document why a legacy trigger remains.

## 3. Common trigger categories

- **HTTPS request:** any client can call a public endpoint unless you implement authentication and authorization.
- **Callable request:** a Firebase SDK-integrated request/response pattern that includes Firebase authentication and App Check context when available. The function still must authorize the operation.
- **Background event:** responds to Auth, Firestore, Realtime Database, Storage, or other supported event sources.
- **Scheduled job:** runs based on a Cloud Scheduler schedule.

Triggers can happen more than once under some delivery conditions. Event functions should be designed to tolerate duplicate events. A later chapter covers idempotency and retries in depth.

## 4. Choose a region deliberately

Functions run in regions. Region choice affects latency, data location, cross-region transfer, and sometimes the set of available features or pricing tier. For a background function that reads Firestore or reacts to a Storage bucket, start by locating the function near that database or bucket. For an HTTPS function, consider both users and the services it calls.

Firebase's default region is commonly `us-central1` when none is specified, but relying on implicit defaults can hide an architecture decision. Set the region explicitly and confirm that it is supported for the generation and trigger you use.

For example, a 2nd-gen Firestore trigger might specify its region like this:

```js
const { onDocumentCreated } = require("firebase-functions/v2/firestore");

exports.onNewOrder = onDocumentCreated(
  {
    document: "orders/{orderId}",
    region: "us-central1", // Example only; match your database location.
  },
  async (event) => {
    const order = event.data?.data();
    if (!order) return;

    console.log("Received order", event.params.orderId, order.status);
  },
);
```

Use the nearest compatible region for the database. For a multi-region database, select the recommended nearby Functions region rather than assuming the database's location label is itself a valid Functions region. Cross-region calls add network latency and may increase transfer costs.

## 5. Runtime language and local development

The Firebase Functions SDK supports Node.js and Python across the 2nd-gen feature set. The exact supported language versions evolve, so choose a currently supported runtime and keep the runtime declaration aligned with your local toolchain and deployment environment.

Typical project files include:

- `functions/` for backend source code.
- `firebase.json` for project and emulator configuration.
- `firestore.rules`, `storage.rules`, or database rules for client access control.
- `package.json` and a lockfile for Node dependencies, or equivalent Python dependency files.

Run the Emulator Suite before deployment to test local HTTP functions and supported background triggers. Use a demo project ID where possible. A local test does not validate production IAM, billing, region availability, or every hosted service behavior.

## 6. Deployment and costs

Deploying functions requires the right project selection and permissions. A typical command is:

```sh
firebase deploy --only functions
```

For a safer release, deploy one function or an intentional group, inspect logs, and test the deployed endpoint or trigger. Keep secrets out of source code and grant the runtime service account only the permissions it needs.

Common cost dimensions include invocations, compute time, allocated memory and CPU, networking, and related services. Some products have no-cost quotas, but they do not remove the need to review current billing requirements. A frequent surprise is an infinite or frequently retried event loop that keeps invoking a function. Monitor invocation counts and errors after release.

## 7. When to use a function (and when not to)

Use a function when the operation needs a trusted backend, should run after a server-side event, must hide a privileged credential, or coordinates a workflow that clients must not control.

Avoid a function when a direct client SDK operation is safe under Security Rules, when the task is a long-running data pipeline better suited to another service, or when invoking a backend adds no real validation or value. Never put an Admin SDK service account key in a web or mobile app.

## 8. Exercises with answers

### Exercise 1: Select a trigger

A signed-in user clicks “request password reset.” Which Firebase feature is the direct fit: a Storage event or an HTTPS/Authentication flow?

**Answer:** Use Firebase Authentication's password reset flow for the standard operation. Do not create a Storage trigger. A custom HTTPS function is only needed if there is a specific trusted workflow around it.

### Exercise 2: Select a generation

You are starting a new ordinary HTTP endpoint and have no legacy constraint. Which generation should you investigate first?

**Answer:** 2nd gen, because Firebase recommends it for new functions where possible. Verify that its runtime, trigger, and region support the feature you need.

### Exercise 3: Pick a region

A Storage bucket is in a European region, but the function that processes each upload is in `us-central1`. What is the likely issue?

**Answer:** Each event may require a cross-region call, increasing latency and potentially transfer cost. Choose a supported Functions region close to the bucket, while considering other services and data-location requirements.

### Exercise 4: Should every read go through a function?

An app needs to display a public list of articles that Firestore Rules already allow it to read. Does it need a function for every query?

**Answer:** Usually no. The client Firestore SDK can perform the query directly under well-designed Security Rules. A function is appropriate when trusted server-side logic is required.

### Exercise 5: Duplicate event

A function is triggered when a document is created. Why should it consider that an event might be delivered again?

**Answer:** Event delivery can be at least once. Duplicate delivery can repeat side effects, so later processing should be idempotent or record that the event has already been applied.

## 9. Coding challenge with solution

**Challenge:** Define a 2nd-gen Firestore document-created trigger for `orders/{orderId}` in an explicit region. Log the order ID and safely handle missing event data.

**Solution:**

```js
const { onDocumentCreated } = require("firebase-functions/v2/firestore");

exports.logNewOrder = onDocumentCreated(
  { document: "orders/{orderId}", region: "us-central1" },
  async (event) => {
    const data = event.data?.data();
    if (!data) {
      console.warn("Created event has no document data", event.params.orderId);
      return;
    }

    console.log(`New order: ${event.params.orderId}`, data.status ?? "status missing");
  },
);
```

Replace the example region with one compatible with your Firestore location. Logging is useful for the lesson, but a production order processor also needs authorization boundaries, retry-safe side effects, structured logs, and error monitoring.

## Chapter checklist

- I can explain a function's trigger, handler, configuration, and runtime identity.
- I know the main distinction between 1st-gen and 2nd-gen Functions.
- I choose a generation and region based on trigger support and nearby resources.
- I know that Functions add costs and should not replace secure direct SDK operations without a reason.
- I test locally, deploy intentionally, and plan for duplicate events.

## References

- [Cloud Functions for Firebase](https://firebase.google.com/docs/functions)
