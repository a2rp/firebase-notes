# Chapter 091: Performance Monitoring Traces and Network Metrics

## What you will learn

Firebase Performance Monitoring helps reveal slow startup, code paths, and network requests. This chapter introduces traces and metrics, explains automatic and custom monitoring, and shows how to decide what to measure.

## 1. Trace and metric basics

A **trace** measures a process over a period of time. It has a start, a stop, and associated measurements. A **metric** is a value recorded for that trace, such as elapsed time, number of retries, or bytes processed.

Examples:

- App-start trace: how long startup takes.
- Network trace: request/response duration and payload sizes.
- Custom code trace: time to load a product list from local cache.
- Custom metric: how many items were rendered during the trace.

The goal is to understand user-visible performance, not to instrument every function.

## 2. Automatic network request traces

Performance Monitoring automatically captures many HTTP/S requests on supported platforms. Network traces can include response time, request and response sizes, and success rate. Similar URLs are grouped into patterns to make trends easier to read. URL query parameters are generally not included in the displayed aggregation patterns.

Use these traces to ask:

- Did the endpoint become slower after a release?
- Are large payloads increasing load time?
- Are failures concentrated on one app version or region?
- Does a specific API pattern have a low success rate?

Do not put secrets or personal identifiers in URLs. Even if query parameters are omitted from aggregation, they may be exposed through other logging layers.

## 3. Add a custom code trace on Android

For a code path that needs more visibility, create a named trace around the work. The exact API and availability depend on platform and SDK version.

```kotlin
val trace = Firebase.performance.newTrace("catalog_load")
trace.start()

try {
    val products = repository.loadProducts()
    trace.putMetric("product_count", products.size.toLong())
    render(products)
} catch (error: Exception) {
    trace.putAttribute("result", "error")
    throw error
} finally {
    trace.stop()
}
```

Use a stable trace name. Avoid putting user IDs, product names, or arbitrary search text in trace names or attributes. The `finally` block ensures the trace stops on both success and failure.

## 4. Measure a custom network request when needed

Most requests may already be captured. Add manual network instrumentation when a networking library or request path is not automatically observed. A custom HTTP trace can record timing and status information.

Pseudo-code:

```text
metric = createHttpMetric(request.url, request.method)
metric.start()
try:
    response = execute(request)
    metric.responseCode = response.status
    metric.responsePayloadSize = response.bytesReceived
finally:
    metric.stop()
```

Use the platform's supported Performance Monitoring API; custom network trace support differs by platform. Do not manually instrument an automatically captured request unless you have confirmed that doing so will not double-count it.

## 5. Custom attributes and metrics

Attributes help split performance by a small set of useful dimensions, such as `screen=search` or `cache=hit`. Metrics are numeric values, such as retry count. Keep both low-cardinality and non-sensitive. A random value or user identifier creates too many groups and can reveal personal activity.

Good:

```text
trace: product_details_load
attribute: source = cache | network
metric: item_count = 1
```

Avoid:

```text
trace: load_product_938271
attribute: email = person@example.invalid
```

## 6. Read performance results

Look at percentiles and trends rather than one slow request. Break results down by app version, device, OS, country, or other supported aggregate attributes. Averages can hide a slow tail: if most requests are quick but a smaller group is very slow, the median alone may look healthy.

Compare a known healthy release with the new release. Form a hypothesis, such as “the new image size increased response bytes,” then inspect matching traces and test a fix.

## 7. Performance alerting

Create alerts for important metrics such as app startup or a critical API pattern. Set thresholds based on user impact and normal variation. Alerts should identify a meaningful regression and route to an owner. Too many noisy alerts train the team to ignore them.

## 8. Common mistakes

- Measuring every method and generating an unreadable dashboard.
- Forgetting to stop a custom trace on error paths.
- Using changing user/item IDs as trace names or attributes.
- Treating a sample as a complete census of every request.
- Assuming custom network instrumentation works identically on every platform.
- Double-instrumenting an automatically captured request.
- Optimizing a metric that does not affect user experience.
- Comparing app versions with different trace definitions as if they were identical.

## 9. Exercises with answers

### Exercise 1

What does a trace measure?

**Answer:** A process over a time interval, from a start point to a stop point, with duration and related metrics.

### Exercise 2

Why use `finally` when stopping a custom trace?

**Answer:** It ensures the trace stops whether the work succeeds or throws an exception, so it does not remain unfinished.

### Exercise 3

Should a trace attribute include the user's email to investigate slow loading?

**Answer:** No. Use safe, low-cardinality attributes such as app version, cache/network source, or a screen category.

### Exercise 4

An average latency is good, but some users report severe delays. What should you inspect?

**Answer:** Percentiles and breakdowns by device, app version, OS, network endpoint, and geography where available; the slow tail may be hidden by the mean.

### Exercise 5

When should you manually instrument a network request?

**Answer:** When the request is important and not captured automatically, such as with a supported custom networking library/path. Confirm platform support and avoid duplicate instrumentation.

## 10. Solved coding challenge: trace a catalog load

**Challenge:** Measure how long a catalog load takes, record source and item count, and ensure the trace stops on failure.

**Solution outline:**

```text
trace = start("catalog_load")
try:
    result = repository.loadCatalog()
    trace.attribute("source", result.source)  // cache or network
    trace.metric("item_count", result.items.length)
    render(result.items)
catch error:
    trace.attribute("result", "error")
    rethrow error
finally:
    trace.stop()
```

Use a fixed trace name and bounded attribute values. Test success, empty result, and failure paths. Compare the trace across releases before deciding whether caching or payload changes improved the experience.

## Chapter checklist

- [ ] I can explain traces, metrics, and attributes.
- [ ] I know which network metrics are automatically collected on my platform.
- [ ] I instrument only meaningful user-facing work and always stop traces.
- [ ] I keep trace names and attributes stable, low-cardinality, and non-sensitive.
- [ ] I use percentiles, breakdowns, and trends to investigate regressions.

## References

- [Firebase Performance Monitoring](https://firebase.google.com/docs/perf-mon)
