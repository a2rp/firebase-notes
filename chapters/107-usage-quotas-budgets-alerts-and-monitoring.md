# Chapter 107: Usage, Quotas, Budgets, Alerts, and Monitoring

## What you will learn

Firebase apps use services with different usage limits and billing models. This chapter shows how to estimate usage, recognize quotas, set budget alerts, monitor real behavior, and respond to unexpected growth. Exact limits and prices can change, so check the current values in your Google Cloud project before launch.

## 1. Quota, limit, budget, and alert

- **Quota** is an amount of a resource available in a time window, such as requests per minute.
- **Limit** is a boundary enforced by a service. Some limits can be raised; some are fixed.
- **Budget** is a spending threshold used for tracking and notifications.
- **Alert** is a message triggered by a measurement or threshold.

A budget alert does not necessarily stop a service. If an app must stop processing after a defined amount, implement an explicit application control and test its effect on users.

## 2. Find the project and service usage

Keep development, staging, and production in separate Firebase projects. This makes usage easier to understand and reduces accidental production writes during experiments.

For each service, identify:

1. the operation being counted (reads, writes, stored bytes, invocations, egress, etc.);
2. the usage window and quota;
3. the expected daily and peak traffic;
4. what the user sees when a limit is reached;
5. how you will monitor and reduce usage.

Read a service's current quota and billing page rather than assuming all Firebase products use the same model.

## 3. Estimate usage with a small example

Suppose 2,000 daily users each open a screen that reads 12 documents once. The simple estimate is:

    2,000 users × 12 document reads = 24,000 document reads per day

If each user refreshes that screen 3 times, the estimate becomes 72,000 reads per day. This estimate still ignores listeners, retries, background jobs, and repeated reads after reconnecting.

For a file upload feature, estimate both stored bytes and download traffic. One 2 MB image downloaded by 5,000 users can create roughly 10,000 MB of transfer before caching and protocol overhead.

## 4. Budgets and cost alerts

Create a budget for every billable environment. Set alert thresholds that give time to investigate, for example an early warning, a mid-month check, and a near-limit warning. Send notifications to an inbox or operations channel that is actively monitored.

Budgets help answer “Are we approaching our planned spend?” They are not a reliable emergency shutoff by themselves. Billing data can also arrive with delay. Pair budget alerts with service usage alerts and a documented response process.

## 5. Monitoring and useful signals

Monitor signals that explain user impact and cost:

- request counts and error rates;
- latency percentiles, not only averages;
- Firestore reads/writes and listener behavior;
- Storage capacity and network transfer;
- Cloud Functions/Cloud Run invocations, duration, errors, and concurrency;
- Authentication failures and abuse patterns;
- queue depth and retry counts for background jobs.

Use separate dashboards for production and non-production. Group alerts by service and severity so one incident does not create hundreds of duplicate messages.

## 6. Quota-aware application behavior

Design for temporary throttling and service errors:

- use bounded retries with exponential backoff and jitter;
- do not retry permanent validation or permission errors;
- batch work only when the product and service support it;
- paginate large reads instead of loading everything;
- cache data when freshness requirements allow it;
- use idempotency keys for operations that may be retried;
- apply rate limits to expensive user-triggered operations.

Example retry schedule: wait about 1 second, then 2 seconds, then 4 seconds, adding a small random delay and stopping after a bounded number of attempts. Do not retry forever in a client screen.

## 7. A simple alert response plan

When an alert fires:

1. confirm the project, service, time window, and whether users are affected;
2. compare usage to the normal baseline and recent deployments;
3. inspect error, latency, and operation-count metrics together;
4. stop or roll back the specific cause if safe;
5. reduce unnecessary reads, writes, or background retries;
6. record the cause, action, and follow-up prevention task.

Do not disable security checks to reduce load. Fix the source of excess or malicious traffic.

## 8. Example: investigate a Firestore read spike

Assume reads increase tenfold after a release. Check whether a listener is created on every component render, whether a list now fetches all documents, or whether reconnect logic starts duplicate listeners.

If a page needs 20 visible records, query those records with pagination and remove the listener when the view is no longer active. Confirm both the number of reads and whether updates still arrive correctly.

## 9. Exercises with answers

### Exercise 1

Does setting a monthly budget of $50 guarantee that Firebase stops at $50?

**Answer:** No. Budget notifications are tracking and alerting tools, not a guaranteed service shutoff. Add tested application controls if a hard stop is necessary.

### Exercise 2

Three thousand users each cause 8 document reads, twice daily. Estimate daily reads.

**Answer:** 3,000 × 8 × 2 = 48,000 reads per day, before retries, listeners, and other screens.

### Exercise 3

Should a client retry an invalid Firestore query forever?

**Answer:** No. A permanent invalid-query error needs a code fix. Retries are for selected transient failures and must be bounded.

### Exercise 4

Why keep staging and production in separate projects?

**Answer:** It separates data, access, usage, and billing signals and lowers the chance that experiments affect real users.

### Exercise 5

Reads rise immediately after a deployment, while traffic is steady. What should you inspect first?

**Answer:** Compare the change to the release, then inspect query volume, listener creation/cleanup, pagination, and retry behavior.

## 10. Solved coding challenge: usage response plan

**Challenge:** A dashboard reports an unexpected increase in function invocations and Firestore reads. Create a short response plan.

**Solution:**

    identify the affected project and compare the graph with the release timeline
    inspect invocation count, function errors, duration, and Firestore operation metrics
    check whether a client loop or duplicated trigger is producing repeated work
    temporarily disable the faulty feature or roll back if users and data remain safe
    add bounded retries, idempotency, and pagination where appropriate
    create an alert for sustained abnormal invocation or read rate
    verify the fix with a small test and document the incident

Do not respond by making the database public or removing authorization checks.

## Chapter checklist

- [ ] I know the current quota and billing model for each used service.
- [ ] I estimate normal and peak usage with explicit assumptions.
- [ ] Budget alerts reach someone who can respond.
- [ ] I know budgets do not automatically act as a hard cap.
- [ ] My monitoring shows errors, latency, and operation volume.
- [ ] Transient retries are bounded and permanent errors are not retried.

## References

- [Firebase pricing and usage](https://firebase.google.com/pricing)
