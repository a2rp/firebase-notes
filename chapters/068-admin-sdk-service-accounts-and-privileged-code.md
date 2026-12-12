# Chapter 068: Admin SDK, Service Accounts, and Privileged Code

Firebase client SDKs run on a user's phone or browser. Users can inspect and modify that environment. The Firebase Admin SDK is for trusted server code: Cloud Functions, Cloud Run, or another protected backend. It can perform administrative operations that ordinary client code cannot.

That power requires care. Admin SDK calls bypass Firebase Security Rules. Your backend must enforce authorization itself, and its runtime identity must have only the IAM permissions it needs.

## 1. Client SDK and Admin SDK are different

| Firebase client SDK | Firebase Admin SDK |
| --- | --- |
| Used in web and mobile apps | Used in trusted server environments |
| User requests are governed by Security Rules | Uses server credentials and IAM permissions |
| Runs in an environment the user controls | Runs in an environment controlled by your service |
| Suitable for normal user reads/writes | Suitable for privileged server tasks |

Never bundle a service account private key into a website, mobile app, desktop client, or public repository. A service key can grant powerful access to project data.

## 2. Initialize Admin SDK in Cloud Functions

In Google-managed environments such as Cloud Functions, Application Default Credentials are provided by the runtime. A service account JSON file is not needed in deployed function code.

```js
const { initializeApp } = require("firebase-admin/app");
const { getFirestore } = require("firebase-admin/firestore");
const { getAuth } = require("firebase-admin/auth");

initializeApp();

const db = getFirestore();
const adminAuth = getAuth();
```

Initialize once at module scope and reuse service instances. Avoid initializing a new Admin app on every request. If you need a specific project or other service options, configure it intentionally and test against the correct environment.

## 3. Use the Admin SDK only after authorization

Because server SDK calls bypass Firestore and Storage Security Rules, a callable or HTTP handler must make its own decision. For example:

```js
const { onCall, HttpsError } = require("firebase-functions/v2/https");
const { getFirestore } = require("firebase-admin/firestore");

const db = getFirestore();

exports.updateOwnDisplayName = onCall(async (request) => {
  if (!request.auth) {
    throw new HttpsError("unauthenticated", "Sign in first.");
  }

  const displayName = request.data?.displayName;
  if (typeof displayName !== "string" || displayName.trim().length > 60) {
    throw new HttpsError("invalid-argument", "Display name must be at most 60 characters.");
  }

  const profileRef = db.doc(`profiles/${request.auth.uid}`);
  await profileRef.set({ displayName: displayName.trim() }, { merge: true });
  return { updated: true };
});
```

The user ID comes from the verified callable context, not a client-supplied UID. If a backend performs a cross-user or admin operation, check a trusted role or server-side permission record before using privileged APIs.

For a plain HTTP function, verify a Firebase ID token with the Admin Auth SDK before trusting it:

```js
const header = req.get("authorization") ?? "";
const match = header.match(/^Bearer (.+)$/);
if (!match) return res.status(401).send("Sign in required.");

const decoded = await getAuth().verifyIdToken(match[1]);
const uid = decoded.uid;
```

Token verification establishes the identity represented by that token. Your code still decides whether the UID may perform the requested operation.

## 4. Service accounts and IAM

A service account is an identity used by software. Its permissions come from Google Cloud IAM roles and product-specific policies. Cloud Functions 1st gen and 2nd gen use different default service-account identities, so migrations may expose permission differences.

Prefer the runtime's attached identity and Application Default Credentials in Google-managed hosting. Grant a narrow role to that runtime identity. For example, a function that only reads and writes a specific Firestore workflow should not automatically receive project Owner permissions.

Keep separate identities for different workloads when practical. If one function only sends notifications, it should not inherit broad permission to delete Storage objects. Review both who can deploy code and what the deployed code can access.

## 5. Local development credentials

For local server development, use an approved Application Default Credentials setup or a dedicated development service account with limited permissions. Avoid pointing local tests at production data. Prefer Firebase emulators and demo project IDs for routine tests.

