# Chapter 058: App Check and Secure Upload Patterns

Uploading a file is easy to demonstrate. Accepting files safely from real users takes more care. A secure upload design answers four questions:

1. Is this request coming from an authenticated user?
2. Is it coming from an app instance your project expects?
3. Is the user allowed to write to this exact object path?
4. Is the file within the limits and format your application accepts?

Firebase Authentication, App Check, and Cloud Storage Security Rules help answer different parts of this. They work together; none is a replacement for the others.

## 1. What App Check does

App Check helps a Firebase service distinguish requests from your registered app from requests made by scripts or unauthorized clients. A supported provider issues an App Check token, and the Firebase client SDK attaches it to supported requests. You can first observe request metrics, then turn on enforcement for Cloud Storage. Once enforcement is active, unverified requests to that product are rejected.

App Check does **not** identify a person, grant a user permission to a file, validate that an image is harmless, or stop every automated attack. Think of the layers this way:

| Layer | Main question |
| --- | --- |
| Authentication | Which signed-in account is making the request? |
| App Check | Does the request carry a valid app-attestation token? |
| Storage Security Rules | May this account read or write this object, and does the upload satisfy the rule? |
| Application/backend validation | Is the file content actually safe and suitable for the product? |

For example, a valid App Check token does not let user `u17` overwrite `users/u42/avatar.jpg` if the Storage Rules restrict users to their own folder.

## 2. Register and initialize App Check in a web app

Register the web app in the Firebase console's App Check area and configure a supported provider. For new web integrations, Firebase recommends the reCAPTCHA Enterprise provider. Initialize App Check early, before using Firebase products. The site key is a public client-side key; it is not a server secret.

```js
// firebase.js
import { initializeApp } from "firebase/app";
import {
  initializeAppCheck,
  ReCaptchaEnterpriseProvider,
} from "firebase/app-check";
import { getStorage } from "firebase/storage";

const app = initializeApp({
  apiKey: "YOUR_FIREBASE_WEB_API_KEY",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project",
  storageBucket: "your-project.firebasestorage.app",
  appId: "YOUR_WEB_APP_ID",
});

initializeAppCheck(app, {
  provider: new ReCaptchaEnterpriseProvider("YOUR_RECAPTCHA_ENTERPRISE_SITE_KEY"),
  isTokenAutoRefreshEnabled: true,
});

export const storage = getStorage(app);
```

Replace the example configuration with the values for your own Firebase web app. Keep the initialization order: create the Firebase app, initialize App Check, and only then use services such as Storage. If you create an App Check instance more than once for the same app, initialization can fail.

For local development, use the documented App Check debug provider and protect its debug token. Never ship a debug token in a production build or publish it in source control. A debug token is a development credential, not a production provider.

## 3. Use a predictable, private object path

Do not let a client choose an arbitrary bucket path. Build the path from the signed-in user's ID and a generated object ID. Keep the original filename as optional display metadata rather than trusting it as the storage path.

```js
import { ref, uploadBytesResumable } from "firebase/storage";
import { storage } from "./firebase.js";

export function uploadAvatar(user, file) {
  if (!user) throw new Error("Sign in before uploading.");
  if (!file) throw new Error("Choose a file first.");

  const maxBytes = 3 * 1024 * 1024;
  const allowedTypes = ["image/jpeg", "image/png", "image/webp"];

  // Client checks give fast feedback. Storage Rules must enforce limits too.
  if (file.size > maxBytes) throw new Error("Choose an image smaller than 3 MB.");
  if (!allowedTypes.includes(file.type)) throw new Error("Use a JPEG, PNG, or WebP image.");

  const objectId = crypto.randomUUID();
  const objectRef = ref(storage, `users/${user.uid}/avatars/${objectId}`);

  return uploadBytesResumable(objectRef, file, {
    contentType: file.type,
    customMetadata: { ownerUid: user.uid },
  });
}
```

The browser's `file.type` and the supplied `contentType` are metadata claims. They are useful for simple product rules, but they do not prove the bytes are a valid or safe image. For higher-risk uploads, process the content in a trusted backend before making it available to other users.

## 4. Enforce ownership and basic limits with Storage Rules

An example rule for user avatars:

```text
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /users/{userId}/avatars/{imageId} {
      allow read: if request.auth != null
                  && request.auth.uid == userId;

      allow create: if request.auth != null
                    && request.auth.uid == userId
                    && request.resource.size < 3 * 1024 * 1024
                    && request.resource.contentType.matches('image/(jpeg|png|webp)');

      // Keep avatar object IDs immutable. Upload a new ID to replace an image.
      allow update: if false;
      allow delete: if request.auth != null
                    && request.auth.uid == userId;
    }
  }
}
```

