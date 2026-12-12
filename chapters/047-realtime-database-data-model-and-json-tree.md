# Chapter 047: Realtime Database Data Model and JSON Tree

## What you will learn

Firebase Realtime Database stores data as one JSON tree. This chapter explains nodes and paths, why deep nesting can make reads unexpectedly large, how to flatten and denormalize data, and how to plan a small chat schema around real reads.

## 1. One JSON tree

Realtime Database does not use tables or Firestore-style collections. It stores JSON values under paths. Each key points to a node, and a node can contain child nodes.

Example:

    {
      "users": {
        "user-42": {
          "displayName": "Asha",
          "city": "Pune"
        }
      }
    }

The path `/users/user-42/displayName` identifies the value `"Asha"`. Think of the database as a tree of paths rather than a set of separate documents.

## 2. JSON values and keys

Realtime Database supports JSON-compatible values such as objects, arrays represented by keys, strings, numbers, booleans, and null. Keys can be generated using `push()` or chosen by the app, such as a Firebase Authentication UID.

Custom keys have restrictions: they must be valid UTF-8, cannot contain reserved path characters such as `.`, `$`, `#`, `[`, `]`, or `/`, and have a maximum encoded size. Use safe generated IDs or validated identifiers instead of putting arbitrary user input directly into a key.

## 3. Paths and nodes

An RTDB path identifies a node and all of its descendants. For example:

    /rooms/room-1

could contain metadata and a complete message history. Reading this path can return the entire subtree. This is the most important modeling difference to remember: a read at a parent includes its children.

If a profile node contains large histories, preferences, messages, and access lists, a profile read may transfer all of that data. Nesting may look organized to a developer while being expensive and slow for the app.

## 4. Avoid deep nesting for unrelated data

Consider an initially convenient but problematic structure:

    rooms/{roomId}
      title: "Study group"
      members/{userId}: true
      messages/{messageId}
        text: "Hello"
        sentAt: 1730000000000

Reading `/rooms/room-1` could fetch its title, all members, and all messages. A room list may need only title and last-message metadata, not the full history.

## 5. Flatten the tree around access patterns

A more scalable design separates data used by different screens:

    rooms/{roomId}
      title: "Study group"
      lastMessage: "Hello"
      lastMessageAt: 1730000000000

    roomMembers/{roomId}/{userId}: true

    messages/{roomId}/{messageId}
      senderId: "user-42"
      text: "Hello"
      sentAt: 1730000000000

Now the room-list screen can read room metadata; it does not automatically download the message history. The message screen can listen to the selected room's messages path and query a limited range.

Flattening is also called denormalization. You may store the same small value in more than one path to make a common read efficient. Decide which location is authoritative and update derived copies consistently.

## 6. Example: profile and contact list

Possible layout:

    users/{userId}
      displayName: "Asha"
      avatarPath: "avatars/user-42.jpg"

    contacts/{userId}/{contactId}: true

The profile read is small. The app can fetch a user's contacts separately when opening the contacts screen. If contacts were nested under the profile, every profile read could download the whole contact list.

## 7. Keys, lists, and push IDs

For a list of messages, generate stable keys with `push()` rather than storing a positional array:

    messages/room-1/-GeneratedMessageKey
      senderId: "user-42"
      text: "Welcome!"
      sentAt: 1730000000000

Generated keys allow concurrent clients to append distinct items without choosing the same key. A positional array is fragile: removing or inserting an item changes indexes, which can confuse clients and rules.

## 8. Data duplication is a design trade-off

Suppose a user's display name is shown beside every message. You could read the user profile for every message, or copy a display-name snapshot into the message. Copying can reduce extra reads and simplify rendering, but the name can become stale.

Choose intentionally:

- Store a stable `senderId` so identity remains linked.
- Optionally copy a display-name snapshot for historical rendering.
- Define whether old messages should update when a profile name changes.
- If copied data must update, use a trusted backend migration or fan-out process.

