# Chapter 050: Realtime Database Security Rules and Validation

## What you will learn

Realtime Database Rules control client read/write access, validate proposed data, and declare query indexes. This chapter introduces `.read`, `.write`, `.validate`, authentication, ownership, and safe emulator testing.

## 1. Rules are JSON that describes paths

Realtime Database Security Rules are expressions stored in a JSON-shaped rules document. The structure mirrors database paths. A simple rules file might look like:

    {
      "rules": {
        ".read": false,
        ".write": false
      }
    }

This denies access by default. Add narrow permissions at the paths the app needs instead of opening the entire database.

## 2. The three main rule types

- `.read` decides whether a client may read a path.
- `.write` decides whether a client may write a path.
- `.validate` checks the shape and value of proposed non-null data after a write is authorized.

Unlike `.read` and `.write`, `.validate` does not cascade as an access grant. Each relevant non-null field should pass validation. Validation rules are ignored when deleting data, so deletion authorization belongs in `.write`.

## 3. Rule variables

Common variables include:

- `auth`: authenticated caller information, or null when unauthenticated.
- `data`: existing data before the operation.
- `newData`: the merged result if the write succeeds.
- `root`: the database root before the operation.

For a partial update, `newData` represents the combined value after applying the update and existing data. This helps validate the final record, not merely the fields included in a patch.

## 4. Owner-only task rules

Suppose tasks are stored at `/tasks/{taskId}` and every task has an `ownerId`. Example rules:

    {
      "rules": {
        "tasks": {
          "$taskId": {
            ".read": "auth != null && data.child('ownerId').val() === auth.uid",
            ".write": "auth != null && ((!data.exists() && newData.child('ownerId').val() === auth.uid) || (data.exists() && data.child('ownerId').val() === auth.uid && (!newData.exists() || newData.child('ownerId').val() === auth.uid)))",
            ".validate": "newData.hasChildren(['ownerId', 'title', 'done'])",
            "ownerId": {
              ".validate": "newData.isString() && newData.val() === auth.uid"
            },
            "title": {
              ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 200"
            },
            "done": {
              ".validate": "newData.isBoolean()"
            },
            "$other": {
              ".validate": false
            }
          }
        }
      }
    }

The read rule checks the existing record's owner. The write rule permits a signed-in user to create a record owned by themselves, update their own record without changing its owner, or delete their own record. The `!newData.exists()` branch handles deletion explicitly. For clearer separation, production rules can define distinct paths or conditions when create, update, and delete need different policies.

The validation checks required children, types, and title length. `$other` rejects unexpected child fields. Review how null values and partial writes behave under your schema and test every operation against the emulator.

## 5. Separate create, update, and delete policies

Rules can use `data.exists()` and `newData.exists()` to distinguish record creation, update, and deletion. A simplified write condition can be structured conceptually as:

    create: no existing record and incoming owner is caller
    update: existing owner is caller and new owner stays the same
    delete: existing owner is caller and incoming record is removed

In RTDB rules, these are expressions inside `.write`, not separate named operation statements. For example, a delete branch can check `!newData.exists()` while still verifying `data.child('ownerId').val() === auth.uid`.

Do not rely on `.validate` to block a delete: validation is not run for null new data.

## 6. Why broad parent grants are dangerous

Read/write permissions granted at a parent apply to descendants. A narrow child rule cannot revoke a permission already granted by an ancestor. Therefore, avoid:

    ".read": "auth != null",
    ".write": "auth != null"

at the database root unless every signed-in user should access every path. Put permissions at the narrowest practical path and review the entire ancestor chain.

## 7. Validate incoming values

Use `.validate` to enforce expected types and ranges. Example for a rating:

    "rating": {
      ".validate": "newData.isNumber() && newData.val() >= 1 && newData.val() <= 5"
    }

