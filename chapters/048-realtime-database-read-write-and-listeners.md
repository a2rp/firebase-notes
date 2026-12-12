# Chapter 048: Realtime Database Reads, Writes, and Listeners

## What you will learn

This chapter introduces common Realtime Database operations with the Web modular SDK: choosing a path, writing with `set`, patching with `update`, generating list keys with `push`, reading once with `get`, and listening with `onValue`.

## 1. Initialize and reference a path

Assume Firebase is initialized and a Realtime Database instance is exported as `db`:

    import { getDatabase, ref } from "firebase/database";
    import { app } from "./firebase.js";

    const db = getDatabase(app);
    const profileRef = ref(db, "users/user-42");

A `DatabaseReference` points to a location in the JSON tree. A reference does not contain the data itself. It identifies where a read, write, or listener will operate.

Use a narrow path. Reading or listening at a parent returns the full child subtree and can transfer more data than expected.

## 2. Write or replace with `set`

Use `set` to write a value at a path. It replaces the value at that path, including its existing children:

    import { ref, set } from "firebase/database";

    await set(ref(db, "users/user-42/profile"), {
      displayName: "Asha",
      city: "Pune"
    });

Writing `null` removes data at the reference. Be careful: `set` at a parent path can overwrite many descendants. Use a narrower path when changing just one value.

## 3. Update selected child paths

Use `update` to change selected child values without replacing other fields at the same reference:

    import { ref, update } from "firebase/database";

    await update(ref(db, "users/user-42/profile"), {
      city: "Mumbai",
      tagline: "Learning every day"
    });

You can also update multiple database locations atomically using slash-separated relative paths from the root reference:

    await update(ref(db), {
      "posts/post-7/title": "Updated title",
      "user-posts/user-42/post-7": true
    });

Either all paths in the multi-location update succeed or none of them do. This is useful for denormalized data fan-out. It does not automatically validate business rules like whether the user is allowed to publish; Security Rules must enforce those conditions.

## 4. Create list items with `push`

Use `push` to generate a unique key for a new list item:

    import { push, ref, set } from "firebase/database";

    const messagesRef = ref(db, "messages/room-1");
    const newMessageRef = push(messagesRef);

    await set(newMessageRef, {
      senderId: "user-42",
      text: "Hello everyone",
      sentAt: Date.now()
    });

    console.log("Message key:", newMessageRef.key);

The generated key is suitable as a stable child key and supports concurrent appends. The example uses the device time for readability. For authoritative server time, use Realtime Database's server timestamp value and validate it according to the app's needs.

## 5. Read once with `get`

Use `get` when the app needs one read and does not need ongoing updates:

    import { get, ref } from "firebase/database";

    const snapshot = await get(ref(db, "users/user-42/profile"));
    if (snapshot.exists()) {
      console.log(snapshot.val());
    } else {
      console.log("Profile not found");
    }

The snapshot's `val()` returns the JSON value at that path, and `exists()` tells whether data is present. A missing node is different from a permission error; handle rejected promises separately.

## 6. Listen with `onValue`

Use `onValue` to receive the current value and then future changes at a path:

    import { onValue, ref } from "firebase/database";

    const profileRef = ref(db, "users/user-42/profile");
    const unsubscribe = onValue(
      profileRef,
      (snapshot) => {
        if (!snapshot.exists()) {
          renderMissingProfile();
          return;
        }
        renderProfile(snapshot.val());
      },
      (error) => {
        showReadError(error);
      }
    );

`onValue` fires once when attached and again whenever data at that location or below it changes. Do not attach at the database root for a normal screen. Choose the lowest path that contains the state the screen needs.

## 7. Stop listening

The modular Web SDK's `onValue` returns an unsubscribe function. Call it when the component unmounts, user changes, or screen no longer needs updates:

    unsubscribe();

If a screen switches from room A to room B, stop the listener for room A and attach the room B reference. Otherwise old data may continue arriving and consume bandwidth.

## 8. Handle pending writes and errors