Do not duplicate sensitive information unnecessarily. A denormalized value may be replicated to paths with different read permissions.

## 9. Security boundaries in a tree

RTDB Security Rules apply to paths. Access granted at a parent can affect descendants beneath it, so broad parent permissions deserve special care. Conversely, a deeper rule cannot always revoke access already granted by a broader rule. Design and test the entire tree policy, not one child path in isolation.

Model paths so that permissions are understandable. For example, separate private user data from public profiles and public room metadata. Never rely on the fact that a path is hard to guess as authorization.

## 10. Plan paths from screens

For each screen, list the smallest path it should read:

| Screen | Useful path |
| --- | --- |
| Room list | `/rooms` metadata, filtered to the current user's rooms through a suitable index/lookup |
| Room members | `/roomMembers/{roomId}` |
| Message history | `/messages/{roomId}` with a bounded query |
| One user's profile | `/users/{userId}` |

Then verify the chosen queries can be expressed by RTDB's query capabilities and protected by rules. RTDB queries have different capabilities from Firestore; later chapters cover their ordering and filtering constraints.

## 11. Common beginner mistakes

- **Putting every related value under one parent.** Reading that parent downloads its subtree.
- **Storing a growing chat history inside a user or room profile.** Separate history into its own path.
- **Using array indexes as durable record IDs.** Use stable keys, often generated push IDs.
- **Duplicating fields with no source of truth.** Define which copy is authoritative and how others update.
- **Assuming an obscure path is private.** Rules must enforce access.
- **Granting read at a broad parent without reviewing descendants.** Parent-level access can expose a large subtree.
- **Designing by how the JSON looks in the console instead of how screens read it.** Optimize the path for real access patterns.

## Exercises with answers

### Exercise 1

What can a read from `/rooms/room-1` return if messages are nested beneath it?

**Answer:** The room node and all descendant data, including the nested messages, unless the app reads a narrower path.

### Exercise 2

Why separate room metadata from messages?

**Answer:** A room list needs only small metadata. Separate paths prevent that screen from downloading an entire message history.

### Exercise 3

Why are generated push keys useful for messages?

**Answer:** They give independently created messages distinct stable keys, supporting concurrent appends without positional array shifting.

### Exercise 4

If a display name is copied into messages, what consistency decision is needed?

**Answer:** Decide whether old messages preserve the original name or should be updated when the profile changes, and define how copies remain consistent if they must update.

### Exercise 5

Does a long random-looking RTDB path prove that a user may access it?

**Answer:** No. Security Rules must authorize access; unguessability is not a permission model.

## Coding/design challenge: model a small group chat

Create a JSON-tree layout for users, room metadata, membership, and messages. Explain how the room-list screen can avoid reading all messages and identify two security requirements.

### Sample solution

    users/{userId}
      displayName: "Asha"

    rooms/{roomId}
      title: "Weekend plans"
      lastMessage: "See you Saturday"
      lastMessageAt: 1730000000000

    roomMembers/{roomId}/{userId}: true

    messages/{roomId}/{messageId}
      senderId: "user-42"
      text: "See you Saturday"
      sentAt: 1730000000000

The room list reads only room metadata and the signed-in user's room index, then listens to messages only after opening a room. Rules must verify room membership before reading room messages and must ensure that a message's sender ID matches the signed-in caller when creating it. Add validation for message text and allowed fields.

## Key takeaways

- Realtime Database stores data as a JSON tree addressed by paths.
- Reading a path returns its descendants, so avoid nesting unrelated or unbounded data under a parent.
- Flatten paths for independent screens and queries; denormalize only with a clear source-of-truth plan.
- Use stable keys for list items and plan access paths around the UI.
- Security Rules must protect the tree; path obscurity is not security.

## References

- [Realtime Database data structure](https://firebase.google.com/docs/database/web/structure-data)
