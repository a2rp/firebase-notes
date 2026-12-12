# Chapter 110: Guided Project — Build a Secure Firebase Web App

## Project goal

Build a small private task board. A user can sign in, create tasks, list only their own tasks, update a title, and delete a task. The project applies Auth, Firestore, Security Rules, local testing, and Hosting deployment as one connected workflow.

## 1. Plan the data model

Use a top-level collection named tasks. Each document contains:

    title: string
    ownerId: string
    done: boolean
    createdAt: server timestamp

Example document:

    title: "Read the Firebase rules chapter"
    ownerId: "uid_abc123"
    done: false
    createdAt: server timestamp

The ownerId is assigned from the authenticated user in trusted application code. Never accept an arbitrary ownerId from a form.

## 2. Create and configure the app

Create a Firebase project and register a web app. Add the Firebase SDK using the package manager and initialize it with that project's web configuration. Enable an authentication provider, such as email/password, and create a Firestore database in the intended region.

Use separate projects for development and production. Keep configuration selection explicit so local tests cannot accidentally write into production.

## 3. Implement the user flow

The screen should have:

- sign-in and sign-out controls;
- a task title input with validation;
- a list of the signed-in user's tasks;
- a checkbox or button to mark a task done;
- a delete action with a clear confirmation if deletion is difficult to undo.

Before every write, confirm that the user is signed in. Use the Auth SDK's current UID for ownerId. Use a server timestamp rather than trusting the browser clock.

Illustrative create operation:

    const user = auth.currentUser;
    if (!user) throw new Error("Sign in first");
    const cleanTitle = title.trim();
    if (cleanTitle.length < 1 || cleanTitle.length > 120) {
      throw new Error("Title must contain 1 to 120 characters");
    }
    await addDoc(collection(db, "tasks"), {
      title: cleanTitle,
      ownerId: user.uid,
      done: false,
      createdAt: serverTimestamp()
    });

This is a teaching example: adapt imports and error handling to the SDK version and framework used by your app.

## 4. Query only the signed-in user's records

The list query should constrain ownerId to the current UID. This improves data access efficiency and proves the query can return only records the rule allows.

    const user = auth.currentUser;
    if (!user) return [];
    const q = query(
      collection(db, "tasks"),
      where("ownerId", "==", user.uid),
      orderBy("createdAt", "desc")
    );

An orderBy query may require a composite index. Deploy the index shown by the error after confirming the query is intended.

## 5. Add Firestore Security Rules

A starting rule for this model can enforce authentication, ownership, allowed fields, and basic field types:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /tasks/{taskId} {
          function signedIn() {
            return request.auth != null;
          }
          function ownsExistingTask() {
            return signedIn() && resource.data.ownerId == request.auth.uid;
          }
          allow read: if ownsExistingTask();
          allow create: if signedIn()
            && request.resource.data.keys().hasOnly(
              ['title', 'ownerId', 'done', 'createdAt'])
            && request.resource.data.ownerId == request.auth.uid
            && request.resource.data.title is string
            && request.resource.data.title.size() > 0
            && request.resource.data.title.size() <= 120
            && request.resource.data.done is bool;
          allow update: if ownsExistingTask()
            && request.resource.data.ownerId == resource.data.ownerId
            && request.resource.data.diff(resource.data).affectedKeys()
              .hasOnly(['title', 'done'])
            && request.resource.data.title is string
            && request.resource.data.title.size() > 0
            && request.resource.data.title.size() <= 120
            && request.resource.data.done is bool;
          allow delete: if ownsExistingTask();
        }
      }
    }

Rules are enforced by Firebase, even if a modified browser skips the UI checks. Test the exact rules syntax and behavior with the Emulator Suite before deployment.

## 6. Test allowed and denied actions

Create two synthetic users, Alice and Ben. Test that Alice can create, read, update, and delete Alice's task. Test that Alice cannot read or change Ben's task, cannot set Ben as owner, and cannot add an unexpected field.

Also test signed-out access, empty titles, oversized titles, and invalid data types. A test that checks only successful reads misses the most important security cases.

## 7. Handle loading and failure states

Show separate states for loading, empty list, data, and error. If a request fails, show a friendly message and preserve the user's unsaved text when safe. Do not display raw internal tokens or stack traces to users.

Unsubscribe from a Firestore listener when the view closes or the user changes. Otherwise old listeners can continue running or show the previous user's data after sign-out.

## 8. Deploy and verify

Build and test locally, then deploy Hosting to a preview channel. Verify sign-in, task creation, list isolation, edit, and delete using test accounts. Deploy to production only after review. Keep rules and indexes in source control and deploy them deliberately.

Do not use a public demo database. Do not put a service-account key in browser code; browser apps use the Firebase client SDK and rely on Auth plus Security Rules.

## 9. Exercises with answers

### Exercise 1

Who should determine ownerId when creating a task?

**Answer:** The application should use the authenticated user's UID, and the Security Rules must independently verify that ownerId matches request.auth.uid.

### Exercise 2

Why does the list query include ownerId equals the current UID?

**Answer:** It requests only the user's records and satisfies the ownership rule for every possible document returned.

### Exercise 3

Can a browser hide the delete button instead of using delete Security Rules?

**Answer:** No. The browser can be modified. The database rule must deny unauthorized deletes.

### Exercise 4

Why should updated data keep the original ownerId?

**Answer:** Otherwise a user could transfer or rewrite task ownership. The update rule keeps ownerId unchanged and permits only selected fields to change.

### Exercise 5

What is a useful cross-account security test?

**Answer:** Sign in as Alice, create a task as Ben using the emulator, then verify Alice cannot read, update, or delete Ben's task.

## 10. Solved challenge: complete the task board review

**Challenge:** Before release, make a checklist that catches privacy and reliability mistakes in this app.

**Solution:**

    verify development and production use different Firebase projects
    test sign-in, sign-out, loading, empty, and error states
    test owner-only rules with two users in the emulator
    reject empty, oversized, and malformed titles in UI and rules
    ensure sign-out clears the old user's data and removes listeners
    confirm the query uses the current UID and required index is deployed
    scan the built browser assets for service-account keys or private secrets
    deploy a preview, run smoke checks, then release after review

## Chapter checklist

- [ ] The data model stores an authenticated owner.
- [ ] Client queries and server-enforced rules both restrict access by owner.
- [ ] Create/update rules validate allowed fields and types.
- [ ] Two-user and signed-out tests cover denied operations.
- [ ] Sign-out clears user-specific state and listeners.
- [ ] Production deployment follows successful review and smoke tests.

## References

- [Firebase Web documentation](https://firebase.google.com/docs/web/setup)
