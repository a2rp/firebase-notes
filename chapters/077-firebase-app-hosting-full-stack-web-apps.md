# Chapter 077: Firebase App Hosting for Full-Stack Web Apps

Firebase Hosting and Firebase App Hosting solve related but different problems. Classic Hosting is an excellent fit for static files and single-page apps. App Hosting is designed for modern framework apps that need server-side rendering, server routes, and a managed build-and-deploy pipeline.

## 1. What App Hosting manages

App Hosting connects a source repository to a backend and coordinates build and serving infrastructure. A typical flow is:

1. A commit reaches the configured live branch.
2. App Hosting checks out the repository and builds the application.
3. The build output is packaged and deployed to a managed runtime.
4. Requests are served through Google's load-balancing and CDN infrastructure.

This reduces manual server management, but it does not remove the need to understand your framework build, runtime settings, secrets, database access, or billing.

## 2. App Hosting versus classic Hosting

| Use case | Firebase Hosting | Firebase App Hosting |
| --- | --- | --- |
| Static HTML/CSS/JS | Strong fit | Usually unnecessary |
| Single-page app built to static files | Strong fit | Possible, but often more than needed |
| Server-rendered Next.js or Angular app | Can route to a backend, but requires more setup | Framework-aware option |
| Server routes and dynamic rendering | Requires a separate backend rewrite | Managed full-stack serving model |
| Deployment from GitHub commits | GitHub Actions integration available | GitHub-connected backend and rollouts |

Choose the simplest service that meets the app's runtime needs. A portfolio page built as static files usually does not need a server-rendered backend. A framework app that uses server rendering or server-only routes may benefit from App Hosting.

## 3. Framework support

App Hosting provides preconfigured build and deployment support for selected frameworks, including Next.js and Angular. Other frameworks may work if they produce the required App Hosting output format, often through a community adapter. Support varies by framework version and adapter, so check the current framework compatibility matrix before upgrading dependencies.

For Node.js projects, keep the lock file committed. App Hosting uses it to identify dependency versions and build reproducibly. A missing lock file can cause a build failure or unstable dependency resolution.

## 4. Create an App Hosting backend

Before setup, prepare:

- A Firebase project with billing configured as required by App Hosting.
- A GitHub repository containing the app.
- A supported framework and working local build.
- A committed lock file.
- The root directory that contains the app's `package.json`.

In the Firebase console, open App Hosting and create a backend. Connect the GitHub repository, choose the live branch, set the app root directory, select a primary region, and complete the prompts. If the app lives in a monorepo, choose the folder that contains its package manifest rather than the repository root.

The initial build and rollout may take several minutes. Inspect the build logs and backend status if the rollout fails. Do not confuse this pipeline with classic Hosting's `firebase deploy --only hosting`; they are different deployment workflows.

## 5. Choose a region

Choose the backend region with users, data services, and compliance needs in mind. A backend far from Firestore or other services can add latency and network transfer. A primary region is an architecture decision; moving later can involve a new backend and data/location considerations.

If the app accesses Firestore, Storage, or Functions, map each service's location and test the end-to-end latency. Do not infer that a region choice changes the location of an existing database or bucket.

## 6. Connect GitHub and deploy changes

App Hosting can automatically build and roll out commits from a selected branch. A safe workflow is:

1. Work on a feature branch.
2. Run linting, tests, and a production build locally or in CI.
3. Open a pull request and review the change.
4. Merge only after required checks pass.
5. Watch the App Hosting build and rollout status.
6. Test the live backend and monitor errors after the rollout.

Protect the deployment branch and use GitHub permissions carefully. A contributor able to merge into the live branch can cause a deployment. Store credentials in approved secret management and do not commit private values.

## 7. Dynamic rendering and Firebase services

Server-rendered pages can read data on the server before returning HTML. Server routes can also perform trusted backend work. Decide whether each operation belongs on the client or server:

- Client SDK + Security Rules: user-scoped operations that clients can safely perform.
- Server route: operations needing server-only credentials or custom server validation.
- Cloud Function: event-driven tasks, callable backend operations, or reusable APIs.

Server code must verify the user and authorize every request. Rendering a page on the server does not automatically make its data private or its route secure. Never expose Admin SDK credentials in client bundles.

## 8. App Hosting costs and controls

App Hosting requires billing configuration and uses managed build/runtime infrastructure. Costs may include builds, runtime compute, memory, networking, and connected Firebase services. The number of rollouts and the app's runtime behavior can affect spend.

Set budget alerts, review current product pricing, and monitor backend usage. A budget alert notifies you; it should not be assumed to hard-stop all usage. Reduce unnecessary builds, use practical runtime limits, and inspect server-side logs and metrics.

## 9. Common problems

- **Repository does not appear:** refresh the repository list, check GitHub app access, and confirm the correct organization permissions.
- **Build cannot find the app:** set the backend root directory to the app folder in a monorepo.
- **Build is not reproducible:** commit and update the correct lock file; avoid unpinned dependencies.
- **Unsupported framework version:** check App Hosting's current support schedule and adapter requirements.
- **A build succeeds but page fails:** inspect runtime logs, environment configuration, and server-only imports.
- **Unexpected spend:** review build frequency, runtime scaling, request volume, and connected services.
- **Secrets absent at runtime:** define and bind them using App Hosting's supported configuration instead of relying on local `.env` files.

## 10. Exercises with answers

### Exercise 1: Choose a hosting product

A site is a static HTML landing page with no server rendering. Which service is the simpler fit?

**Answer:** Classic Firebase Hosting is usually the simpler fit because it serves static files directly.

### Exercise 2: Monorepo app location

Your repository contains `apps/store/package.json` and `apps/admin/package.json`. What should the store backend's root directory point to?

**Answer:** `apps/store`, the directory containing the store app's package file and build scripts.

### Exercise 3: Runtime region

Does choosing an App Hosting region move your existing Firestore database there?

**Answer:** No. App Hosting's backend region and Firestore's database location are separate resources.

### Exercise 4: Branch permissions

Why protect the branch configured for automatic App Hosting deployment?

**Answer:** Changes merged into that branch can trigger a live rollout. Require appropriate review and checks to reduce accidental or unauthorized deployments.

### Exercise 5: Is server rendering automatically secure?

Does rendering a page on the server mean every visitor can safely receive all data loaded there?

**Answer:** No. The server must authenticate the request, authorize access, and avoid including private data in HTML or client-visible responses.

## 11. Coding challenge with solution

**Challenge:** Your team has a static docs site in `docs/` and a server-rendered Next.js app in `apps/shop/`. Choose a hosting service for each and outline the GitHub deployment configuration.

**Solution:**

- Deploy `docs/` with classic Firebase Hosting, configuring its generated output directory as Hosting's public root.
- Create an App Hosting backend connected to the repository for the Next.js application, and set its root directory to `apps/shop/`.
- Select the live branch and a compatible region for the app backend.
- Commit the shop app's lock file, configure secrets in the supported App Hosting configuration, and protect the live branch.
- Run tests and builds in pull requests before merge, then monitor the managed rollout.

## Chapter checklist

- I can explain when classic Hosting or App Hosting is a better fit.
- I understand App Hosting connects framework builds to a managed runtime.
- I configure the correct repository root, branch, and region.
- I protect the deployment branch and keep secrets out of Git.
- I authorize server-side data access and monitor runtime and build costs.

## References

- [Firebase App Hosting](https://firebase.google.com/docs/app-hosting)
