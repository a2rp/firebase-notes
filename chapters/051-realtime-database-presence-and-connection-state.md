# Chapter 051: Realtime Database Presence and Connection State

## What you will learn

Presence means showing whether a user or device appears to be online. Realtime Database provides connection state and server-side disconnect operations that can help build presence. This chapter explains the difference between the local connection flag and shared user presence, handles multiple devices, and describes reliability limits.

## 1. Local connection state is not global user presence

Realtime Database provides a special path, `/.info/connected`, which tells one client whether that client is connected to the Realtime Database service. Its value is local to the client and is not synchronized as a shared presence record.

If Alice's browser sees `false`, that does not prove Alice's phone is also offline. Presence should therefore be modeled as one record per active connection, not a single shared boolean that any device can overwrite.

## 2. Listen to `/.info/connected`

    import { onValue, ref } from "firebase/database";
    import { db } from "./firebase.js";

    const connectedRef = ref(db, ".info/connected");
    const stopConnectionListener = onValue(connectedRef, (snapshot) => {
      const connected = snapshot.val() === true;
      showConnectionState(connected ? "connected" : "disconnected");
    });

Use this for the local connection indicator, such as “Trying to reconnect.” Do not display it as the user's global account status unless you combine it with shared connection records.

## 3. Store one connection per tab or device

A useful path is:

    presence/{userId}/connections/{connectionId}

Each browser tab or device gets its own generated connection ID. When a user signs in from a phone and a laptop, both can appear online. When one disconnects, only its connection record is removed.

Do not let one device set `presence/{userId}/online` to false when its own connection closes; another device might still be connected.

## 4. Register `onDisconnect` before writing online state

The server must know what cleanup to run if the connection disappears. Schedule the disconnect action and wait for the server to acknowledge it before writing the presence record:

    import {
      onDisconnect,
      onValue,
      push,
      ref,
      serverTimestamp,
      set
    } from "firebase/database";

    function watchPresence(userId) {
      const connectedRef = ref(db, ".info/connected");
      const connectionsRef = ref(db, `presence/${userId}/connections`);

      return onValue(connectedRef, async (snapshot) => {
        if (snapshot.val() !== true) return;

        const connectionRef = push(connectionsRef);

        try {
          // Register cleanup on the server first.
          await onDisconnect(connectionRef).remove();

          // Only now publish this connection as online.
          await set(connectionRef, {
            connectedAt: serverTimestamp()
          });
        } catch (error) {
          showPresenceError(error);
        }
      }, showPresenceError);
    }

When the connection ends, the server removes only that connection node. Registering the cleanup first avoids a window where the client appears online but no disconnect handler has been installed. `onDisconnect` operations are one-shot and live on the server after acknowledgement.

If a connection listener fires again after reconnecting, create and register a new connection entry for that connection session. Clean up the listener when the authenticated user changes or the app closes its presence feature.

## 5. Show whether a user has any active connections

Another client can listen to `presence/{userId}/connections`:

    const userConnectionsRef = ref(db, `presence/${userId}/connections`);
    const stop = onValue(userConnectionsRef, (snapshot) => {
      const online = snapshot.exists();
      renderPresence(online ? "online" : "offline");
    });

The user is considered online if at least one connection entry exists. This is an application-level interpretation, not a perfect guarantee that the user is actively looking at the screen. A network partition can take time to be detected, and background behavior differs by platform.

## 6. Last seen timestamps

Realtime Database's server timestamp avoids relying on a device's local clock. A disconnect action can write a timestamp:

    const lastSeenRef = ref(db, `presence/${userId}/lastSeenAt`);
    await onDisconnect(lastSeenRef).set(serverTimestamp());

However, multiple devices complicate a shared `lastSeenAt`. One tab can disconnect while another remains online. For accurate “last seen” semantics, store per-connection timestamps and compute or update the user-level value only when the last active connection ends, often using a trusted backend workflow. Make the meaning explicit in the interface, such as “last connection ended at.”

## 7. Presence for Firestore apps

Cloud Firestore does not provide the same native connection-presence mechanism. A common architecture uses Realtime Database to track presence and a trusted Cloud Function or backend to copy an appropriate user status into Firestore. This adds synchronization delay and possible duplicate events, so make the update idempotent and treat the status as an approximation.

## 8. Security considerations

Presence paths should be private enough for the product. For example, only the signed-in user may create or remove their own connection record, while only approved contacts or room members may read it. Validate that the connection data has an allowed shape. A user must not be able to delete another user's presence entries.

Remember that `onDisconnect` writes are authorized when registered and checked again when they run. Rules must permit the intended cleanup operation at both stages. Test this behavior with the Emulator Suite.

## 9. Common beginner mistakes

- **Treating `/.info/connected` as shared account presence.** It describes only the local client connection.
- **Using one `online` boolean for every device.** One device can mark the user offline while another remains online.
- **Writing online before registering disconnect cleanup.** A sudden disconnect can leave stale presence.
- **Assuming disconnect detection is instantaneous.** Network loss may take time to detect.
- **Using device timestamps as authoritative.** Prefer server timestamps for server-side event time.
- **Updating last-seen on every device disconnect without checking other sessions.** Store per-connection state or coordinate with a backend.
- **Making presence readable by everyone by default.** Presence can reveal user activity; secure it deliberately.
- **Forgetting that presence is an approximation.** It does not prove a human is actively viewing the app.

## Exercises with answers

### Exercise 1

What does `/.info/connected` tell a client?

**Answer:** Whether that particular client is connected to Realtime Database. Its boolean value is not shared as a global user status.

### Exercise 2

Why should each device or tab have its own connection entry?

**Answer:** It lets one connection disconnect without marking the user offline while other devices are still connected.

### Exercise 3

Why register `onDisconnect` before setting the connection record?

**Answer:** The server should acknowledge the cleanup operation before the client advertises itself as online, reducing the chance of a stale record if the connection drops immediately.

### Exercise 4

Does an online presence record prove that the user is actively looking at the app?

**Answer:** No. It only indicates that a database connection record exists; network detection and background behavior make it an approximation.

### Exercise 5

Why is a single shared last-seen timestamp tricky with multiple devices?

**Answer:** One device may disconnect while another is still online. To represent the last overall disconnect, consider all active connection records before updating the shared timestamp.

## Coding challenge: multi-device presence

Implement a presence initializer that watches local connection state, creates a unique connection record for each connected session, registers server cleanup first, and returns an unsubscribe function.

### Sample solution

    function startPresence(userId) {
      if (!userId) throw new Error("A signed-in user is required.");

      const connectedRef = ref(db, ".info/connected");
      const connectionsRef = ref(db, `presence/${userId}/connections`);

      return onValue(connectedRef, async (snapshot) => {
        if (snapshot.val() !== true) return;

        const connectionRef = push(connectionsRef);
        try {
          await onDisconnect(connectionRef).remove();
          await set(connectionRef, {
            connectedAt: serverTimestamp()
          });
        } catch (error) {
          console.error("Presence setup failed", error);
        }
      });
    }

The caller must invoke the returned function when the user signs out or the feature is no longer needed. Add Rules so users can write only their own presence and approved readers can view it. Test multiple simultaneous connections and abrupt disconnects in a safe environment.

## Key takeaways

- `/.info/connected` is local connection state, not shared user presence.
- Model presence as one entry per connection, so multiple devices work correctly.
- Register `onDisconnect` and await server acknowledgement before publishing online state.
- Use server timestamps and treat presence as an approximation.
- Protect presence paths and test cleanup behavior.

## References

- [Realtime Database presence](https://firebase.google.com/docs/database/web/offline-capabilities)
