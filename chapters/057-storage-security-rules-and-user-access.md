# Chapter 057: Storage Security Rules and User Access

## What you will learn

Cloud Storage for Firebase Security Rules determine who can upload, read, update metadata, and delete objects. This chapter shows owner-based paths, size and content-type validation, public versus private files, and how to test access safely.

## 1. Storage needs its own rules

Firestore Rules do not protect Cloud Storage objects, and Storage Rules do not protect Firestore documents. A private profile image may require both:

- Firestore Rules protect the profile fields and stored object path.
- Storage Rules protect the object bytes and metadata.

Client-side checks such as hiding an upload button are not security controls. A user can call the SDK directly, so enforce permissions at the service boundary.

## 2. Basic rules structure

Storage Rules use a path-oriented structure:

    rules_version = '2';
    service firebase.storage {
      match /b/{bucket}/o {
        // Match object paths here.
      }
    }

The `{bucket}` wildcard represents the bucket. The `/o` path contains stored objects. Rules default to deny unless a matching rule allows the request.

## 3. Authenticate and match an owner path

Suppose users upload avatars beneath:

    users/{userId}/avatars/{fileName}

An owner check can compare the captured path user ID to the authenticated UID:

    match /users/{userId}/avatars/{fileName} {
      allow read: if request.auth != null
        && request.auth.uid == userId;
    }

For write operations, `request.resource` describes the new object metadata. `resource` describes the existing object. Deletes have no new resource, so create/update and delete conditions should be expressed separately.

## 4. Validate file size and content type

Example policy for user-owned image objects:

    rules_version = '2';
    service firebase.storage {
      match /b/{bucket}/o {
        match /users/{userId}/avatars/{fileName} {
          function isOwner() {
            return request.auth != null
              && request.auth.uid == userId;
          }

          function validImageUpload() {
            return request.resource.size < 5 * 1024 * 1024
              && request.resource.contentType.matches('image/(jpeg|png|webp)');
          }

          allow read: if isOwner();
          allow create: if isOwner() && validImageUpload();
          allow update: if isOwner() && validImageUpload();
          allow delete: if isOwner();
        }
      }
    }

This example limits size and accepts selected MIME types. A content type is metadata supplied with the upload and can be spoofed; for stronger validation, inspect file content in trusted backend code. Keep the allowed types and sizes aligned with the product and current Rules syntax.

If overwriting an existing avatar is not intended, remove or restrict `update`. If it is allowed, the rule above ensures the replacement also meets the size and content-type checks.

## 5. Public and private objects

Some objects are intentionally public, such as public catalog images. Others must be visible only to their owner or a group. Make public reads explicit and narrow:

    match /public-catalog/{fileName} {
      allow read: if true;
      allow write: if request.auth != null
        && request.auth.token.admin == true;
    }

This example assumes only a trusted server sets the admin custom claim. Do not let a client write its own role. Keep private uploads in a different path with separate rules so a broad public read does not accidentally cover user documents.

## 6. Restrict downloads, metadata, and deletion

`read` operations include downloading object data and retrieving metadata. A user who can read an object may be able to obtain metadata such as size, content type, and timestamps. Give access only if the product needs it.

Deletes should be a deliberate permission. Deleting the database record does not automatically delete the Storage object, and deleting the object does not automatically remove its database metadata. Build cleanup logic for both sides and handle partial failure.

## 7. Understand download URLs

Firebase download URLs can act like bearer links. Sharing a URL can allow access without the same interactive login flow as an SDK request evaluated with the current user's identity. Rules should still secure normal SDK object access, but avoid treating a copied download URL as private authorization. For sensitive data, prefer authenticated SDK access or a trusted backend and carefully manage/revoke tokens.

## 8. Validate data in both the client and Rules

Client validation catches mistakes early and gives a good message. Rules validation prevents disallowed client requests even if the UI is bypassed. Use both:

