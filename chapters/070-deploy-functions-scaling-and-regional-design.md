# Chapter 070: Deploy Functions, Scale, and Choose Regions

Cloud Functions can add instances when work increases and remove them when traffic falls. Good design means choosing a suitable region, setting practical resource limits, and deploying only after testing. More instances do not fix inefficient code or a database bottleneck.

## 1. Choose a region based on the work

Functions run in a specific region. Consider:

- Where your Firestore database, Realtime Database, or Storage bucket lives.
- Where your users are located, especially for HTTP and callable functions.
- Data residency requirements and available product regions.
- Cross-region latency and network transfer costs.
- Whether the chosen trigger and generation support that region.

For a background trigger that reads a Firestore database or processes a Storage object, prefer a compatible Functions region close to that resource. If a function runs far away from its database, each read/write may add latency. For multi-region databases, use the product's current recommended nearby Functions region rather than guessing from a database label.

Set the region explicitly in the function definition. A project's default region can be convenient, but explicit configuration makes architecture easier to review and reduces surprises when defaults change.

## 2. Configure runtime resources

2nd-gen functions can configure memory, CPU, timeout, minimum instances, maximum instances, and concurrency. Choose these based on measurements and workload:

```js
const { onRequest } = require("firebase-functions/v2/https");

exports.resizePreview = onRequest(
  {
    region: "us-central1",
    memory: "1GiB",
    timeoutSeconds: 120,
    maxInstances: 10,
    concurrency: 20,
  },
  async (req, res) => {
    // Process the request using bounded memory and time.
    return res.status(200).json({ ready: true });
  },
);
```

These values are examples, not universal recommendations. A memory-heavy image task may need more memory; a lightweight JSON endpoint may need less. Concurrency is available only with compatible CPU settings. Check current limits for the generation and region you deploy.

## 3. Understand scaling controls

- **`maxInstances`:** caps the number of parallel instances for a function. It can help control downstream pressure and resource usage, but traffic above the limit may wait or fail depending on the request and service behavior.
- **`minInstances`:** keeps a minimum number of instances ready to reduce cold-start latency. Idle allocated capacity can still be billed; use it only for latency-sensitive workloads.
- **`concurrency`:** sets how many requests one 2nd-gen instance can handle at the same time. Higher concurrency can reduce instance count, but each instance may need more memory/CPU and your code must be safe for simultaneous requests.
- **Memory and CPU:** higher resources may speed up work but cost more. Measure with realistic input sizes.
- **Timeout:** a ceiling for execution time, not a reason to let the function run indefinitely. Return HTTP responses and background work promptly.

Global defaults can reduce repetition, but set per-function overrides for different workloads. Do not use one large configuration for every function just because a single function processes images.

## 4. Design for concurrency

In 2nd gen, multiple requests may run in the same process at once. Avoid mutable global state such as “current user” or “current request.” A module-level database client is fine; a module-level variable that is overwritten per request is dangerous.

```js
// Good: shared client object, request data stays local to the handler.
const db = getFirestore();

exports.lookup = onRequest(async (req, res) => {
  const userId = req.query.userId;
  const profile = await db.doc(`profiles/${userId}`).get();
  return res.json({ exists: profile.exists });
});
```

When increasing concurrency, test with parallel requests in a staging environment. Check database connection limits, memory use, external provider rate limits, and shared caches.

## 5. Limit downstream pressure

Autoscaling can create more instances quickly. That is useful for throughput but can overwhelm a database or external API if every instance sends many requests. Use `maxInstances` or task queue rate limits to protect dependencies. Add timeouts and backoff when calling remote APIs, and track the total fan-out.

For example, if 10 function instances each process 20 concurrent requests and each request makes 5 downstream calls, a burst could create about 1,000 downstream calls in flight. Estimate concurrency across the whole system, not just per function.

## 6. Deploy safely

Before deployment, review target project, source files, secrets, functions selected, region, and resource settings. A simple command deploys all functions:

```sh
firebase deploy --only functions
```

For a focused change, deploy one named function:

```sh
firebase deploy --only functions:lookup
```

The Firebase CLI uses the selected project, so check it before deploying:

```sh
firebase use
firebase projects:list
```

After deployment, call the function or create a controlled test event, inspect logs, check error rate and duration, and verify that the deployed region matches the design. Keep a rollback plan and be aware that deleting or changing a function trigger is a separate operational change.

## 7. Observe scaling and costs

Monitor invocation count, latency, errors, instance count, memory use, and downstream API failures. For a function with unusually high invocations, look for:

- A trigger loop caused by the function's own database writes.
- Duplicate events that repeat work.
- A client polling too frequently.
- Excessive retries or timeouts.
- A function deployed in the wrong region.
- A large result set or unbounded loop.

Function execution is only one part of cost. Also account for database reads/writes, Storage, network transfer, Secret Manager, scheduler jobs, logs, and build artifacts. Use current billing reports and budget alerts rather than relying on old per-invocation price examples.

## 8. Exercises with answers

### Exercise 1: Region for Storage processing

Your bucket is in one region and the function processes every uploaded image in another continent. What is the first design question?

**Answer:** Whether a supported Functions region near the bucket can reduce event and data access latency, while meeting user, compliance, and architecture needs.

### Exercise 2: Control an email provider burst

A function processes a burst of 10,000 events and overwhelms the email provider. Which controls might help?

**Answer:** Add a task queue with dispatch rate limits, set reasonable `maxInstances`, and make the email operation idempotent. A queue provides more direct control over pacing than unconstrained autoscaling.

### Exercise 3: Concurrency race

Why is a global variable named `currentUserId` unsafe in a concurrent function?

**Answer:** Multiple requests can run in the same instance at the same time and overwrite the variable. Keep request-specific data inside each handler invocation.

### Exercise 4: Min instances and cost

Does setting `minInstances: 2` mean two idle instances are always free?

**Answer:** No. Idle allocated resources may incur charges. Use minimum instances only when latency needs justify the ongoing cost.

### Exercise 5: Large timeout

Should you set a 60-minute timeout for a slow HTTP request to avoid dealing with its performance?

**Answer:** No. A longer timeout can keep resources allocated and does not fix inefficient or unbounded work. Break long jobs into background tasks or queues and return promptly.

## 9. Coding challenge with solution

**Challenge:** Define an HTTP health endpoint in `asia-south1` with a maximum of 3 instances. It should return JSON and not use global mutable request state.

**Solution:**

```js
const { onRequest } = require("firebase-functions/v2/https");

exports.health = onRequest(
  { region: "asia-south1", maxInstances: 3 },
  (req, res) => {
    const checkedAt = new Date().toISOString();
    return res.status(200).json({ status: "ok", checkedAt });
  },
);
```

The cap limits scaling for this endpoint; it is not authentication and does not guarantee a hard spending ceiling. Verify the selected region is supported for your function generation and project.

## Chapter checklist

- I place functions near the resources they call while considering user latency and data requirements.
- I understand memory, CPU, concurrency, min instances, and max instances.
- I keep request-specific state local to the handler.
- I use limits or queues to protect downstream services.
- I verify project, region, deployment target, logs, and costs after release.

## References

- [Deploy Cloud Functions](https://firebase.google.com/docs/functions/manage-functions)
