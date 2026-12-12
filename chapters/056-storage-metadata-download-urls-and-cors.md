# Chapter 056: Storage Metadata, Download URLs, and CORS

## What you will learn

Cloud Storage objects include system metadata and can include custom key/value metadata. This chapter shows how to read and update metadata, how download URLs differ from SDK object references, and why CORS matters for browser downloads.

## 1. System metadata

Common object metadata includes:

- `name` and `fullPath`: object name and complete path.
- `size`: object size in bytes.
- `contentType`: MIME type such as `image/jpeg`.
- `timeCreated` and `updated`: timestamps.
- `cacheControl`: caching behavior for HTTP responses.
- `contentDisposition`: how browsers should present the file.

Some metadata is read-only and some can be changed. Check the SDK reference for the exact writable properties. Do not treat metadata values as trusted user input merely because they came from Storage.

## 2. Read metadata

Use `getMetadata` on a Storage reference:

    import { getMetadata, ref } from "firebase/storage";
    import { storage } from "./firebase.js";

    const fileRef = ref(storage, "users/user-42/avatar.jpg");
    const metadata = await getMetadata(fileRef);

    console.log(metadata.name);
    console.log(metadata.fullPath);
    console.log(metadata.size);
    console.log(metadata.contentType);

The object may not exist, or the caller may not have permission. Catch errors and distinguish not-found from unauthorized access where the interface needs to respond differently.

## 3. Update metadata

Use `updateMetadata` to change specified metadata properties. Properties not included remain unchanged:

    import { ref, updateMetadata } from "firebase/storage";

    const fileRef = ref(storage, "public/guide.pdf");
    const updated = await updateMetadata(fileRef, {
      contentType: "application/pdf",
      cacheControl: "public,max-age=300"
    });

Setting a writable property to `null` removes that metadata property. Metadata changes do not change the file bytes. Replacing content requires an upload or rewrite workflow.

For private content, be cautious with public cache directives. A browser or intermediary cache may retain data longer than the application expects. Decide cache policy according to whether the object is public, how often it changes, and how sensitive it is.

## 4. Custom metadata

Upload-time custom metadata can store string values:

    const result = await uploadBytes(fileRef, file, {
      contentType: file.type,
      customMetadata: {
        ownerId: user.uid,
        category: "avatar"
      }
    });

Custom metadata is useful for small object-specific labels, but it is not a full database. If information needs querying, sorting, real-time synchronization, or relationships, store it in Firestore or Realtime Database and keep the object path as the link.

Do not store secrets or sensitive personal data in custom metadata. Metadata may be exposed with the object to identities that can read its metadata.

## 5. Object reference versus download URL

A `StorageReference` is an SDK object that points to a bucket and path. Operations through the SDK use the app's authentication and Storage Rules.

`getDownloadURL` returns an HTTPS URL:

    import { getDownloadURL, ref } from "firebase/storage";

    const fileRef = ref(storage, "public/guide.pdf");
    const downloadUrl = await getDownloadURL(fileRef);
    linkElement.href = downloadUrl;

This is convenient for an image tag, browser link, or sharing flow. Treat the URL as a bearer link: anyone who has it may be able to access the object while its download token remains valid. Avoid logging private URLs or putting them into public records. If access must follow the current user's identity, use authenticated SDK methods or a trusted backend pattern instead of distributing a long-lived link.

If a token is exposed, revoke or rotate the download token using appropriate tooling and update any application records that reference the URL. Test that the old URL no longer works as intended.

## 6. Direct SDK downloads

For browser code, `getBlob` returns a `Blob`:

    import { getBlob, ref } from "firebase/storage";

    const fileBlob = await getBlob(fileRef);
    const objectUrl = URL.createObjectURL(fileBlob);
    imageElement.src = objectUrl;

When the image is no longer needed:

    URL.revokeObjectURL(objectUrl);

Direct SDK methods such as `getBlob` or `getBytes` can provide finer-grained access through Firebase Security Rules, but they may require CORS configuration for browser use. Use a maximum download size when appropriate to avoid loading an unexpectedly large object into memory.

## 7. What CORS does