If you must use a downloaded JSON key outside a Google-managed environment:

- Create a dedicated least-privilege service account.
- Store the key in a secure secret store, not in the repository.
- Restrict file access and rotate or revoke keys when no longer needed.
- Exclude the file from Git and confirm it has not entered history.
- Never reuse a production administrator key for local practice.

Service account key files are long-lived credentials; treat any accidental exposure as a compromise. Revoke the key and inspect its access rather than only deleting the file.

## 6. Admin Auth common operations

The Admin Auth SDK can create, retrieve, update, and delete user records and verify ID tokens. These are privileged actions. Do not expose a callable that accepts any `uid` and deletes that account without checking a trusted admin role.

Custom claims can represent coarse access roles, but assign them only from trusted server code. A user must refresh their ID token to receive updated claims. Do not use a client profile field such as `isAdmin: true` as the authoritative admin signal.

## 7. Test privileged code safely

Test both the authorization decision and the Admin SDK side effect. The Firestore emulator can help validate data flows, but IAM behavior in an emulator may not perfectly match production. A staging project with restricted data is useful for verifying runtime identity and API permissions.

Useful tests include:

- Signed-out caller cannot invoke a protected operation.
- Ordinary signed-in user cannot perform an administrator action.
- User can update only their own profile.
- Malformed input does not reach the Admin SDK write.
- An unexpected Admin SDK failure returns a safe client error and logs diagnostic context.

## 8. Exercises with answers

### Exercise 1: Where should Admin SDK run?

Should you initialize the Admin SDK in a React component or inside trusted backend code?

**Answer:** Inside trusted backend code. Browser code can be inspected and altered by users.

### Exercise 2: Does Admin SDK follow Firestore Rules?

If an Admin SDK function writes a document, will Firestore Security Rules authorize or reject that server write?

**Answer:** No. Admin SDK operations bypass Firebase Security Rules and are governed by server credentials and IAM. The function must check its own authorization logic.

### Exercise 3: Trust a supplied UID?

A callable receives `{ uid: "victim-uid" }` from a client. Should the function use that value as the caller's identity?

**Answer:** No. Use `request.auth.uid`. Then apply any additional authorization needed for the requested operation.

### Exercise 4: Store a key in GitHub Actions source?

Can a service account private key be added directly to a workflow YAML file?

**Answer:** No. Keep credentials in an appropriate secret store, use a safer workload identity where available, and scope permissions narrowly.

### Exercise 5: Is a verified ID token an admin permission?

Does successful ID token verification prove that the caller is an administrator?

**Answer:** No. It proves the identity encoded in the token. The backend must check a trusted role or policy before admin-only work.

## 8. Coding challenge with solution

**Challenge:** Create a callable function that requires a signed-in user and writes a `lastSeenAt` server timestamp to that user's profile document. The client must not choose the profile path.

**Solution:**

```js
const { initializeApp } = require("firebase-admin/app");
const { getFirestore, FieldValue } = require("firebase-admin/firestore");
const { onCall, HttpsError } = require("firebase-functions/v2/https");

initializeApp();
const db = getFirestore();

exports.recordLastSeen = onCall(async (request) => {
  if (!request.auth) {
    throw new HttpsError("unauthenticated", "Sign in first.");
  }

  await db.doc(`profiles/${request.auth.uid}`).set({
    lastSeenAt: FieldValue.serverTimestamp(),
  }, { merge: true });

  return { recorded: true };
});
```

The function derives the target path from verified auth context and uses a server timestamp. In production, consider whether each app-open event needs a write; excessive writes add cost and may not be necessary.

## Chapter checklist

- I keep Admin SDK code and service credentials on trusted servers.
- I know Admin SDK writes bypass client Security Rules.
- I use the verified UID and separately authorize privileged actions.
- I prefer Application Default Credentials and least-privilege runtime identities.
- I rotate exposed keys and avoid using production credentials for local practice.

## References

- [Firebase Admin SDK setup](https://firebase.google.com/docs/admin/setup)