Example for required message fields and bounded text:

    ".validate": "newData.hasChildren(['senderId', 'text', 'sentAt'])",
    "senderId": { ".validate": "newData.isString() && newData.val() === auth.uid" },
    "text": { ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 1000" },
    "sentAt": { ".validate": "newData.isNumber()" },
    "$other": { ".validate": false }

Rules should validate identity and shape even if the client form already validates them. Client validation improves user experience; server-evaluated rules are the permission boundary for SDK clients.

## 8. Query rules and query-aware access

RTDB Rules can use query information in some authorization conditions. The app's query and the rule should be designed together. Do not assume that requesting a limited query automatically grants permission or that the database silently filters private items.

For example, if a path is only readable when a query orders and limits data in a permitted way, the rule can inspect the request's query constraints. Confirm the exact supported query variables and test the request. Later chapters show emulator-driven rules tests.

## 9. `.indexOn` is not permission

The `.indexOn` declaration helps the server execute known queries efficiently:

    {
      "rules": {
        "messages": {
          "$roomId": {
            ".indexOn": ["sentAt"]
          }
        }
      }
    }

It does not allow reads or writes. Define `.read` and `.write` separately, and use `.validate` for input shape.

## 10. Common beginner mistakes

- **Setting root read/write to true for convenience.** This can expose and alter every record.
- **Confusing `.validate` with `.write`.** Validation only runs after access is granted and is skipped for deletes.
- **Assuming child rules can override a parent grant.** Access grants cascade downward.
- **Checking only the incoming owner.** Also check the existing owner on updates and deletes.
- **Forgetting `$other` when unknown fields are forbidden.** An unmatched field may otherwise be accepted if other conditions pass.
- **Thinking `.indexOn` secures data.** It only helps query performance.
- **Relying only on client form validation.** Rules must validate untrusted client writes.
- **Skipping emulator tests.** Test allowed and denied operations before deployment.

## Exercises with answers

### Exercise 1

What is the difference between `.write` and `.validate`?

**Answer:** `.write` grants or denies the write operation. `.validate` checks the proposed non-null data shape after a write is authorized.

### Exercise 2

Does `.validate` run when a client deletes a node by writing null?

**Answer:** No. Validation rules are ignored for deletion, so deletion permissions must be controlled by `.write`.

### Exercise 3

If a parent path grants `.read`, can a child rule deny that same read?

**Answer:** No. Parent access grants cascade to descendants; a narrower child rule cannot revoke a grant from an ancestor.

### Exercise 4

What is `newData` during a partial update?

**Answer:** It represents the resulting merged value after applying the update to existing data.

### Exercise 5

Does adding `.indexOn` allow a client to read that field?

**Answer:** No. It configures indexing for query performance. Read access still needs an applicable `.read` rule.

## Coding challenge: secure a private message node

Design RTDB rules so a signed-in user can create a message only with their own UID as `senderId`, and message text must be nonempty and at most 500 characters. Only members of a room may read its messages. Show the permission and validation approach.

### Sample solution outline

    {
      "rules": {
        "roomMembers": {
          "$roomId": {
            "$uid": { ".read": false, ".write": false }
          }
        },
        "messages": {
          "$roomId": {
            "$messageId": {
              ".read": "auth != null && root.child('roomMembers').child($roomId).child(auth.uid).val() === true",
              ".write": "auth != null && ((!data.exists() && newData.child('senderId').val() === auth.uid) || (data.exists() && data.child('senderId').val() === auth.uid))",
              ".validate": "newData.hasChildren(['senderId', 'text'])",
              "senderId": { ".validate": "newData.isString() && newData.val() === auth.uid" },
              "text": { ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 500" },
              "$other": { ".validate": false }
            }
          }
        }
      }
    }

This outline requires careful delete handling because validation does not run on null. Make write permissions explicitly cover allowed create, update, and delete cases. Protect membership writes separately so users cannot add themselves to rooms. Test every case in the RTDB emulator before deploying.

## Key takeaways

- RTDB Rules mirror the JSON path tree and deny by default.
- `.read` and `.write` control access; `.validate` checks authorized non-null writes.
- `data` is old state and `newData` is the proposed merged state.
- Parent grants cascade, so keep permissions narrow.
- `.indexOn` improves query performance but does not grant access.

## References

- [Realtime Database Security Rules](https://firebase.google.com/docs/database/security)
