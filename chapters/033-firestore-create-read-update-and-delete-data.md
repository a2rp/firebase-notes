# Chapter 033: Firestore Create, Read, Update, and Delete

## What you will learn

CRUD means create, read, update, and delete. This chapter uses the Firebase Web modular SDK to demonstrate the basic operations on a document. Other platforms have different method names, but the same ideas apply. Make sure Firebase is initialized and you have a Firestore instance called `db` before using these examples.

## 1. Import the operations you need

In a modular web application, import Firestore functions explicitly:

    import {
      addDoc,
      collection,
      deleteDoc,
      doc,
      getDoc,
      getDocs,
      serverTimestamp,
      setDoc,
      updateDoc
    } from "firebase/firestore";

    import { db } from "./firebase.js";

The `db` export should be created once from your initialized Firebase app. Avoid initializing a different app every time a button is clicked.

## 2. Create a document with an automatically generated ID

Use `addDoc` when you want Firestore to choose an ID for a new document:

    const taskRef = await addDoc(collection(db, "tasks"), {
      title: "Read chapter 3",
      done: false,
      createdAt: serverTimestamp()
    });

    console.log("New task ID:", taskRef.id);

The collection reference points to `tasks`. `addDoc` creates a new document and returns a reference with its ID. `serverTimestamp()` asks Firestore to set the timestamp on the server, which avoids relying on a device clock that may be incorrect.

Validate user input before sending it. For example, do not save an empty title or allow an unexpectedly large string just because the database accepts document fields.

## 3. Create or replace a document with a known ID

Use `setDoc` when you know the document ID:

    await setDoc(doc(db, "tasks", "task-100"), {
      title: "Water the plants",
      done: false
    });

By default, `setDoc` replaces the document contents. Fields omitted from the new object are removed from that document. If you want to merge provided fields into the existing document, pass the merge option:

    await setDoc(
      doc(db, "tasks", "task-100"),
      { done: true },
      { merge: true }
    );

This merge updates the supplied field while preserving other fields. Use it intentionally: an accidental replacement can erase data.

## 4. Read one document

Use `getDoc` to fetch one document:

    const taskRef = doc(db, "tasks", "task-100");
    const taskSnapshot = await getDoc(taskRef);

    if (taskSnapshot.exists()) {
      console.log(taskSnapshot.data());
    } else {
      console.log("No task with that ID.");
    }

Always handle the missing-document case. A valid-looking path does not prove that a document exists. The snapshot has methods such as `exists()` and `data()`; call `data()` only after checking existence for a single-document read.

## 5. Read documents from a collection

Use `getDocs` with a collection reference for a one-time read of its documents:

    const snapshot = await getDocs(collection(db, "tasks"));

    for (const taskSnapshot of snapshot.docs) {
      console.log(taskSnapshot.id, taskSnapshot.data());
    }

This example is useful for learning, but reading an unbounded collection can be slow and expensive. Real screens should usually filter, order, and limit results. Those query patterns are covered in later chapters.

## 6. Update selected fields

Use `updateDoc` to modify fields on an existing document without replacing its other fields:

    await updateDoc(doc(db, "tasks", "task-100"), {
      done: true
    });

If the document does not exist, `updateDoc` fails. Catch and display a useful error rather than claiming the task was saved.

Nested field example:

    await updateDoc(doc(db, "users", "user-42"), {
      "preferences.theme": "dark"
    });

Dot notation updates the nested field. Replacing the full `preferences` map instead may remove nested keys that were not included.

## 7. Delete a document

Use `deleteDoc` to delete one document:

    await deleteDoc(doc(db, "tasks", "task-100"));

Deleting a document does not automatically delete documents in its subcollections. For example, deleting `rooms/room-1` does not recursively delete every document under `rooms/room-1/messages`. Design a cleanup process when records have descendants.

For dangerous actions, ask for confirmation in the interface and verify authorization with Security Rules or trusted backend code. Hiding a delete button is not access control.

## 8. Handle errors with async/await

Network failures, denied permissions, invalid data, and missing documents can all cause an operation to fail. Use `try`/`catch` around operations that can fail:

    async function addTask(title) {
      const cleanTitle = title.trim();
      if (cleanTitle.length === 0) {
        throw new Error("A task title is required.");
      }

      try {
        const ref = await addDoc(collection(db, "tasks"), {
          title: cleanTitle,
          done: false,
          createdAt: serverTimestamp()
        });
        return ref.id;
      } catch (error) {
        console.error("Could not save task", error);
        throw error;
      }
    }

