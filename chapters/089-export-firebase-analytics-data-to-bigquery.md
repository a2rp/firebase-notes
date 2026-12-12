# Chapter 089: Export Firebase Analytics Data to BigQuery

## What you will learn

You will learn what the Analytics export provides, how to plan the Firebase-to-BigQuery connection, how event tables are organized, how to query nested parameters, and how to avoid common cost and privacy mistakes.

## 1. Why export to BigQuery?

Firebase Analytics reports answer many common questions. BigQuery gives analysts a way to write SQL over exported event-level data, combine it with approved business datasets, and build repeatable analyses. The export is a copy for analysis; it is not the live source of truth for an order, user permission, or financial ledger.

Useful questions include:

- How many users completed each onboarding step?
- What sequence of events commonly precedes a confirmed enrollment?
- Did a new release change the number of users who encounter an error event?
- Which product categories are viewed before a purchase?

## 2. Link Firebase Analytics to BigQuery

An authorized project administrator links the Firebase project and Analytics property to BigQuery, selects a dataset location, and chooses the export options offered for the project. Dataset location matters because it generally cannot simply be edited after creation; choose it with your data-residency and organization requirements in mind.

The initial export may take time to appear. Firebase performs scheduled daily syncs, and timing can vary. Some configurations support streaming export, but availability, cost, and event completeness differ from daily export. Do not build a downstream job that assumes the daily sync completes at one exact clock time. Check current Firebase/BigQuery project settings and quotas before enabling.

Google Analytics export limits and eligibility can depend on the Analytics property type and current product configuration. Confirm current limits before planning a high-volume pipeline.

## 3. Understand the dataset and table names

Analytics export tables commonly use names like:

```text
analytics_<property_id>.events_YYYYMMDD
```

Each date suffix is a daily shard. Depending on export settings, there may also be streaming/intraday tables. Schema fields include event name, timestamps, user/app/device context, and repeated nested structures for event parameters and item data.

Before writing a large query, inspect a small sample and the exported schema. Many values are nested, so a parameter such as `course_category` is not necessarily a top-level column.

## 4. Query events and extract a parameter

The following BigQuery SQL example reads one daily table and extracts a string parameter. Replace the project, property, and date identifiers.

```sql
SELECT
  event_name,
  COUNT(*) AS event_count,
  COUNT(DISTINCT user_pseudo_id) AS users
FROM `my-project.analytics_123456789.events_20261201`
GROUP BY event_name
ORDER BY event_count DESC;
```

Extract a parameter from the repeated `event_params` array:

```sql
SELECT
  event_name,
  (SELECT value.string_value
   FROM UNNEST(event_params)
   WHERE key = 'course_category') AS course_category,
  COUNT(*) AS event_count
FROM `my-project.analytics_123456789.events_20261201`
WHERE event_name = 'course_viewed'
GROUP BY event_name, course_category
ORDER BY event_count DESC;
```

For a numeric parameter, read the appropriate numeric value field, such as `int_value` or `double_value`, and confirm how the client SDK encoded it. A scalar subquery returns null when the parameter is absent.

## 5. Query a date range without scanning everything

Wildcard tables can simplify a range query. Use `_TABLE_SUFFIX` to restrict the scanned date range:

```sql
SELECT
  event_date,
  COUNTIF(event_name = 'lesson_completed') AS lessons_completed,
  COUNT(DISTINCT IF(event_name = 'lesson_completed', user_pseudo_id, NULL)) AS learners
FROM `my-project.analytics_123456789.events_*`
WHERE _TABLE_SUFFIX BETWEEN '20261201' AND '20261207'
GROUP BY event_date
ORDER BY event_date;
```

Always add a suffix/date filter. Querying a broad wildcard can scan far more data than expected and increase cost. For production reporting, consider partitioning or materializing a curated table for frequently used results.

## 6. Data quality and identity cautions

Analytics data is event instrumentation, not a perfect transaction ledger. It may contain duplicate events, delayed uploads, missing parameters, or test traffic. Define the metric carefully and deduplicate only with a justified event identity rule. Do not use an Analytics pseudonymous ID as your application's authorization identity.

Respect consent, retention, and deletion requirements in every exported table and downstream copy. Access controls should restrict who can read raw user-level event data. Share aggregates when raw events are unnecessary.

