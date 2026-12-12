# Chapter 011: Web SDK Installation and the Modular API

The Firebase JavaScript SDK lets a web application call Firebase services. New web projects generally use the modular API: import only the functions needed from a service package, initialize a Firebase app, and pass that app to service-specific functions.

## Learning goals

After this chapter, you can:

- Install the Firebase JavaScript package in a web project.
- Understand modular imports and why they help organize code.
- Initialize one app and create a Firestore instance.
- Perform a small asynchronous read and write.
- Handle errors and avoid presenting private data without authorization.

## Prerequisites

You should have:

- A web project that uses JavaScript modules and a build tool or framework.
- A registered Firebase web app.
- A development Firebase project selected.
- The project's web configuration values.

The SDK version and exact setup steps change over time. Use a current supported SDK version and its corresponding setup instructions. The examples below use the modular import style.

## Install the package

From the root of your web application, run:

```sh
npm install firebase
```

The command adds Firebase to the project's dependency list. Commit the package manifest and lockfile so other developers install a consistent dependency set. Do not commit build output or private server credentials.

## Import only what you use

The modular API imports functions from service-specific modules:

```js
import { initializeApp } from "firebase/app";
import { getFirestore, collection, addDoc } from "firebase/firestore";
```

The older namespaced style attached many methods to a large global object. Modular imports make dependencies explicit and work well with bundlers that can remove unused code. This can help keep the final bundle smaller, though actual output depends on the build tool and imports.

## Initialize Firebase

Create a shared module, for example `src/firebase.js`:

```js
import { getApp, getApps, initializeApp } from "firebase/app";
import { getFirestore } from "firebase/firestore";

const config = {
  apiKey: "YOUR_WEB_CONFIG_VALUE",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  appId: "YOUR_WEB_APP_ID"
};

export const app = getApps().length ? getApp() : initializeApp(config);
export const db = getFirestore(app);
```

Replace placeholders with the registered web app's actual configuration. Other Firebase products may require additional settings. Keep the `config` object in the client configuration layer; do not place an Admin key here.

## Add a document

The next example adds a task document to a `tasks` collection. It is intentionally small. Real applications should connect the task to a verified user and enforce record access in Firestore Security Rules.

```js
import { addDoc, collection, serverTimestamp } from "firebase/firestore";
import { db } from "./firebase.js";

async function createTask(title) {
  const cleanTitle = title.trim();
  if (cleanTitle.length === 0) {
    throw new Error("Task title is required.");
  }

  const taskRef = await addDoc(collection(db, "tasks"), {
    title: cleanTitle,
    completed: false,
    createdAt: serverTimestamp()
  });

  return taskRef.id;
}
```

`addDoc` returns a promise, so callers should use `await` inside an `async` function or handle the promise with `.then()` and `.catch()`. Input validation improves the user experience, but the database rules should also validate the data because client-side checks can be bypassed.

## Read documents

```js
import { collection, getDocs, query, where } from "firebase/firestore";
import { db } from "./firebase.js";

async function loadOpenTasks(ownerId) {
  const tasksQuery = query(
    collection(db, "tasks"),
    where("ownerId", "==", ownerId),
    where("completed", "==", false)
  );

  const snapshot = await getDocs(tasksQuery);
  return snapshot.docs.map((document) => ({
    id: document.id,
    ...document.data()
  }));
}
```

This query assumes an `ownerId` field and a matching access policy. Firestore may require an index for a compound query; follow the error guidance and review the index design. Never treat a user-provided `ownerId` as proof of ownership. Rules must verify that the signed-in user's identity matches the permitted record owner.

## Handle loading and errors

Network operations can fail because of connectivity, configuration, permissions, quotas, or server errors. A user-facing screen should distinguish “loading,” “empty result,” and “failed to load.”

```js
try {
  const tasks = await loadOpenTasks(currentUser.uid);
  renderTasks(tasks);
} catch (error) {
  console.error("Could not load tasks", error);
  showMessage("Tasks could not be loaded. Try again.");
}
```

Do not display raw internal errors as the only explanation to users. In development, inspect the error code and details. Avoid logging secrets or private content.

## Use an authentication identity

If tasks are private, wait until authentication state is known before querying. Do not silently substitute an empty or guessed user ID. A typical flow is:

1. Observe whether a user is signed in.
2. If signed in, query the records that user is allowed to access.
3. If signed out, show the appropriate sign-in or public experience.
4. Let Firestore rules enforce ownership and valid data on the backend.

Authentication identifies a user; it does not automatically provide the correct database rules.

## Common mistakes

- Forgetting to install the package or restarting the development server after setup changes.
- Importing a function from the wrong Firebase service module.
- Initializing the app more than once.
- Reading before authentication state is ready.
- Treating client validation or hidden UI as an access-control boundary.
- Creating a query whose index or rules do not match the data access pattern.
- Putting privileged credentials in a browser bundle.

## Exercise 1: fix an import

This code tries to import Firestore functions from the app package:

```js
import { initializeApp, getFirestore, collection } from "firebase/app";
```

What is the correction?

### Answer

Import `initializeApp` from `firebase/app`, and import Firestore functions from `firebase/firestore`:

```js
import { initializeApp } from "firebase/app";
import { getFirestore, collection } from "firebase/firestore";
```

## Exercise 2: explain the validation boundary

The web form rejects an empty task title. Is this enough to guarantee that the database never receives an empty title?

### Answer

No. A caller can bypass the form and issue a direct request. Validate in the client for usability, and enforce allowed fields and values in Firestore Security Rules or trusted server code.

## Coding challenge: mark a task complete

Write an asynchronous function that updates the `completed` field of a document in the `tasks` collection. Assume the task ID is provided. Include an error-handling example and explain where ownership must be enforced.

### Solution

```js
import { doc, updateDoc } from "firebase/firestore";
import { db } from "./firebase.js";

async function markTaskComplete(taskId) {
  if (!taskId) throw new Error("Task ID is required.");
  await updateDoc(doc(db, "tasks", taskId), { completed: true });
}

try {
  await markTaskComplete(selectedTaskId);
} catch (error) {
  console.error("Task update failed", error);
  showMessage("We could not update that task.");
}
```

The client can request an update, but Firestore rules must ensure the current user owns the task and that the update changes only allowed fields. A guessed document ID must not let a different user change someone else's task.

## Quick review

- Install the SDK and use modular imports from service-specific modules.
- Initialize the Firebase app in one shared place.
- Use `async`/`await` and handle network errors.
- Client validation improves usability; backend rules enforce access and data constraints.
- Check authentication, indexes, and rules when a request fails.

## Check your understanding

1. Why import only the functions you need? **It makes dependencies explicit and can help bundlers remove unused code.**
2. What does `await addDoc(...)` give back? **A reference to the newly created document, including its ID.**
3. Where should ownership be enforced? **In backend-enforced rules or trusted server logic, not only in the interface.**

## References

- [Firebase Web setup](https://firebase.google.com/docs/web/setup)
