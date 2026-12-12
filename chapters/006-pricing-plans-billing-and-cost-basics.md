# Chapter 006: Pricing Plans, Billing, and Cost Basics

Firebase costs depend on the product, the project's plan, where users and data are located, and how much the app is used. A small experiment and a growing production app can have very different costs. Learn to estimate usage and monitor it instead of relying on a remembered price or assuming that a project will remain free.

## Learning goals

After this chapter, you can:

- Explain the difference between a pricing plan and a usage charge.
- Identify common usage dimensions that can affect cost.
- Estimate a simple workload before launch.
- Set a budget alert and understand its limitations.
- Reduce avoidable usage without weakening security.

## Plans and usage

Firebase currently describes a no-cost **Spark** plan and a pay-as-you-go **Blaze** plan. The plans have different product availability, quotas, and usage behavior. Some services include no-cost usage up to a limit; additional usage or particular services may require a linked Cloud Billing account and may incur charges. Plan details and prices can change, so check the current product pricing and quotas before making a release decision.

The word “free” needs context. Ask:

- Is the product available on this plan?
- Which operations have a no-cost quota?
- What happens after a quota is reached: does the service stop, reject requests, or continue with charges?
- Are quotas daily, monthly, per project, per database, or per region?
- Is there an additional Google Cloud charge for a related resource or network transfer?

## What can create usage?

Different products count usage differently. Examples include:

- Database reads, writes, deletes, stored data, or network transfer.
- File storage, downloads, and outgoing data transfer.
- Function invocations, execution time, memory, and network use.
- Phone sign-in messages or other identity-related usage.
- Hosting requests, storage, and bandwidth.
- Test device minutes or other testing resources.

The exact metric and charging rules are product-specific. A design that creates one database read per screen refresh can cost more and feel slower than a design that retrieves only necessary records.

## Estimate with a small model

For a rough estimate, write a workload assumption before opening a calculator. Example for a task app:

```text
Active users per day: 500
Task list opens per user per day: 4
Average documents read per open: 12
Estimated daily document reads: 500 × 4 × 12 = 24,000
```

This is only a first estimate. It may exclude retries, real-time listeners, background refreshes, admin activity, indexes, and unusual traffic. Measure a prototype and compare its real usage with the assumptions. Also estimate storage and data transfer separately.

## Budget alerts are not automatically a stop switch

An alerts-only budget can notify you when spending crosses selected thresholds. It does not necessarily pause services or cap the bill. Some Firebase services offer service-specific spend-control mechanisms, but availability and behavior vary. Verify what a particular control actually does before depending on it.

Use several layers:

1. Review plan, product pricing, and quotas before launch.
2. Create billing budgets and notification thresholds.
3. Monitor product usage and application traffic.
4. Add product-appropriate limits and abuse protection.
5. Write an incident plan for unexpected usage.

Alerts help people notice. They do not replace service design or monitoring.

## Cost control without breaking the app

Useful improvements include:

- Read only the records needed for the current screen.
- Paginate long lists instead of loading everything at once.
- Avoid attaching duplicate listeners or leaving unused listeners active.
- Compress and resize images before upload when appropriate.
- Cache suitable content and avoid repeated downloads.
- Use indexes and query patterns designed for the product's data model.
- Set reasonable file-size and request limits.
- Prevent anonymous abuse with appropriate authentication, App Check, server validation, or rate controls.

Never make data public or remove authorization just to reduce costs. Security and cost controls solve different problems.

## Example: image-heavy app

A photo journal stores an original high-resolution image every time a user uploads. Users open the timeline repeatedly, and the app downloads every original image.

Potential improvements:

1. Store a display-sized derivative for timeline thumbnails and retrieve the original only on demand.
2. Paginate the timeline.
3. Avoid re-downloading unchanged images when caching is suitable.
4. Apply Storage rules to restrict who can upload and download.
5. Monitor storage growth and outgoing transfer.

The chosen implementation should preserve image quality where required and should not trust a client-supplied file type without validation.

## Exercise 1: identify the cost driver

Name a likely usage dimension for each operation.

1. A function runs repeatedly for each incoming request.
2. A user uploads a 20 MB video.
3. A screen reads a large collection every time it opens.

### Answers

1. Function invocations and potentially execution time, memory, and network usage.
2. Stored data and transfer, plus any product-specific processing.
3. Database reads and possibly transferred data; the repeated pattern may also create latency.

## Exercise 2: alert or cap?

A team creates a monthly alerts-only budget at a chosen amount. Does that guarantee the service stops when the budget is reached?

### Answer

No. An alerts-only budget sends notifications; it does not itself stop service usage. Check whether a separate spend-control mechanism exists for the particular product and configure monitoring and operational actions.

## Coding challenge: estimate a workload

A news app has 200 daily users. Each opens a page 3 times per day. Each open loads 8 database documents. Calculate the first-pass daily read estimate, then suggest two improvements if actual usage is much higher.

### Solution

```text
200 users × 3 opens × 8 documents = 4,800 document reads per day
```

If measured usage is much higher, inspect retries, extra listeners, background refreshes, and additional documents per page. Then consider pagination, reading fewer fields or documents where the product permits, and caching appropriate data. Re-measure after changes; this estimate is not a billing quote.

## Quick review

- Plan names, quotas, product availability, and prices can change; verify them before launch.
- Different products measure different kinds of usage.
- Budgets and alerts improve visibility but may not stop usage.
- Estimate workload, measure real behavior, and monitor product dashboards.
- Reduce unnecessary operations while preserving access control.

## Check your understanding

1. Is a monthly cost estimate exact? **No.** It depends on actual traffic, product rules, region, and other usage.
2. What is the first step in estimating database reads? **Write down users, opens per user, and average reads per open, then measure a prototype.**
3. Should an app remove security checks to reduce cost? **No.** Optimize usage while keeping appropriate protection in place.

## References

- [Firebase pricing plans](https://firebase.google.com/pricing)
