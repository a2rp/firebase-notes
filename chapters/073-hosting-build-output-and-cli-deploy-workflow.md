# Chapter 073: Hosting Build Output and CLI Deploy Workflow

Most modern web projects do not deploy their source files directly. A build tool transforms source code, bundles assets, and creates a production output directory. Firebase Hosting must publish that output directory, not your entire development project.

This chapter follows the workflow: inspect the project, build it, preview it, confirm the target, and deploy only Hosting.

## 1. Source files and build files

A frontend project often has a structure like this:

```text
web-app/
  src/
  public/
  package.json
  package-lock.json
  firebase.json
```

The `src` directory contains files used by developers. The build command creates an optimized output folder such as `dist` or `build`:

```text
web-app/
  dist/
    index.html
    assets/
      app-abc123.js
      app-def456.css
```

Only deploy the production output. It should contain everything the browser needs to load the site, but it should not contain source maps or private files unless you have deliberately chosen to publish them.

## 2. Find the correct build command and output path

Look at `package.json` scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

Run the build locally:

```sh
npm install
npm run build
```

Then inspect the generated files and confirm the actual output path. Do not assume every framework uses `dist`. Configure Hosting to the exact directory:

```json
{
  "hosting": {
    "public": "dist",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"]
  }
}
```

If your build produces `build/`, use that instead. If the output directory changes, update the config and test before deployment.

## 3. Build, preview, and deploy

For a repeatable manual release:

```sh
npm run build
firebase emulators:start --only hosting
firebase use
firebase deploy --only hosting
```

You can also use the Hosting CLI preview workflow to create a temporary URL before a live release. This is especially useful when another person needs to review the built page. Preview and production deploys should use the same build configuration so the reviewed output matches what you publish.

Before deploy, confirm:

1. The build command completed without errors.
2. The configured output directory exists and has a fresh `index.html`.
3. Asset paths are correct for the site root or configured subdirectory.
4. `firebase use` shows the intended project.
5. The Hosting target points at the correct site.
6. `firebase.json` does not include private files or overly broad routing rules.

Deploy only the intended resource:

```sh
firebase deploy --only hosting
```

For a project with multiple Hosting sites, make sure the target configuration matches the site you intend to update.

## 4. Use a small deployment script

You can combine build and deployment into an npm script:

```json
{
  "scripts": {
    "build": "vite build",
    "deploy:hosting": "npm run build && firebase deploy --only hosting"
  }
}
```

This shortens the command, but it does not confirm the active Firebase project. Add a release step that checks the selected alias or use an explicit project in automation. A script should fail if the build fails; the `&&` ensures deployment does not run after an unsuccessful build.

For a production release, you may prefer a two-step human-reviewed workflow: build and preview first, then deploy. Avoid a script that silently builds from the wrong branch or deploys to production without showing the target.

## 5. Common build and path failures

### Site shows an old version

Confirm you built after the last code edit, the correct output directory is configured, and the deploy command completed. Check the deployed site in a fresh browser session.

### Blank page with asset 404s

Inspect the browser's network panel and generated `index.html`. Check whether the build assumes a base path such as `/my-app/` while Hosting serves at `/`. Verify case-sensitive file names.

### Source code appears instead of app

You may have set `"public": "."` or pointed to the repository root. Configure only the build output folder. Review the generated deployment file list before releasing.

### Build output is missing

Run the framework's build command, read the error, and confirm the script's working directory. If the output directory is ignored or cleaned by another script, fix the order of commands.

### Environment values are wrong

Frontend build-time variables are inserted into public browser code. Never put private server credentials in client build variables. Use separate public config for each environment and secure backend secrets in Functions or another trusted service.

## 6. Check the actual deployed files

Do not rely only on a successful deploy message. Open the live URL and verify:

- Main page loads over HTTPS.
- CSS, JavaScript, fonts, and images return successfully.
- Client-side routes load directly if rewrites are configured.
- Firebase Auth domains and other environment settings match this project.
- No development banner, test key, or debug panel is visible.
- The browser console has no fatal errors.

If you use a custom domain, also test that host separately after DNS and certificate setup.

## 7. Exercises with answers

### Exercise 1: Pick the output directory

Your build command creates `release/site/index.html`. What should the Hosting `public` value be?

**Answer:** `"release/site"`, relative to the project directory where `firebase.json` is located.

### Exercise 2: Stop after a failed build

Why use `npm run build && firebase deploy --only hosting` instead of running deploy regardless of build result?

**Answer:** With `&&`, the deploy runs only when the build succeeds. Otherwise an old or incomplete output folder could be deployed.

### Exercise 3: Deployment says success but page is blank

Name two checks to make.

**Answer:** Confirm `firebase.json` points to the correct output directory and inspect browser console/network errors for missing assets or incorrect base paths.

### Exercise 4: Public build environment variable

Can a private API secret be stored in a frontend variable such as `VITE_PRIVATE_TOKEN`?

**Answer:** No. Build-time frontend variables are included in browser assets and can be read by users. Put secrets in trusted backend configuration.

### Exercise 5: Wrong project deploy

What command helps identify the active Firebase project before a manual deploy?

**Answer:** `firebase use` shows the selected project alias. You can also deploy with an explicit `--project` value.

## 8. Coding challenge with solution

**Challenge:** A web app outputs `dist/`. Create an npm script that builds first and deploys only Hosting, then provide a manual pre-deploy check.

**Solution:**

```json
{
  "scripts": {
    "build": "vite build",
    "deploy:hosting": "npm run build && firebase deploy --only hosting"
  }
}
```

Before running `npm run deploy:hosting`, execute `firebase use` and confirm the production or staging target intentionally. Then inspect that `dist/index.html` exists and contains the latest site version. For a release that requires review, use a preview channel before production.

## Chapter checklist

- I know where my framework writes production files.
- Hosting points to the build output, not the repository root.
- A failed build prevents the deploy step from running.
- I verify the active project, target, output files, and browser behavior.
- I keep private credentials out of client build assets.

## References

- [Deploy to Firebase Hosting](https://firebase.google.com/docs/hosting/quickstart)