Cross-Origin Resource Sharing (CORS) controls whether a browser page from one origin can make certain requests to a resource on another origin. A direct SDK browser download may fail because the bucket does not allow the web app's origin and method.

Configure only the origins and methods the application needs. A production policy should normally list specific origins, such as the production site and a controlled development host, rather than allowing every origin with `*`.

Example policy shape:

    [
      {
        "origin": ["https://app.example.test"],
        "method": ["GET"],
        "maxAgeSeconds": 3600
      }
    ]

This is only an example shape. Apply CORS through the appropriate Cloud Storage administration tool and verify the exact fields supported by the current configuration method. CORS is not an authorization rule: it does not replace Firebase Storage Rules or IAM.

## 8. When to use each download approach

| Need | Approach to evaluate |
| --- | --- |
| Display a public image with a URL | `getDownloadURL` and an image element |
| Use Firebase Auth and Storage Rules for direct data access | `getBlob`/`getBytes` through the SDK, with required CORS setup |
| Download a large file without buffering all bytes in a browser | Browser/network or backend streaming approach suited to the use case |
| Share a file link with someone outside the app | Download URL only if bearer-link sharing is acceptable |
| Authorize every request against current application identity | SDK Rules access or a trusted backend that checks identity |

## 9. Common beginner mistakes

- **Treating custom metadata like a queryable database.** Store relational or searchable app data in a database.
- **Assuming metadata updates replace file bytes.** They only update metadata fields.
- **Using `public,max-age` for private files.** Cache policy can expose or retain data unexpectedly.
- **Treating a download URL as an identity check.** A URL can be copied and forwarded.
- **Configuring CORS as if it were authorization.** CORS controls browser cross-origin behavior; Rules and IAM control access.
- **Allowing every origin unnecessarily.** Restrict origins and methods to what the app needs.
- **Forgetting to revoke browser object URLs.** Call `URL.revokeObjectURL` after use.
- **Downloading large files fully into memory.** Use a transfer method appropriate to file size and runtime.

## Exercises with answers

### Exercise 1

Does `updateMetadata` change the file bytes?

**Answer:** No. It changes metadata properties. Replacing bytes requires a content upload or rewrite operation.

### Exercise 2

When is custom metadata a poor place to store app data?

**Answer:** When the data needs querying, sorting, relations, or synchronization. Use Firestore or Realtime Database for that and store the object path as a reference.

### Exercise 3

What is a download URL best treated as?

**Answer:** A bearer link that can be forwarded. Do not use possession of it as proof of identity.

### Exercise 4

Does a CORS allow-origin entry grant a user permission to read a private object?

**Answer:** No. CORS controls browser cross-origin requests. Storage Rules and IAM still determine authorization.

### Exercise 5

Why should a production CORS policy use specific origins where possible?

**Answer:** It limits which web origins can make cross-origin requests and avoids unnecessary exposure, though it still does not replace access rules.

## Coding challenge: private document metadata and download

Write a helper to retrieve metadata for a user's private PDF, verify its content type and size, then download via the SDK with a bounded maximum. Explain the security conditions needed.

### Sample solution

    async function getPrivatePdf(userId, fileId) {
      const fileRef = ref(storage, `users/${userId}/documents/${fileId}`);
      const metadata = await getMetadata(fileRef);

      if (metadata.contentType !== "application/pdf") {
        throw new Error("This object is not a PDF.");
      }
      if (metadata.size > 10 * 1024 * 1024) {
        throw new Error("This PDF is too large for this view.");
      }

      return getBlob(fileRef, 10 * 1024 * 1024);
    }

Storage Rules must verify that the authenticated caller may read the specified user's document. The path's `userId` parameter must come from trusted signed-in state or be independently checked by Rules. Configure CORS for the exact app origin if required by the direct browser download.

## Key takeaways

- Metadata describes an object; custom metadata should stay small and non-sensitive.
- Use a database for queryable application data and Storage for bytes.
- A download URL is a bearer link; an SDK reference uses authenticated Rules access.
- Direct browser downloads can require CORS, which is separate from authorization.
- Set deliberate cache policies and release temporary browser object URLs.

## References

- [Cloud Storage metadata](https://firebase.google.com/docs/storage/web/file-metadata)