- Client: file picker accepts images, checks size, shows progress.
- Storage Rules: authenticate owner, restrict path, enforce size/content type.
- Backend if needed: inspect actual file bytes, scan for malware, transform image, or create trusted derivatives.

Do not trust filenames, extensions, custom metadata, or client MIME values as the only proof of content.

## 9. Test Storage Rules

Use the Storage Emulator and rules unit-testing tools to test:

- Owner can upload an allowed image under their path.
- Owner upload is denied when file is too large.
- Non-image MIME type is rejected.
- Another user cannot read or delete the object's path.
- Unauthenticated access is rejected for private paths.
- Public catalog reads work while public writes fail.
- Metadata changes and replacement uploads obey the intended rules.

Use a demo project and emulator rather than production files. Confirm the emulator loads the rules file from project configuration. Use non-admin test contexts for client requests; admin access bypasses rules.

## 10. Common beginner mistakes

- **Assuming Firestore Rules protect Storage objects.** Configure Storage Rules separately.
- **Allowing every signed-in user to access every file.** Match the owner or intended group.
- **Checking only the file extension.** Validate the request metadata and inspect higher-risk files server-side.
- **Forgetting delete behavior.** `request.resource` is absent on delete; write a separate delete condition.
- **Leaving public read at a parent path.** Parent grants can expose descendants; isolate public and private paths.
- **Trusting custom metadata as authority.** Clients can submit it; confirm authorization from path/auth or trusted backend state.
- **Treating download URLs like user-scoped permissions.** A bearer link can be shared.
- **Deleting the Firestore record but leaving the file.** Reconcile object and metadata cleanup.

## Exercises with answers

### Exercise 1

Which value should a user-owned Storage rule compare to the path's `userId`?

**Answer:** `request.auth.uid`, after first checking that `request.auth` is not null.

### Exercise 2

What does `request.resource.size` represent during an upload?

**Answer:** The size of the new object being proposed by the request.

### Exercise 3

Why should create/update and delete often have different rule conditions?

**Answer:** Uploads have a new resource with size and content type. Deletes have no `request.resource`, so the checks and allowed behavior differ.

### Exercise 4

Does an `.jpg` filename prove the uploaded file contains a valid JPEG?

**Answer:** No. Filenames and MIME metadata can be misleading. Rules can validate metadata, and trusted backend code can inspect bytes for stronger assurance.

### Exercise 5

Does deleting a Firestore document automatically delete the referenced Storage object?

**Answer:** No. Build explicit cleanup and reconciliation for object bytes and database metadata.

## Coding challenge: secure user documents

Write a rule policy for `/users/{uid}/documents/{fileId}` so only the owner can read/delete and upload PDFs up to a chosen size. Explain why an extension alone is insufficient.

### Sample solution

    rules_version = '2';
    service firebase.storage {
      match /b/{bucket}/o {
        match /users/{uid}/documents/{fileId} {
          function isOwner() {
            return request.auth != null && request.auth.uid == uid;
          }

          function validPdf() {
            return request.resource.size < 10 * 1024 * 1024
              && request.resource.contentType == 'application/pdf';
          }

          allow read: if isOwner();
          allow create, update: if isOwner() && validPdf();
          allow delete: if isOwner();
        }
      }
    }

The extension is just part of the object name and can be chosen by the client. The MIME type is also supplied as metadata, so high-risk document workflows should inspect file contents in trusted backend code. Test owner and non-owner cases in the Storage Emulator.

## Key takeaways

- Storage objects need their own Rules, separate from database Rules.
- Use authenticated path ownership and validate size and content type.
- Write separate conditions for upload, update, read, and delete as needed.
- Treat filenames and MIME types as untrusted; add backend inspection for higher risk.
- Test positive and negative cases in the emulator, and reconcile object/database cleanup.

## References

- [Cloud Storage Security Rules](https://firebase.google.com/docs/storage/security)
