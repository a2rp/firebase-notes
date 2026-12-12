# Chapter 109: Common Firebase Errors and Troubleshooting

## What you will learn

Firebase errors become easier to fix when you identify the failing layer instead of guessing. This chapter gives a repeatable process for client configuration, authentication, database rules, quotas, functions, and deployment failures.

## 1. Troubleshoot in a fixed order

When something fails:

1. Reproduce the issue and record the exact action.
2. Read the full error code and message; do not rely only on a toast such as “Something went wrong.”
3. Identify the product, project, environment, user, and time.
4. Check whether the failure is in configuration, authentication, authorization, data shape, network, quota, or deployment.
5. Make one change and test again.
6. Keep sensitive tokens and personal data out of logs and screenshots.

Do not immediately loosen rules or grant broad IAM roles. First learn which permission or assumption failed.

## 2. Configuration and wrong-project errors

If an app cannot initialize or writes to the wrong place, check:

- the Firebase config belongs to the intended project;
- the app ID and package/bundle ID match the registered app;
- the environment selects the right project;
- initialization runs once;
- required product setup is complete.

Keep separate development, staging, and production config. Print a safe project identifier in a development-only diagnostic screen, but never print credentials.

## 3. Authentication errors

An authentication failure can mean a user is signed out, a provider is disabled, an email is not verified, a credential is expired, or a reauthentication step is required. Check the current user state and provider configuration before retrying.

Example flow:

    if user is signed out:
        show sign-in
    else if operation requires recent authentication:
        ask user to reauthenticate
    else:
        continue with the requested operation

Do not treat every Auth error as “wrong password”; network and account-state errors are different.

## 4. Permission denied and security rules

“Permission denied” usually means the request does not satisfy deployed Security Rules or IAM permissions. Compare the exact path, operation, authentication state, and data fields with the rule conditions.

For Firestore queries, rules are not filters. A query must be constrained so every possible returned document is allowed. For example, if a rule permits only documents where ownerId equals the signed-in user's UID, the query must include that same owner constraint.

Test intended allow and deny cases in the Emulator Suite. A rule that makes the error disappear by allowing everyone is a security defect.

## 5. Missing index and invalid query

A composite query can require an index. Use the exact index details indicated by the error, verify that the query is necessary, then add and deploy the index configuration. Do not repeatedly issue an unbounded query while debugging.

Check that ordering fields exist on expected documents and that cursor values have the same types as the ordered fields.

## 6. Network, retry, and quota errors

Distinguish temporary connectivity or throttling errors from permanent validation or permission errors. Retry only transient failures with bounded exponential backoff and jitter. Stop after a small maximum and show a useful message.

An offline client should present cached/stale data honestly and queue safe user actions only when your product handles conflict and duplicate submission.

## 7. Cloud Functions and deployment errors

For a failed function:

- inspect structured logs and the function's region;
- confirm the trigger is configured and the event matches;
- check required APIs, runtime settings, and service identity permissions;
- verify that the handler returns or settles its asynchronous work;
- check timeout, memory, concurrency, and downstream service health.

For deployment errors, confirm the active project, CLI identity, API enablement, billing requirements, and least-privilege IAM. Do not copy secrets from CI logs into chat.

## 8. Logging that helps without leaking data

Log a request or operation ID, service name, safe error code, duration, and outcome. Avoid logging passwords, ID tokens, raw user documents, private files, or full payment details. Prefer structured logs so a spike can be filtered by service and error class.

## 9. Exercises with answers

### Exercise 1

A Firestore query fails with permission denied. Should you change the rule to allow all reads?

**Answer:** No. Check the signed-in user, document path, rule condition, and query constraints. Then test the intended access and denial cases.

### Exercise 2

The app writes to the development project when you expect production. What should you inspect first?

**Answer:** The selected Firebase config, environment/project mapping, app registration, and active deployment target.

### Exercise 3

Should an app retry a missing-index error every second?

**Answer:** No. It is a configuration/query issue, not a transient network failure. Create the required index or change the query.

### Exercise 4

What information is useful to log for a failed request?

**Answer:** A safe request ID, error code, service, duration, and outcome. Do not log secrets or unnecessary user content.

### Exercise 5

Why can adding a Firestore filter fix a query under owner-based rules?

**Answer:** Rules are not filters. The query must prove that every document it could return satisfies the rule, such as ownerId matching the authenticated UID.

## 10. Solved challenge: diagnose a denied list screen

**Challenge:** A signed-in user sees “permission denied” when opening their task list.

**Solution:**

    confirm the current UID and the exact Firestore project and collection path
    inspect the deployed rule and verify it checks the intended owner field
    inspect the query and include the matching owner filter
    test an owned task and another user's task in the emulator
    verify the owned query succeeds and the other user's data remains denied
    deploy reviewed rules and record the rule version

## Chapter checklist

- [ ] I preserve the full error code and reproduce the failing action.
- [ ] I check project, user, path, query, and environment before changing rules.
- [ ] I distinguish transient failures from permanent errors.
- [ ] I test authorization and denial in an emulator.
- [ ] Logs contain enough context to debug without exposing secrets or private content.

## References

- [Firebase support and troubleshooting](https://firebase.google.com/support)