Realtime Database client writes update the local client view and trigger local events before server confirmation. The client attempts to synchronize with the server. Show a pending state when the user needs to know the write is not confirmed yet, and handle completion errors.

On the web, Realtime Database's local offline data does not persist beyond the page session. If the page closes before an offline write reaches the server, it may not be persisted. Mobile platform behavior differs; verify the current SDK's offline persistence setup for the platform.

## 9. Simple CRUD example

    import { get, onValue, push, ref, remove, set, update } from "firebase/database";

    // Create
    const taskRef = push(ref(db, "tasks"));
    await set(taskRef, { title: "Practice", done: false });

    // Read once
    const saved = await get(taskRef);
    console.log(saved.exists() ? saved.val() : null);

    // Update selected field
    await update(taskRef, { done: true });

    // Listen while a screen is open
    const stop = onValue(taskRef, (snapshot) => {
      if (snapshot.exists()) renderTask(snapshot.val());
    });

    // Cleanup and delete when appropriate
    stop();
    await remove(taskRef);

In real code, put these operations into reusable functions and catch failures. Do not allow users to delete arbitrary paths just because they know an item ID.

## 10. Common beginner mistakes

- **Calling `set` at a broad parent path.** It replaces the subtree at that path.
- **Using `onValue` at the root.** Every child change can resend a huge snapshot.
- **Forgetting to unsubscribe.** Old listeners keep receiving updates.
- **Assuming a missing node and a failed request are the same.** Check `exists()` and handle permission/network errors separately.
- **Using `update` as an authorization check.** Rules must restrict each write and path.
- **Assuming browser offline writes survive a closed page.** Web RTDB persistence is session-scoped; do not promise durable offline writes beyond that behavior.
- **Using device time as trusted server time.** Use server timestamps where the timestamp must be authoritative.
- **Storing lists as array positions.** Use stable generated child keys for independently changing list items.

## Exercises with answers

### Exercise 1

What does `set(ref(db, "rooms/room-1"), value)` do to existing child data under that path?

**Answer:** It replaces the value at the path and therefore replaces its existing subtree.

### Exercise 2

Which operation is appropriate for changing a profile's city without replacing the rest of the profile fields?

**Answer:** Use `update` on the profile reference with the city field.

### Exercise 3

Why use `push` when adding chat messages?

**Answer:** It generates a unique child key so concurrent clients can append messages without choosing the same key or shifting array positions.

### Exercise 4

How does `onValue` differ from `get`?

**Answer:** `get` performs a one-time read. `onValue` receives an initial snapshot and continues receiving updates until unsubscribed or an error ends the listener.

### Exercise 5

What should the UI do with a listener when the user leaves the screen?

**Answer:** Call the unsubscribe function returned by `onValue`.

## Coding challenge: live room messages

Write a helper that appends a message with a generated key and a helper that listens to one room's messages. The listener must return a cleanup function and handle errors.

### Sample solution

    async function sendMessage(roomId, userId, text) {
      const cleanText = text.trim();
      if (!roomId || !userId || !cleanText) {
        throw new Error("Room, user, and message text are required.");
      }

      const messageRef = push(ref(db, `messages/${roomId}`));
      await set(messageRef, {
        senderId: userId,
        text: cleanText,
        sentAt: Date.now()
      });
      return messageRef.key;
    }

    function watchRoomMessages(roomId, render, showError) {
      if (!roomId) throw new Error("Room ID is required.");
      return onValue(
        ref(db, `messages/${roomId}`),
        (snapshot) => render(snapshot.val() ?? {}),
        showError
      );
    }

Before production, configure rules so only room members may read messages and only an authorized sender may write their own. Use an authoritative timestamp if required, and consider query limits so a long chat history is not downloaded at once.

## Key takeaways

- RTDB references point to paths in a JSON tree.
- `set` replaces a subtree; `update` changes specified paths; `push` generates a list key.
- `get` is one-time; `onValue` stays active until unsubscribed.
- Listen and read at the narrowest useful path.
- Handle errors and pending writes, and understand web offline persistence limits.

## References

- [Realtime Database read and write](https://firebase.google.com/docs/database/web/read-and-write)
