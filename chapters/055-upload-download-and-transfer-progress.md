# Chapter 055: Upload, Download, and Transfer Progress

## What you will learn

This chapter uses the Firebase Web SDK to upload files to Cloud Storage, monitor progress, pause or cancel a transfer, and download content. It also covers input checks, user feedback, and safe file paths.

## 1. Select a file in the browser

An HTML file input lets a user choose a local file:

    <input id="photoInput" type="file" accept="image/*">

In JavaScript:

    const input = document.querySelector("#photoInput");
    const file = input.files?.[0];

If no file was chosen, `file` is undefined. The `accept` attribute helps the user choose a file but is not a security control. A user can bypass browser UI hints, so validate data in application code and enforce rules on the server.

## 2. Use a unique object path

Use a generated file ID rather than the original filename as the only identifier:

    import { ref, uploadBytesResumable } from "firebase/storage";
    import { storage } from "./firebase.js";

    const objectPath = `users/${user.uid}/uploads/${crypto.randomUUID()}`;
    const fileRef = ref(storage, objectPath);

Using a generated name avoids collisions and reduces exposure of private filenames. Keep the original name in custom metadata only if the product needs to display it, and treat it as untrusted text.

## 3. Basic upload with `uploadBytes`

For a small file or a simple upload flow, use `uploadBytes`:

    import { ref, uploadBytes } from "firebase/storage";

    const fileRef = ref(storage, `users/${user.uid}/uploads/${file.name}`);
    const result = await uploadBytes(fileRef, file, {
      contentType: file.type
    });
    console.log("Uploaded:", result.metadata.fullPath);

This returns a promise that resolves after upload completion. For a progress bar or pause/resume controls, use `uploadBytesResumable`.

## 4. Validate before starting

Example client-side checks:

    const allowedTypes = new Set(["image/jpeg", "image/png", "image/webp"]);
    const maxBytes = 5 * 1024 * 1024;

    if (!file) throw new Error("Choose a file first.");
    if (!allowedTypes.has(file.type)) {
      throw new Error("Choose a JPEG, PNG, or WebP image.");
    }
    if (file.size > maxBytes) {
      throw new Error("The image is too large.");
    }

These checks improve the user experience but are not enough for security. Browser MIME types and filenames can be misleading. Cloud Storage Rules should enforce a maximum size and allowed content type; higher-risk uploads may need trusted server-side file inspection.

## 5. Track resumable upload progress

    import { ref, uploadBytesResumable } from "firebase/storage";

    const task = uploadBytesResumable(fileRef, file, {
      contentType: file.type
    });

    const unsubscribe = task.on(
      "state_changed",
      (snapshot) => {
        const percent = snapshot.totalBytes === 0
          ? 0
          : Math.round(
              (snapshot.bytesTransferred / snapshot.totalBytes) * 100
            );

        showProgress(percent);
        showTransferState(snapshot.state);
      },
      (error) => {
        showUploadError(error);
      },
      async () => {
        showProgress(100);
        showUploadComplete(task.snapshot.ref.fullPath);
      }
    );

`bytesTransferred` is how many bytes have transferred in the current task snapshot; `totalBytes` is the expected total. The task emits progress and state updates. On successful completion, the task snapshot contains the final object reference and metadata.

The listener's unsubscribe function stops the observer. It does not cancel the upload itself.

## 6. Pause, resume, and cancel

The upload task can be controlled:

    task.pause();
    task.resume();
    task.cancel();

Pause and resume produce state changes that can update the interface. Canceling ends the task with a cancellation error. A resumable upload task should not be assumed to survive closing and reopening a browser tab; if an app needs cross-session recovery, implement and test a supported session-resume design.

## 7. Retrieve a download URL

After upload, get a URL to render or share the object:

    import { getDownloadURL } from "firebase/storage";

    const url = await getDownloadURL(task.snapshot.ref);
    imageElement.src = url;

A download URL is convenient, but treat it as a bearer link. Someone who obtains it may be able to access the object according to the URL's token behavior. Do not place sensitive download URLs in public posts or logs. For identity-controlled access, use SDK downloads that are evaluated against Firebase Authentication and Storage Rules, or a trusted backend that authorizes access.

## 8. Download through the SDK

For browser code, `getBlob` downloads data through the SDK:

    import { getBlob, ref } from "firebase/storage";

    const protectedRef = ref(storage, objectPath);
    const blob = await getBlob(protectedRef);
    const localUrl = URL.createObjectURL(blob);
    imageElement.src = localUrl;

When the component no longer needs the object URL, release it:

    URL.revokeObjectURL(localUrl);

