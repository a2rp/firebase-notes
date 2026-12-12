# Chapter 076: Preview Channels, Rollbacks, and Release Workflow

A live deployment should be reviewed before users depend on it. Firebase Hosting preview channels create a temporary URL for a version of your site. Hosting also keeps release history so a previous working version can be served again if a release has a problem.

## 1. Use a preview channel

Build the site, then deploy it to a named channel:

```sh
npm run build
firebase hosting:channel:deploy feature-profile-page
```

The CLI prints a preview URL. Open it on desktop and mobile, test routes and assets, and share it with reviewers. To update the same preview channel after another build, run the command again with the same channel ID.

You can also open a channel from the CLI:

```sh
firebase hosting:channel:open feature-profile-page
```

Channel IDs cannot contain spaces. Use names that describe a change, such as `feature-search` or `staging-review`.

## 2. Preview URLs are public

A preview URL may be hard to guess, but it is still public. Anyone who has the URL can access the hosted content. Also, a preview app normally uses the real Firebase backend resources for the selected project, except for specific pinned function behavior. A preview site can therefore read or write real project data if its client code and rules allow it.

For safer reviews:

- Use a staging Firebase project with synthetic data.
- Do not put private information into preview content.
- Ensure Authentication and Security Rules are appropriate for the preview.
- Do not treat an unlisted URL as access control.
- Set channel expiration where appropriate.

## 3. Review checklist before live release

Use the preview to test behavior that a build-only check cannot catch:

1. Open the home page and direct-load nested routes.
2. Check CSS, images, JavaScript, fonts, and browser console errors.
3. Test sign-in and expected permissions using a staging account.
4. Try invalid input and denied access paths.
5. Confirm API rewrites and backend endpoints work.
6. Verify page titles, mobile layout, keyboard navigation, and loading states.
7. Confirm the preview does not expose development controls or secrets.

If the preview does not use the same project as production, test the production configuration through a controlled staging setup before release.

## 4. Promote the reviewed version

One release pattern is to deploy the tested preview version to the live channel by cloning it. This helps promote the exact static content and configuration that reviewers saw:

```sh
firebase hosting:clone SOURCE_SITE_ID:feature-profile-page TARGET_SITE_ID:live
```

Use the actual source and target site IDs. The source and target must be the intended Hosting sites. Cloning within the same site can point a new release to the same content version; cloning across sites or projects can create a new version and has different implications. Verify the CLI output and site mapping.

Another workflow is to build the reviewed commit again and deploy it to live:

```sh
npm run build
firebase use production
firebase deploy --only hosting
```

This can produce different output if dependencies, environment variables, or build inputs changed. Lock dependencies and record the commit/build version so you know exactly what was released.

## 5. Release history and rollback

Each Hosting deployment creates a release that points to a version of site content and configuration. In the Firebase console's Hosting release history, choose a previous release and select **Roll back** to serve that earlier version again. A rollback creates a new release pointing to the previous content; it does not erase the newer release history.

Before rolling back, identify the affected site and previous known-good release. Verify whether backend code or database rules changed as part of the same incident: rolling Hosting back does not automatically roll back every other Firebase product.

## 6. Preview channel maintenance

Preview channels can have expiration dates. Remove channels that are no longer needed, especially when they reference sensitive staging behavior or clutter the project. Deleting a channel deactivates its preview URL; associated versions are scheduled for cleanup according to Hosting behavior, while a version used by another release may remain.

CLI examples:

```sh
firebase hosting:channel:list
firebase hosting:channel:delete feature-profile-page
```

Use the current CLI help if options differ in your installed version. A preview deployment does not replace review of Security Rules, Functions, or database migrations.

## 7. GitHub pull request previews

Firebase Hosting can create or update preview URLs for GitHub pull requests through its GitHub integration. A typical workflow builds a branch and publishes a preview for review, then deploys to live after a merge. Keep deployment credentials in protected CI secrets or use a supported identity federation approach; do not commit a service account key.

Limit who can approve production deploys, select the correct Firebase project, and avoid exposing secrets in build logs. The CI workflow should fail when tests or builds fail, and it should provide the preview URL to reviewers.

## 8. Common release mistakes

- **Preview accidentally used production data:** preview URLs use real backend resources unless separately configured; use staging projects.
- **Wrong channel deployed:** verify the channel ID and Hosting site ID printed by the CLI.
- **Preview looked fine but production broke:** compare build variables, project config, rewrites, and secrets between environments.
- **Rollback did not fix the incident:** the problem may be in Functions, database rules, or data rather than static Hosting content.
- **Preview URL is still shared after feature removal:** delete or expire the channel.
- **Unexpected deployment after merge:** review GitHub workflow triggers and protected environments.

## 9. Exercises with answers

### Exercise 1: Is the preview private?

A preview URL contains a random string. Does that mean only your team can access it?

**Answer:** No. Anyone who knows the URL can access the preview. Do not use it as authorization.

### Exercise 2: Preview data safety

The preview uses the production Firebase project. What is the safest change before testing a new account workflow?

**Answer:** Use a staging project with synthetic data and appropriate rules, or carefully isolate the test account and operations. Do not assume preview traffic is isolated from production.

### Exercise 3: Rollback scope

Does rolling back a Hosting release restore Firestore Security Rules automatically?

**Answer:** No. Hosting rollback changes the served Hosting version. Other deployed products need their own rollback or redeployment plan.

### Exercise 4: Promote exact reviewed version

Why might cloning the preview version be safer than rebuilding from scratch for live?

**Answer:** Cloning can promote the exact content version and configuration reviewers tested, while a new build could differ due to changed dependencies or environment values.

### Exercise 5: Remove old preview

What happens when a preview channel is deleted?

**Answer:** Its preview URL is deactivated and its associated channel/releases are scheduled for deletion; versions shared with other releases may remain.

## 10. Coding challenge with solution

**Challenge:** Write a manual release sequence that builds the app, deploys a preview channel called `release-check`, opens it, and only then deploys Hosting to production.

**Solution:**

```sh
npm run build
firebase hosting:channel:deploy release-check
firebase hosting:channel:open release-check
# Review the returned preview URL before continuing.
firebase use production
firebase deploy --only hosting
```

In a real team, make the review step an explicit approval or protected CI environment. Confirm the preview project and the production project are correct. If the preview used a different environment, separately verify the production configuration.

## Chapter checklist

- I use preview channels for review and know they are publicly reachable.
- I keep preview backends separate from production when testing risky flows.
- I promote a known build and record which commit was released.
- I know how to inspect releases, roll back Hosting, and clean up channels.
- I understand that Hosting rollback does not roll back Functions, rules, or data.

## References

- [Firebase Hosting preview channels](https://firebase.google.com/docs/hosting/test-preview-deploy)
