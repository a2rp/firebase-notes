# Chapter 072: Firebase Hosting for Static Sites and Deployments

Firebase Hosting serves website files such as HTML, CSS, JavaScript, images, and fonts. It distributes static content through a global content delivery network and provides HTTPS for Firebase Hosting domains. It is a good fit for static sites and many single-page apps.

For full-stack framework applications that require server rendering, evaluate Firebase App Hosting. Classic Firebase Hosting can also route selected requests to supported backend services, which later chapters cover.

## 1. What is a static site?

A static site is a set of files that a server returns to a browser. The files can still contain JavaScript that makes the page interactive or calls Firebase services. “Static” describes how the site files are served; it does not mean the page cannot change.

Example project:

```text
my-site/
  public/
    index.html
    styles.css
    app.js
    images/
      logo.svg
  firebase.json
  .firebaserc
```

The `public` directory contains the files Hosting will publish. Never put private keys, local database dumps, `.env` files, or server-only credentials in this folder.

## 2. Install the Firebase CLI and initialize Hosting

Install the CLI if it is not already available, sign in, and work from your site's root directory:

```sh
npm install -g firebase-tools
firebase login
firebase init hosting
```

Initialization asks you to select a Firebase project, choose the public directory, and configure a site. The CLI creates or updates `firebase.json` and `.firebaserc`. For projects created after October 15, 2026, Firebase no longer creates a default Hosting site automatically at project creation; the CLI may ask you to create or select a Hosting site during setup.

Choose a one-page app rewrite only if your app uses client-side routing and needs unknown paths to serve the app shell. Do not enable a broad rewrite blindly if you need normal 404 behavior for a multi-page site.

## 3. Understand the Hosting configuration

A minimal `firebase.json` can look like this:

```json
{
  "hosting": {
    "public": "public",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ]
  }
}
```

The `public` value is the directory whose contents get deployed. If a build tool produces output in `dist`, configure `"public": "dist"` after the build succeeds. The `ignore` list prevents selected files from being uploaded; review it so important assets are not omitted and private files are not included accidentally.

For a basic site, add an `index.html` to the configured directory:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>My Firebase Site</title>
    <link rel="stylesheet" href="/styles.css">
  </head>
  <body>
    <main>
      <h1>My first hosted page</h1>
      <p>This page is served from Firebase Hosting.</p>
    </main>
    <script type="module" src="/app.js"></script>
  </body>
</html>
```

## 4. Preview locally before deploying

Use the Firebase emulators to view Hosting content locally and, when needed, connect it to local Firebase emulators. A local preview catches missing assets, incorrect paths, and routing problems without changing the live site.

```sh
firebase emulators:start --only hosting
```

Open the local URL shown in the terminal. Test a fresh load, nested route, mobile width, and browser console. For framework builds, run the build command first and make sure `firebase.json` points to the actual output directory.

## 5. Deploy Hosting content

Choose the correct Firebase project and deploy only Hosting:

```sh
firebase use
firebase deploy --only hosting
```

The CLI reports the site's deployed URL. Firebase Hosting commonly serves a site on project subdomains such as `PROJECT_ID.web.app` and `PROJECT_ID.firebaseapp.com`, or on a configured custom domain. Use the URL printed for your site rather than guessing a site ID.

Deploying with `--only hosting` limits the deployment to Hosting resources. It does not deploy Functions, Firestore rules, or Storage rules. This is helpful when the change only updates the website.

## 6. Multiple sites and targets

A Firebase project can host multiple Hosting sites. For example, the main product and documentation website can have separate site IDs. Use CLI targets to give them readable names and keep configuration explicit.

```sh
firebase hosting:sites:create docs-site-id
firebase target:apply hosting docs docs-site-id
```

Then use a target in `firebase.json`:

```json
{
  "hosting": {
    "target": "docs",
    "public": "docs-dist"
  }
}
```

Project aliases in `.firebaserc` help distinguish development, staging, and production. Review the target and public directory before every deploy; deploying the wrong directory can publish the wrong files.

## 7. Hosting and Firebase client configuration

Hosting only serves your files. If the page uses Firebase Authentication, Firestore, or other client SDKs, initialize those SDKs with the correct Firebase web app configuration. Firebase client configuration is not a substitute for Security Rules, Authentication, or App Check. Do not place Admin SDK credentials in the client bundle.

If the page includes user-specific data, test it with Security Rules and Authentication. A file being served over HTTPS does not make its database access rules correct.

## 8. Common deployment problems

- **404 after deploy:** check that the configured public directory exists and contains `index.html` or the requested file.
- **CSS or images missing:** verify paths relative to the site root and check case sensitivity; local Windows filesystems may hide casing mistakes that fail in deployment.
- **Blank page after build:** deploy the build output directory, not the source folder, and inspect browser console errors.
- **Wrong site or project:** run `firebase use` and inspect `.firebaserc` and Hosting targets before deploying.
- **A private file was published:** remove it from the deployed directory, rotate any exposed credentials, and review repository/deployment history. Removing the current file alone does not revoke a credential.
- **SPA route returns 404:** add a deliberate rewrite to the app entry point, and test that actual static files still load normally.

## 9. Exercises with answers

### Exercise 1: Pick the public directory

A build tool places production files in `dist/`. What should the Hosting `public` field contain?

**Answer:** `"dist"`, assuming the build completes into that directory and it contains the files intended for publication.

### Exercise 2: What does Hosting deploy?

Does `firebase deploy --only hosting` also deploy Cloud Functions?

**Answer:** No. It deploys Hosting content and configuration only.

### Exercise 3: One-page routing

Your React app handles `/settings` in the browser, but opening that URL directly returns a Hosting 404. What configuration concept should you examine?

**Answer:** A Hosting rewrite from app routes to the SPA entry point, usually `index.html`, with the rule scoped and tested so real static files keep working.

### Exercise 4: Is a client API key a password?

Should you hide Firebase web configuration by putting it in a server service-account file?

**Answer:** No. Web app config is used by the client and is not a replacement for security. Protect data with Security Rules, Authentication, App Check, and server authorization; keep service account keys private.

### Exercise 5: Project selection

What should you verify immediately before a live Hosting deployment?

**Answer:** The active Firebase project, site target, configured public directory, and the build output. A staging preview is a useful extra check.

## 10. Coding challenge with solution

**Challenge:** A site build produces `dist/`. Configure Hosting to publish that directory, ignore hidden files and dependencies, and provide the deploy command.

**Solution:**

```json
{
  "hosting": {
    "public": "dist",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"]
  }
}
```

Build first, then deploy:

```sh
npm run build
firebase deploy --only hosting
```

Check that `dist/index.html` and all required assets exist before deploying. Verify the active project with `firebase use`.

## Chapter checklist

- I understand Hosting's public directory and static files.
- I initialize Hosting and check `firebase.json` and `.firebaserc`.
- I preview locally, verify the project/site target, and deploy only intended resources.
- I know a Hosting URL does not replace Firebase data security.
- I keep secrets and private build files out of the published directory.

## References

- [Firebase Hosting](https://firebase.google.com/docs/hosting)
