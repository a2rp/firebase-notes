# Chapter 111: Guided Project — Authentication, Database, Storage, and Hosting

## Project goal

Extend a profile app with Firebase Authentication, a Firestore profile document, a private profile image in Cloud Storage, and a hosted web interface. Learn how the pieces share a UID while each service enforces its own access rules.

## 1. Architecture and data ownership

Use this structure:

    Authentication user:
      uid, email, provider data

    Firestore:
      users/{uid}
        displayName
        photoPath
        updatedAt

    Storage:
      users/{uid}/profile/avatar.jpg

The UID connects the profile record and file to the signed-in account. Store a Storage path in Firestore rather than treating a permanent download URL as an authorization mechanism.

## 2. Create the project

Register a web app in Firebase, enable an Auth provider, create a Firestore database, enable Cloud Storage, and configure Hosting. Use a development project for this guided build. Configure billing and region choices deliberately before using a production project.

Initialize the web SDK once. Keep service initialization in a shared module so screens do not create duplicate app instances or listeners.

## 3. Sign up and create the profile

After a successful sign-up, use the returned authenticated user's UID to create a profile document. Validate the display name and store only fields the feature needs.

    const user = auth.currentUser;
    if (!user) throw new Error("Sign in first");
    const name = displayName.trim();
    if (name.length < 1 || name.length > 60) {
      throw new Error("Name must be 1 to 60 characters");
    }
    await setDoc(doc(db, "users", user.uid), {
      displayName: name,
      photoPath: null,
      updatedAt: serverTimestamp()
    });

Use Auth's email verification and password-reset flows as appropriate. Do not put passwords in Firestore.

## 4. Protect profile documents with Firestore Rules

Example rule that lets a user read and change only their own profile, restricts fields, and prevents changing the UID by changing the document path:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /users/{uid} {
          allow read: if request.auth != null && request.auth.uid == uid;
          allow create, update: if request.auth != null
            && request.auth.uid == uid
            && request.resource.data.keys().hasOnly(
              ['displayName', 'photoPath', 'updatedAt'])
            && request.resource.data.displayName is string
            && request.resource.data.displayName.size() > 0
            && request.resource.data.displayName.size() <= 60
            && (request.resource.data.photoPath == null
              || request.resource.data.photoPath
                == 'users/' + uid + '/profile/avatar.jpg');
          allow delete: if request.auth != null && request.auth.uid == uid;
        }
      }
    }

The example may need adjustment for partial updates and the exact timestamp validation used in your SDK. Verify syntax and behavior with emulator tests.

## 5. Upload an avatar safely

Before upload, check the selected file's size and allowed image types in the UI. These checks improve experience but do not replace Storage Rules. Generate a Storage path from the signed-in UID, not from a user-supplied account ID.

    const user = auth.currentUser;
    if (!user) throw new Error("Sign in first");
    const path = "users/" + user.uid + "/profile/avatar.jpg";
    await uploadBytes(ref(storage, path), file, {
      contentType: file.type
    });
    await updateDoc(doc(db, "users", user.uid), {
      photoPath: path,
      updatedAt: serverTimestamp()
    });

Treat content type as input to validate, not proof that the uploaded bytes are safe. For public-facing image processing, consider a trusted server pipeline that verifies and transforms files.

## 6. Protect Storage objects

Example Storage rule for a private avatar path with a size and image-type constraint:

    rules_version = '2';
    service firebase.storage {
      match /b/{bucket}/o {
        match /users/{uid}/profile/avatar.jpg {
          allow read, delete: if request.auth != null
            && request.auth.uid == uid;
          allow create, update: if request.auth != null
            && request.auth.uid == uid
            && request.resource.size < 5 * 1024 * 1024
            && request.resource.contentType.matches('image/.*');
        }
      }
    }

If profiles should be publicly viewable, design an explicit public-read policy and understand the effect of any download URLs you share. A private object path is not a substitute for correct rules.

## 7. Host the application

Build the production web assets, configure Hosting's public directory and rewrites if needed, then deploy to a preview channel first. Confirm the deployed app loads the intended Firebase project and that redirects, auth domains, and refresh routes work.

Never place Admin SDK credentials in browser bundles or Hosting static files. The web SDK is for client access and must be protected by Authentication and Security Rules.

## 8. Account deletion and cleanup

Deleting the Auth user does not automatically remove the Firestore profile or Storage image. Provide a trusted deletion workflow that verifies the requester and removes both records, handling retries and partial failure safely. A server-side workflow may be appropriate if it needs privileged cleanup.

## 9. Exercises with answers

### Exercise 1

Why use the same UID in the Firestore document path and Storage path?

**Answer:** It gives each service a stable ownership key that can be checked against the authenticated user's UID.

### Exercise 2

Can a client choose another user's UID in the upload path?

**Answer:** It should not, and Storage Rules must reject the path unless the path UID equals the authenticated UID.

### Exercise 3

Does a client-side file size check secure the bucket?

**Answer:** No. A modified client can skip it. Enforce size and type constraints in Storage Rules and validate content as appropriate.

### Exercise 4

What happens to a profile image when the Auth account is deleted?

**Answer:** The file remains unless a separate cleanup workflow deletes it.

### Exercise 5

Should an Admin SDK private key be included in the hosted JavaScript?

**Answer:** Never. Admin credentials belong only in trusted server environments; browser code is visible to users.

## 10. Solved challenge: profile lifecycle

**Challenge:** Design the flow from account creation through avatar replacement and account deletion.

**Solution:**

    create Auth account and verify the expected provider state
    create users/{uid} with validated profile fields
    allow database access only when the signed-in UID matches the path
    upload avatar only to the UID-derived path and enforce Storage constraints
    update Firestore with the Storage path only after successful upload
    on replacement, remove the prior object after the new upload succeeds
    on account deletion, remove profile and files with an idempotent trusted workflow
    test ownership with two accounts and verify Hosting uses the correct project

## Chapter checklist

- [ ] Authentication, Firestore, and Storage use one verified UID for ownership.
- [ ] Firestore and Storage Rules are independently restrictive.
- [ ] File checks exist in both UI and server-enforced rules.
- [ ] The browser bundle contains no Admin credentials.
- [ ] Account deletion removes records from all relevant services.
- [ ] Hosting preview and production targets are tested separately.

## References

- [Firebase documentation](https://firebase.google.com/docs)
