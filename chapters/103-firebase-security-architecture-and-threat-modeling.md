# Chapter 103: Firebase Security Architecture and Threat Modeling

## What you will learn

This chapter helps you reason about a Firebase app as a set of security boundaries. You will identify assets, entry points, threats, and controls, then turn the analysis into tests and monitoring.

## 1. Start with assets and trust boundaries

List what must be protected: user accounts, Firestore/Realtime Database/Storage records, server credentials, paid features, private user content, availability, and business integrity.

Mark trust boundaries: the browser/mobile client, Firebase SDKs, Security Rules, callable functions, third-party services, CI systems, and administrators. A client is controlled by the user; assume its code and requests can be changed.

## 2. Use layered controls

| Layer | Security role |
| --- | --- |
| Authentication | Establish the caller's identity |
| Security Rules | Authorize direct client data access |
| Backend authorization | Protect privileged server operations |
| App Check | Help distinguish authorized app environments |
| IAM | Restrict administrative/server access to cloud resources |
| Validation and quotas | Limit malformed requests and abuse |
| Logging and alerts | Detect unexpected activity |

No single layer replaces the others. Admin SDKs bypass Firebase Security Rules, so server code must enforce authorization itself.

## 3. Threat-model a feature

1. Describe the data flow and draw who talks to whom.
2. Identify assets and what an attacker might gain.
3. List entry points and trust boundaries.
4. Ask what can go wrong: spoofing, tampering, data disclosure, denial of service, privilege escalation, or repudiation.
5. Add a control for each important threat.
6. Write a test or alert that proves the control works.

Example: profile photo upload.

```text
Threat: caller uploads oversized or executable content
Control: rules restrict path/owner and validate constraints;
         backend verifies actual file bytes and dimensions
Tests: wrong owner, large file, wrong content, valid image
```

Do not rely only on a filename extension or client-provided MIME type.

## 4. Example: private notes

Data path: users/{uid}/notes/{noteId}.

Threats include another user guessing a note ID, a client changing the owner field, signed-out writes, private note bodies leaking through logs, or a stolen service credential reading the database.

Controls: rules compare authenticated UID with the path UID; clients cannot change owner identity; test owner/non-owner/signed-out behavior in the emulator; avoid logging note bodies; protect IAM credentials with least privilege.

## 5. Security tests are executable design

For every protected operation, test the expected allowed request, signed-out request, different authenticated user, malformed fields, attempts to alter owner/role fields, and boundary values/oversized input.

Use the Local Emulator Suite and the rules unit-testing library. Ensure the emulator actually loads the intended rules file; a missing configuration can make tests misleading. Keep production data out of tests.

## 6. Operational threats

Security also includes deployment and administration mistakes: accidental public rules, secrets in Git/build logs, broad IAM roles granted to CI, unreviewed production changes, missing budget alerts, logs containing personal data, and stale admin accounts.

Use environment separation, code review, least privilege, secret scanning, MFA for privileged accounts, and a documented credential-rotation process.

## 7. Abuse and denial-of-service

Authenticated endpoints can still be abused. Add request size limits, per-user quotas, rate limits, idempotency for retryable operations, and monitoring. App Check helps with app legitimacy but does not guarantee good behavior from a valid client.

For expensive tasks such as image processing or model generation, use a server-controlled queue or quota rather than allowing unbounded client calls.

## 8. Common mistakes

- Treating a hidden button as authorization.
- Using App Check instead of Security Rules.
- Assuming Admin SDK calls are checked by client rules.
- Trusting user IDs, roles, MIME types, or prices from a client.
- Testing only the successful owner case.
- Logging private document contents while debugging.
- Using broad IAM roles for convenience.
- Forgetting cost abuse and availability threats.

## 9. Exercises with answers

### Exercise 1

An app hides the admin screen for regular users. Is the admin action protected?

**Answer:** Not necessarily. The server and database rules must authorize the action; a modified client can call APIs directly.

### Exercise 2

Does an Admin SDK Cloud Function use Firestore Security Rules?

**Answer:** No. Admin SDK access bypasses Security Rules. The function must verify identity and enforce authorization in server code.

### Exercise 3

What should a profile upload test include besides a valid image?

**Answer:** Unauthorized owner, oversized file, misleading MIME/extension, invalid image bytes, and boundary dimensions.

### Exercise 4

Can App Check stop every abusive request from a real installed app?

**Answer:** No. Add authentication, authorization, rate limits, quotas, validation, and monitoring.

### Exercise 5

Why keep note text out of diagnostic logs?

**Answer:** Logs are another data store with their own access and retention. Private content may be exposed to more staff or systems than necessary.

## 10. Solved coding challenge: threat-model a comment feature

**Challenge:** Users can create comments on a public article; only authors may edit or delete their own comments.

```text
Assets: comment content, author identity, article availability
Threats: spoof author, edit another comment, spam, oversized content, script injection
Controls:
  derive author UID from authenticated context
  rules bind ownerUid to auth.uid on create
  update/delete require existing ownerUid == auth.uid
  validate text length and required fields
  render text safely; never trust user HTML
  rate-limit creation and monitor abuse
Tests: owner/non-owner/signed-out, altered ownerUid, blank/oversized content
```

If a moderation function uses Admin SDK, it must validate the caller's role itself. Add a deletion/reporting process and avoid storing unnecessary personal data.

## Chapter checklist

- [ ] I can identify assets, entry points, trust boundaries, and abuse cases.
- [ ] I separate authentication, authorization, App Check, IAM, and rate limiting.
- [ ] I test allowed and denied cases in emulators.
- [ ] I keep credentials and user content out of logs and source control.
- [ ] I include operational and cost-abuse threats in feature reviews.

## References

- [Firebase security checklist](https://firebase.google.com/support/guides/security-checklist)
