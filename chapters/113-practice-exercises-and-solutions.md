# Chapter 113: Firebase Practice Exercises and Solutions

Use these exercises to review the course. Try each problem first, then compare your work with the solution. Examples use a generic web app; adapt SDK syntax to the platform and SDK version you use.

## Exercise 1: choose a database

You are building an inventory catalog. Each product has a title, price, category, and optional details. The app needs flexible queries and document-shaped records. Choose a Firebase database and explain why.

**Solution:** Cloud Firestore is a suitable default for structured documents and flexible indexed queries. Realtime Database can also fit a JSON tree with very low-latency synchronization, but the data shape and query needs should guide the choice.

## Exercise 2: estimate reads

An app has 800 daily users. Each user opens a page that reads 15 documents and returns to it twice. Estimate the daily reads from this page only.

**Solution:** 800 × 15 × 2 = 24,000 document reads per day, before listeners, refreshes, retries, and other screens.

## Exercise 3: write an ownership rule

Users may read their own profile at users/{uid}. State the access condition.

**Solution:** Allow the read only when the request is authenticated and request.auth.uid equals the uid path variable. Also test signed-out access and attempts to read a different UID.

## Exercise 4: constrain the matching query

A Firestore rule allows a user to read tasks where ownerId equals their UID. What should the client query include?

**Solution:** Include a where condition requiring ownerId to equal the current authenticated UID. Rules do not filter a broader query after retrieving documents.

## Exercise 5: protect a file upload

A user uploads an avatar. Name three checks that should be enforced beyond the visual file picker.

**Solution:** Storage Rules should verify the authenticated UID matches the object path, restrict maximum size, and allow only intended content types. A trusted processing function can inspect or transform file bytes if stronger validation is needed.

## Exercise 6: prevent duplicate function side effects

A Firestore trigger creates an email notification record, but events may be delivered more than once. What is one safe design?

**Solution:** Use a deterministic notification document ID derived from the event ID and recipient, or persist a processed-event record transactionally. The repeated invocation then reaches the same state instead of creating duplicates.

## Exercise 7: estimate file transfer

An image is 1.5 MB and is downloaded by 4,000 users. Estimate transfer, ignoring caching and protocol overhead.

**Solution:** 1.5 MB × 4,000 = 6,000 MB, or about 6 GB using decimal units.

## Exercise 8: design a deletion checklist

An account has an Auth record, Firestore profile, Storage files, and a push token. List the cleanup destinations.

**Solution:** Delete or anonymize the Auth-linked profile and all relevant Firestore records/subcollections, remove owned Storage files and generated variants, unlink/delete the push installation token, and handle any analytics exports or third-party copies tracked by the product. Make the workflow retryable and idempotent.

## Exercise 9: diagnose an index error

A compound Firestore query returns an error explaining a required composite index. Is the query necessarily invalid?

**Solution:** No. It may be a valid query that needs an index. Verify the query and data model, add the appropriate index configuration, and deploy it.

## Exercise 10: secure a deployment workflow

Should a CI workflow expose production secrets to every pull request from a fork?

**Solution:** No. Fork code is untrusted and could exfiltrate secrets. Run checks without production credentials and restrict deployment to trusted, protected workflows.

## Coding challenge 1: create a user-owned task

**Task:** Write the high-level logic for creating a task with a title up to 120 characters.

**Solution:**

    require a signed-in user
    trim the title
    reject an empty title or a title longer than 120 characters
    write title, current user's UID, false completion state, and server timestamp
    have Security Rules verify the owner UID, allowed fields, and field types

The client validation makes the interface helpful; rules enforce the boundary even for modified clients.

## Coding challenge 2: calculate a retry schedule

**Task:** A request may fail temporarily. Propose a retry policy that avoids hammering the service.

**Solution:** Retry only recognized transient errors. Use bounded exponential delays such as approximately 1, 2, and 4 seconds, add random jitter, and stop after three attempts. Do not retry permission, validation, or missing-index errors.

## Coding challenge 3: verify room access

**Task:** Alice and Ben belong to a private room; Casey does not. Write expected results for reads and message creation.

**Solution:** Alice and Ben can read the room's messages and create messages only when senderId equals their own UID. Casey and signed-out clients cannot read or write. A member cannot forge another member's senderId. Verify each allow and deny case in the Emulator Suite.

## Mini project: secure profile lifecycle

Build a profile with sign-up, private profile data, one avatar, and account deletion. Record expected states before writing code.

**Solved plan:**

1. Create a Firebase development project and enable Auth, Firestore, Storage, and emulators.
2. Sign up, verify the user state, and create users/{uid} with only needed fields.
3. Restrict profile reads/writes to that UID and validate allowed fields.
4. Upload to a UID-derived Storage path with rules for ownership, size, and type.
5. Test with two users, including signed-out and cross-account negative cases.
6. Delete Auth, profile documents, and files through a retryable cleanup process.
7. Review logs for accidental tokens or private content.

## Review questions with answers

### 1. What is the difference between Authentication and authorization?

**Answer:** Authentication identifies the user. Authorization decides what that identified user may do.

### 2. Is a Firebase web config secret?

**Answer:** It is normally public client configuration, not a private authorization credential. Secure data access with Authentication, Security Rules, App Check where appropriate, and restrictions for non-Firebase APIs.

### 3. Do budget alerts automatically stop usage?

**Answer:** No. They notify; they are not a guaranteed hard cap.

### 4. Why test denied access?

**Answer:** Deny tests show that one user's data stays private and that invalid operations remain blocked.

### 5. What should a user-facing error reveal?

**Answer:** It should explain the next safe action without exposing credentials, internal stack traces, or another user's data.

## Final self-check

- [ ] I can select a data model from product requirements.
- [ ] I can estimate reads, storage, and transfer with stated assumptions.
- [ ] I can describe ownership rules and matching queries.
- [ ] I can test successful and denied access.
- [ ] I can design retryable, idempotent background work.
- [ ] I can deploy safely without exposing production credentials.

## References

- [Firebase documentation](https://firebase.google.com/docs)
