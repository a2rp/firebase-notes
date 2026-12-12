# Chapter 112: Final Project — Realtime App with Cloud Functions

## Project goal

Build a small shared project room where authenticated users can post messages and see updates in real time. A Cloud Function creates a notification record when a new message arrives. The project combines Authentication, Firestore, Security Rules, real-time listeners, Cloud Functions, App Check, monitoring, and deployment.

## 1. Define the data model

Use a room and its message subcollection:

    rooms/{roomId}
      name
      memberIds: [uidA, uidB]

    rooms/{roomId}/messages/{messageId}
      senderId
      text
      createdAt

    users/{uid}/notifications/{notificationId}
      roomId
      messageId
      createdAt
      read

The client writes a message only for a room it belongs to. The server function creates notifications after validating the event and excluding the sender when appropriate.

## 2. Authentication and room membership

Require sign-in before displaying room data. When a user joins, a trusted operation verifies the invitation or membership policy and updates the member list. Do not let a client add any arbitrary UID to a private room.

Use the authenticated UID as senderId. Security Rules should require that the user is a room member and that a new message's senderId equals request.auth.uid.

## 3. Realtime message listener

Subscribe to a limited, ordered query for the active room. Remove the listener when the user leaves the room or signs out. Paginate older messages separately so a new user does not download the entire conversation.

    const q = query(
      collection(db, "rooms", roomId, "messages"),
      orderBy("createdAt", "desc"),
      limit(50)
    );
    const unsubscribe = onSnapshot(q, snapshot => {
      renderMessages(snapshot.docs.map(d => ({ id: d.id, ...d.data() })));
    }, error => showFriendlyError(error));

Escape message text when rendering it as HTML. Do not treat user content as trusted markup.

## 4. Validate message writes

Check the message length in the interface for a helpful response and enforce it again in Security Rules. Use a server timestamp. Restrict the fields so users cannot set arbitrary notification flags or server-only status.

    await addDoc(collection(db, "rooms", roomId, "messages"), {
      senderId: auth.currentUser.uid,
      text: cleanText,
      createdAt: serverTimestamp()
    });

Set a reasonable maximum length, such as 1,000 characters, and consider rate limits to prevent spam.

## 5. Rules design

Rules should validate membership for reads and writes, check sender ownership, restrict fields, and validate text type and length. Notification documents should be readable only by their recipient and written by trusted backend code. Client rules cannot prove that a claimed sender is authorized unless they compare it with the authenticated UID and room membership.

Test member, non-member, signed-out, oversized message, forged sender, and attempted notification-write cases in the Emulator Suite. Deny access by default for paths not explicitly needed.

## 6. Cloud Function for message notifications

Create an event-driven Firestore trigger for new messages. The function should:

1. read the room and message from the event;
2. verify the message shape and room membership state as needed;
3. create notification records for eligible members, excluding the sender;
4. use deterministic notification IDs or an event-processing record to avoid duplicates;
5. finish all asynchronous work and log safe outcomes.

Firestore event delivery is at least once, so a function may be invoked more than once for an event. Design the side effect to be idempotent. For example, use a notification document ID derived from message ID and recipient UID so retrying writes the same document rather than creating duplicates.

Do not write a new message in the same collection from its own on-write trigger unless there is a clear loop guard. Writing to unrelated notification paths avoids a simple self-trigger cycle.

## 7. Send push notifications as a later enhancement

Start with in-app notification documents. If adding FCM, store installation tokens with their owner, remove invalid tokens, and send from a trusted server function using the Admin SDK. Never expose Admin credentials or let a client select arbitrary recipients.

Use App Check to help ensure requests come from legitimate app instances, alongside Authentication and rules. App Check does not replace user authorization.

## 8. Run locally and deploy safely

Use Authentication, Firestore, and Functions emulators for development. Seed two test users and a room, then verify real-time updates and function behavior. Deploy rules and functions to a test project first, inspect logs, then deploy production with a reviewed pipeline.

Monitor function failures, execution time, duplicate notification attempts, Firestore reads/writes, and client listener errors. Add bounded retries only when the operation is safe to repeat.

## 9. Exercises with answers

### Exercise 1

Why is a realtime listener limited to the newest 50 messages?

**Answer:** It limits initial reads and memory use. Older messages can be loaded with pagination when requested.

### Exercise 2

Can a client write directly to another user's notification collection?

**Answer:** No. Rules should deny client writes there; the trusted function creates notification records.

### Exercise 3

Why can the notification function run twice for one message?

**Answer:** Event delivery is at least once, so duplicate invocations are possible. Use an idempotent write keyed by message and recipient.

### Exercise 4

Does App Check prove that a user belongs to a room?

**Answer:** No. App Check helps attest the app instance. Authentication identifies the user, and Security Rules or trusted backend logic checks room membership.

### Exercise 5

What should happen to a room listener after sign-out?

**Answer:** Unsubscribe immediately and clear room-specific data so the next user cannot see stale content.

## 10. Solved challenge: private-room message flow

**Challenge:** Describe a safe end-to-end path for a member sending a message and notifying the other room members.

**Solution:**

    sign in and load only rooms the user is authorized to see
    subscribe to a limited message query and remove it on room exit/sign-out
    validate message length in UI and write senderId from the current UID
    rules verify membership, sender identity, allowed fields, and text bounds
    Firestore event function reads the message and eligible room members
    function creates deterministic per-recipient notification documents
    retries repeat the same writes without duplicates
    clients read only their own notifications and mark them read through an authorized operation
    monitor errors and test member/non-member access in emulators before release

## Chapter checklist

- [ ] Room membership is established through a trusted process.
- [ ] Rules validate room membership, sender identity, fields, and message bounds.
- [ ] Realtime listeners are limited and cleaned up on sign-out or navigation.
- [ ] Functions are idempotent and avoid event loops.
- [ ] Notifications are private and written by trusted code.
- [ ] Emulator tests, monitoring, and staged deployment are in place.

## References

- [Cloud Functions for Firebase](https://firebase.google.com/docs/functions)
