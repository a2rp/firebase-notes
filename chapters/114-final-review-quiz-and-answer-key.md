# Chapter 114: Final Review Quiz and Answer Key

Answer the questions before opening the key. Each answer includes a short reason so you can review the concept, not only memorize a choice.

## Part A: multiple choice

### Question 1

What does Firebase Authentication primarily provide?

A. Database indexes  
B. User identity and sign-in state  
C. Hosting rewrites  
D. File compression

### Question 2

What is the main purpose of Firestore Security Rules?

A. Make every client request faster  
B. Enforce client data access conditions  
C. Encrypt a user's device  
D. Create database indexes

### Question 3

Which statement about a Firestore rule is correct?

A. Rules filter unauthorized documents out of broad queries.  
B. Rules authorize requests; queries must be constrained so their possible results are allowed.  
C. Rules only run in the browser.  
D. Rules apply to Cloud Storage automatically.

### Question 4

Where should an Admin SDK service-account private key be used?

A. Public website JavaScript  
B. Mobile app resources  
C. A trusted server environment with protected credentials  
D. A Firestore document

### Question 5

What should an event-driven function assume about event delivery?

A. Each event runs exactly once.  
B. Events may be delivered more than once.  
C. Events always run in order.  
D. The function cannot fail.

### Question 6

What makes a function idempotent?

A. It uses a faster runtime.  
B. Repeating the same operation produces the same intended final state.  
C. It never writes data.  
D. It has no logs.

### Question 7

What is the safest initial approach for testing Firestore rules?

A. Disable all rules temporarily in production.  
B. Test allow and deny cases in the Emulator Suite.  
C. Use only a signed-in admin account.  
D. Skip tests if the UI hides buttons.

### Question 8

What does a Firebase budget alert guarantee?

A. Service usage stops at the budget.  
B. The project is automatically deleted.  
C. A notification can be sent when measured spend crosses a threshold.  
D. No unexpected charges can occur.

### Question 9

What is a Firebase Hosting preview channel useful for?

A. Reviewing a temporary deployed web version  
B. Storing service-account keys  
C. Replacing Authentication  
D. Running Firestore Rules

### Question 10

Why is App Check not a replacement for Security Rules?

A. App Check is only for mobile.  
B. App Check helps attest app requests; rules still authorize access to data.  
C. Rules work only with App Check disabled.  
D. App Check encrypts all data.

### Question 11

Which value is usually suitable for assigning a record's owner?

A. The UID of the currently authenticated user, verified by rules  
B. An arbitrary UID entered in a form  
C. The user's display name  
D. The device model

### Question 12

What should a client do with a missing-index error?

A. Retry forever  
B. Disable authorization  
C. Verify the query and configure/deploy the required index  
D. Make the collection public

## Part B: short answer

### Question 13

State one difference between Authentication and authorization.

### Question 14

Name four areas to include in an account-deletion workflow.

### Question 15

Why should a client unsubscribe from a Firestore listener on sign-out?

### Question 16

What is the difference between a Hosting preview channel and a staging Firebase project?

### Question 17

Give one safe retry policy for temporary service failures.

### Question 18

Why should a Storage upload path be derived from the signed-in UID?

### Question 19

What should be logged to debug a failed request without exposing private data?

### Question 20

Describe one useful negative security test for a private task collection.

## Answer key

1. **B.** Authentication identifies the user and maintains sign-in state.
2. **B.** Rules enforce allowed data operations at the Firebase service boundary.
3. **B.** A query must be safe for every possible result; rules do not act as a post-query filter.
4. **C.** Admin credentials belong only in a trusted and protected server environment.
5. **B.** Event-driven delivery can result in repeated invocations.
6. **B.** Repetition should not create duplicate or harmful effects.
7. **B.** Emulator tests let you verify both intended access and denial before release.
8. **C.** A budget alert notifies; it is not a guaranteed shutoff.
9. **A.** Reviewers can inspect a deployed preview separate from the live Hosting channel.
10. **B.** App Check helps verify requests come from an expected app; authorization still belongs to Auth, rules, and backend checks.
11. **A.** The authenticated UID is stable and can be independently checked by rules.
12. **C.** Confirm the query is correct, then add and deploy its required index.
13. **Authentication identifies who is making a request; authorization decides what that identity may access or change.**
14. **Possible answer:** Auth-linked records, database documents/subcollections, Storage objects, push tokens, Analytics deletion requests, exports, backups, logs, and external copies. The exact list depends on the app's data map.
15. **To stop unnecessary reads and prevent the next signed-in user from seeing stale data from the previous account.**
16. **A preview channel is a temporary Hosting release/URL; a staging project is a separate Firebase project with its own backend resources and data.**
17. **Retry only transient failures with bounded exponential backoff and jitter, such as about 1, 2, and 4 seconds, then stop.**
18. **It prevents the client from choosing another user's path, and rules can compare the path UID with the authenticated UID.**
19. **A safe request ID, service, error code, duration, and outcome; avoid tokens, passwords, and unnecessary user content.**
20. **Sign in as Alice and attempt to read, update, or delete Ben's task; each operation must be denied.**

## Scoring guide

- **18–20 correct:** Strong understanding; revisit only topics you missed.
- **14–17 correct:** Good foundation; practice the missed concepts in emulators.
- **10–13 correct:** Review rules, ownership, deployment secrets, and retries.
- **Below 10:** Revisit earlier chapters in order and run the solved projects yourself.

The score is a study aid, not proof that an application is production-ready. Security and deployment decisions still need project-specific tests and review.

## Final practical challenge with solution

### Challenge

You are releasing a private note-taking app with Auth, Firestore, Storage attachments, a Cloud Function that creates an activity record, and GitHub Actions deployment. List the minimum checks before production.

### Solution

    verify separate development and production projects
    test signed-out, owner, and other-user reads and writes in emulators
    validate note fields and attachment path, size, and type
    verify private data and attachments are not public
    make the function idempotent and prevent trigger loops
    ensure account deletion covers notes, files, and derived activity records
    run tests in CI without exposing production secrets to fork pull requests
    require review before deploying with a least-privilege identity
    run production smoke checks and monitor errors and usage
    keep a tested rollback plan for code, rules, and data migrations

## Completion checklist

- [ ] I can explain why each answer is correct.
- [ ] I know which topics need more practice.
- [ ] I can test both allowed and denied behavior.
- [ ] I can describe a safe deployment and recovery path.

## References

- [Firebase documentation](https://firebase.google.com/docs)