The UI can catch the re-thrown error and show a friendly message. Do not show stack traces or private server details to ordinary users. During development, logging the error helps diagnose configuration and Rules problems.

## 9. A complete small example

This function creates a task, then reads it back by the returned ID:

    async function createAndReadTask(title) {
      const cleanTitle = title.trim();
      if (!cleanTitle) {
        throw new Error("Enter a task title.");
      }

      const created = await addDoc(collection(db, "tasks"), {
        title: cleanTitle,
        done: false,
        createdAt: serverTimestamp()
      });

      const saved = await getDoc(created);
      if (!saved.exists()) {
        throw new Error("The task was not found after it was created.");
      }

      return { id: saved.id, ...saved.data() };
    }

In a real application, consider that a server timestamp may not be available as its final resolved value immediately in every local/offline situation. The SDK snapshot metadata and server behavior matter; design the UI to represent a pending save when needed.

## 10. Understand document paths

The `doc` function takes alternating collection and document segments. Examples:

    doc(db, "tasks", "task-100")
    doc(db, "users", "user-42", "notes", "note-9")

The first path is a document in the top-level `tasks` collection. The second is a note document inside a user's notes subcollection. Carefully pair segments; an incorrect path may refer to a different place than expected.

## 11. Common beginner mistakes

- **Using `setDoc` when intending to change one field.** A normal set replaces the whole document. Use `updateDoc` or merge deliberately.
- **Assuming `updateDoc` creates a missing document.** It does not; it expects an existing document.
- **Assuming `getDoc` always finds something.** Check `exists()` before using the data.
- **Reading an entire growing collection.** Add filters and a limit as the app grows.
- **Ignoring rejected promises.** Show an accurate success or failure state.
- **Trusting the browser to enforce permissions.** Firestore Rules and server authorization must protect data.
- **Assuming deleting a parent removes every descendant.** Plan subcollection deletion separately.
- **Storing a client-side timestamp as authoritative.** Prefer a server timestamp for event time when the server's clock is the intended authority.

## Exercises with answers

### Exercise 1

Which operation should you use to create a new document when you do not need to choose its ID?

**Answer:** Use `addDoc(collection(db, "collectionName"), data)`. It creates a document with a generated ID.

### Exercise 2

You want to change only a task's `done` field and preserve its title. Which operation fits?

**Answer:** Use `updateDoc` with `{ done: true }`, assuming the document already exists.

### Exercise 3

What happens if you use ordinary `setDoc` with a document that already has extra fields?

**Answer:** The document is replaced with the supplied fields; omitted fields are removed. Use `{ merge: true }` or `updateDoc` if preservation is intended.

### Exercise 4

Why should a single-document read check `snapshot.exists()`?

**Answer:** The path may not refer to an existing document. The check prevents the app from treating missing data as a valid record.

### Exercise 5

After deleting a project document, do its subcollection documents automatically disappear?

**Answer:** No. Deleting the parent document does not recursively delete its descendants. Use a deliberate cleanup operation.

## Coding challenge: build safe task helpers

Write three functions: create a task with a generated ID, mark an existing task complete, and read one task returning `null` if it does not exist. Validate the title and use a server timestamp on creation.

### Sample solution

    async function createTask(title) {
      const cleanTitle = title.trim();
      if (!cleanTitle) throw new Error("Title is required.");

      const ref = await addDoc(collection(db, "tasks"), {
        title: cleanTitle,
        done: false,
        createdAt: serverTimestamp()
      });
      return ref.id;
    }

    async function completeTask(taskId) {
      await updateDoc(doc(db, "tasks", taskId), { done: true });
    }

    async function readTask(taskId) {
      const snapshot = await getDoc(doc(db, "tasks", taskId));
      if (!snapshot.exists()) return null;
      return { id: snapshot.id, ...snapshot.data() };
    }

The UI should catch errors from these helpers and show the correct result. Security Rules still need to verify whether the current user may access each task.

## Key takeaways

- `addDoc` creates with a generated ID; `setDoc` writes at a known ID.
- A normal `setDoc` replaces the document; merge keeps unspecified fields.
- `getDoc` reads one document and should be paired with an existence check.
- `updateDoc` changes selected fields and requires an existing document.
- `deleteDoc` deletes one document, not its descendants.
- Catch errors, validate input, and enforce access with server-side security controls.

## References

- [Add data to Cloud Firestore](https://firebase.google.com/docs/firestore/manage-data/add-data)