## 7. Build a small funnel query

Example: count users who viewed a course and later completed enrollment on a given date shard.

```sql
WITH daily_events AS (
  SELECT
    user_pseudo_id,
    event_name,
    event_timestamp
  FROM `my-project.analytics_123456789.events_20261201`
  WHERE event_name IN ('course_viewed', 'enrollment_completed')
),
viewers AS (
  SELECT DISTINCT user_pseudo_id
  FROM daily_events
  WHERE event_name = 'course_viewed'
),
enrolled AS (
  SELECT DISTINCT user_pseudo_id
  FROM daily_events
  WHERE event_name = 'enrollment_completed'
)
SELECT
  (SELECT COUNT(*) FROM viewers) AS viewers,
  (SELECT COUNT(*) FROM enrolled) AS enrolled_users;
```

This simple example counts users, not necessarily users who completed enrollment after the view in that exact sequence. To answer a true ordered funnel question, compare timestamps per pseudonymous user and define the time window. State the metric clearly in reports.

## 8. Cost and performance habits

- Filter on `_TABLE_SUFFIX` or a partition column.
- Select only the columns needed; avoid `SELECT *` for large production analyses.
- Preview estimated bytes processed before running an expensive query.
- Reuse curated aggregate tables for repeated dashboards.
- Set budgets/alerts in the cloud billing environment and review query costs.
- Avoid unbounded cross joins over repeated parameters.
- Use appropriate dataset IAM roles and separate development from production data.

## 9. Common mistakes

- Expecting tables to appear immediately after linking.
- Assuming streaming and daily exports have identical availability or cost.
- Querying all wildcard tables without restricting suffixes.
- Treating nested event parameters as ordinary columns without `UNNEST`.
- Calling analytics counts exact business totals.
- Forgetting to remove or filter development traffic.
- Copying raw data to new datasets without reviewing access and retention.
- Choosing an incompatible dataset location without planning.

## 10. Exercises with answers

### Exercise 1

Why should an analyst check the dataset location before enabling export?

**Answer:** The location is an important dataset decision and may not be editable in place afterward. It should align with organizational and data-location requirements.

### Exercise 2

Why might `course_category` not be selected as a direct column from an event table?

**Answer:** Custom event parameters are stored in a repeated nested `event_params` structure; query them with `UNNEST` or a scalar subquery.

### Exercise 3

What does `_TABLE_SUFFIX BETWEEN '20261201' AND '20261207'` accomplish?

**Answer:** It limits wildcard-table scanning to the selected daily table suffixes, reducing unnecessary scan and cost.

### Exercise 4

Can BigQuery Analytics export serve as the authoritative payment ledger?

**Answer:** No. Use the confirmed transaction system for accounting; Analytics is for product measurement and can be delayed or duplicate/miss events.

### Exercise 5

Debug events appear in an export. What should the team consider?

**Answer:** Configure and verify a developer-traffic data filter or otherwise separate test traffic, and ensure test data contains no real personal information.

## 11. Solved coding challenge: daily completion report

**Challenge:** Create a daily report for unique learners who complete lessons over a one-week range.

**Solution:**

```sql
SELECT
  event_date,
  COUNT(*) AS completion_events,
  COUNT(DISTINCT user_pseudo_id) AS unique_learners
FROM `my-project.analytics_123456789.events_*`
WHERE _TABLE_SUFFIX BETWEEN '20261201' AND '20261207'
  AND event_name = 'lesson_completed'
GROUP BY event_date
ORDER BY event_date;
```

This reports events and distinct pseudonymous users for the week. It does not prove the user mastered a lesson or represent a billing metric. Confirm timezone/date semantics, filter developer traffic, and use a limited date range. For recurring use, save the query and materialize an aggregate only if needed.

## Chapter checklist

- [ ] I understand the Firebase Analytics export tables and nested parameters.
- [ ] I can write a basic date-limited query and extract an event parameter.
- [ ] I consider data location, access, retention, and deletion before sharing exports.
- [ ] I avoid broad wildcard scans and inspect estimated query cost.
- [ ] I distinguish analytics measurements from authoritative business records.

## References

- [BigQuery export for Analytics](https://firebase.google.com/docs/analytics/bigquery-export)