SDK download methods are subject to the user's Storage Rules. `getBlob` and `getBytes` may require CORS configuration for the browser origin, depending on the access path and bucket setup. Do not download a huge file into memory if a streaming or browser URL workflow is more appropriate.

## 9. Save file metadata with the application record

After upload completes, save the storage path and useful metadata to Firestore:

    await setDoc(doc(db, "users", user.uid, "uploads", fileId), {
      storagePath: task.snapshot.ref.fullPath,
      originalName: file.name,
      contentType: task.snapshot.metadata.contentType,
      size: task.snapshot.metadata.size,
      createdAt: serverTimestamp()
    });

If the metadata write fails after the object upload succeeds, the object can become an orphan. Handle partial success with a cleanup or retry strategy. For important uploads, consider a trusted backend workflow or a reconciliation job that finds objects without database records.

## 10. Handle common upload failures

Typical failure categories include:

- Permission denied by Storage Rules.
- Network interruption or timeout.
- The user canceled the task.
- Invalid path or object metadata.
- Bucket or project configuration errors.
- A file exceeding size or application policy.

Show friendly messages and log enough diagnostic context for developers without logging secret URLs or private file contents. A retry should use a deliberate path policy so an accidental retry does not overwrite a different file.

## 11. Common beginner mistakes

- **Trusting the `accept` attribute.** It is only a picker hint.
- **Using the original name as a unique path.** Collisions and unsafe characters can cause problems.
- **Displaying 100% before completion callback.** Wait for the task to finish successfully.
- **Treating observer unsubscribe as upload cancellation.** Use `task.cancel()` to cancel the upload.
- **Assuming a task survives a page reload.** Design resumable recovery separately if required.
- **Publishing a download URL for a private file.** A URL can be forwarded; use authenticated access where needed.
- **Saving Firestore metadata before confirming the object exists.** Sequence operations and reconcile partial failures.
- **Relying only on client MIME checks.** Enforce size and content type in Storage Rules and inspect risky files server-side.

## Exercises with answers

### Exercise 1

Which upload method is appropriate when you need progress and pause/resume controls?

**Answer:** `uploadBytesResumable`, which returns a task with state events and control methods.

### Exercise 2

Does the HTML `accept="image/*"` attribute prevent a malicious client from uploading a non-image?

**Answer:** No. It guides the file picker. Enforce allowed content types and size in Storage Rules, and perform deeper inspection when required.

### Exercise 3

What is the difference between calling the task observer's unsubscribe function and `task.cancel()`?

**Answer:** Unsubscribe stops receiving observer callbacks. `task.cancel()` cancels the upload operation.

### Exercise 4

Why should a download URL be treated carefully?

**Answer:** It can function as a bearer link; someone who obtains it may access the object. Avoid sharing or logging private URLs.

### Exercise 5

What can happen if the file upload succeeds but writing its Firestore metadata fails?

**Answer:** The object may be orphaned. Retry metadata safely or run cleanup/reconciliation logic.

## Coding challenge: upload a private profile image

Write a function that validates an image file's type and size, uploads it with progress, and returns the object path after success. It must surface errors and never return success before completion.

### Sample solution

    async function uploadAvatar(file, userId, onProgress) {
      if (!file || !userId) throw new Error("File and user are required.");

      const allowed = new Set(["image/jpeg", "image/png", "image/webp"]);
      if (!allowed.has(file.type)) throw new Error("Unsupported image type.");
      if (file.size > 5 * 1024 * 1024) throw new Error("Image is too large.");

      const path = `users/${userId}/avatars/${crypto.randomUUID()}`;
      const task = uploadBytesResumable(ref(storage, path), file, {
        contentType: file.type
      });

      await new Promise((resolve, reject) => {
        task.on("state_changed", (snapshot) => {
          const value = snapshot.totalBytes
            ? snapshot.bytesTransferred / snapshot.totalBytes
            : 0;
          onProgress?.(value);
        }, reject, resolve);
      });

      return task.snapshot.ref.fullPath;
    }

Storage Rules must independently require the caller's UID to match `userId`, enforce the allowed content type and size, and deny unexpected paths. The MIME-type check in this function improves the interface but is not the security boundary.

## Key takeaways

- Use unique object paths and validate files before upload.
- Use `uploadBytesResumable` to track progress and control a transfer.
- Wait for task completion before declaring success.
- Download URLs are convenient but should be treated as bearer links.
- Coordinate object uploads with database metadata and clean up partial failures.

## References

- [Upload files with Cloud Storage](https://firebase.google.com/docs/storage/web/upload-files)