`create` applies when there is not yet an object at that path. Here, a user cannot overwrite an existing object but can delete their own object and upload a new one under a new ID. If your product needs replacement at a stable path, use an `update` rule that checks both the old object (`resource`) and the new object (`request.resource`) and test the behavior carefully. Never add a broad catch-all rule that accidentally grants public writes.

When you are first setting up App Check, inspect the Cloud Storage request metrics. Confirm that legitimate app versions and platforms are producing valid tokens, fix initialization problems, and then enable enforcement for Cloud Storage. Enforcement rejects unverified requests, so turning it on before checking your clients can interrupt uploads from older or misconfigured builds.

## 5. Add a trusted processing stage for untrusted files

For profile pictures in a small learning app, strict ownership rules and size/type limits may be an appropriate first version. For user documents, public sharing, or files that other people will download, use a more careful flow:

1. Upload to a private `incoming/{uid}/{uploadId}` path.
2. Apply Authentication, App Check, size limits, and narrow upload rules.
3. Record the upload as `pending` in a database document.
4. Have trusted server-side code inspect the actual file bytes, not only the extension or MIME metadata.
5. Reject, quarantine, or transform files that fail validation.
6. Mark accepted files as `ready` and allow reads only according to the product's sharing rules.
7. Remove abandoned incoming objects and stale database records.

Never expose a permanent administrative credential to the browser. Server code should use a narrowly scoped service identity, validate the caller and requested object, and avoid trusting a client-provided owner ID.

## 6. Common mistakes and troubleshooting

- **App Check token missing:** verify App Check initialization runs before Storage calls and that the right provider is registered for the app.
- **Uploads fail after enforcement:** review App Check metrics, app versions, domain/provider configuration, and local debug setup before changing Storage Rules.
- **A user can upload a file with a misleading extension:** extensions are names; validate content on a trusted server when the risk requires it.
- **Rules reject a valid image:** inspect the exact path, authenticated UID, byte size, and request `contentType`; the rule checks the request metadata.
- **A download URL becomes public to anyone who has it:** treat tokenized download URLs as bearer links. Do not publish them where access is meant to remain private; prefer authenticated reads through the SDK and rules where appropriate.
- **A client-side limit is bypassed:** repeat the important limits in server-enforced Storage Rules and, for deep content validation, trusted backend code.

## 7. Exercises with answers

### Exercise 1: Choose the security layer

A signed-in user tries to upload to another user's folder. Which layer should deny it?

**Answer:** Storage Security Rules should compare `request.auth.uid` with the `{userId}` path variable. App Check may establish that the request comes from an attested app, but it does not decide folder ownership.

### Exercise 2: Add a 10 MB maximum

Write the size condition for a maximum upload size of 10 MiB.

**Answer:** `request.resource.size < 10 * 1024 * 1024`. This is 10 mebibytes (10,485,760 bytes). Decide whether exactly 10 MiB should be accepted; if yes, use `<=`.

### Exercise 3: Why check twice?

Why check a selected file's size in JavaScript if Storage Rules also check size?

**Answer:** The client check gives the learner a quick, friendly message before a network request. It is not a security boundary because users can alter client code. The Storage Rule is the server-enforced limit.

### Exercise 4: Is a PNG MIME type proof of a PNG?

The browser reports `image/png`. Does that prove the uploaded bytes are a safe PNG?

**Answer:** No. It is metadata that can be incorrect or intentionally supplied. For sensitive workflows, inspect or decode the bytes in trusted server-side code and keep the file private until it passes.

### Exercise 5: Safe rollout order

Put these steps in a safe order: enable enforcement; initialize App Check; review request metrics.

**Answer:** Initialize App Check in supported clients, release or test those clients, review request metrics, resolve expected unverified traffic, then enable enforcement. Verify afterward that valid uploads still work.

## 8. Coding challenge with solution

**Challenge:** Implement an avatar upload helper that rejects missing users, files larger than 3 MiB, and non-JPEG/PNG/WebP files. Upload to a generated path under the user's own directory and return the resumable upload task.

**Solution:** The `uploadAvatar` function above meets the requirements. Its important properties are: it derives the path from `user.uid`, generates a unique object ID, gives immediate client-side feedback, and uses a resumable upload task. Pair it with matching Storage Rules; JavaScript checks alone cannot secure the bucket.

## Chapter checklist

- I can explain the separate roles of Authentication, App Check, and Storage Rules.
- I initialize App Check before calling Firebase Storage.
- I scope object paths to a verified user ID and use generated IDs.
- I enforce upload size, type metadata, ownership, and access in Storage Rules.
- I understand that MIME metadata is not a content safety scan.
- I monitor App Check metrics before enforcing it and keep debug credentials out of production.

## References

- [Firebase App Check](https://firebase.google.com/docs/app-check)
