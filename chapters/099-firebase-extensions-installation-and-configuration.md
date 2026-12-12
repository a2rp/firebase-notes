# Chapter 099: Firebase Extensions Installation and Configuration

## What you will learn

Firebase Extensions package reusable backend workflows with triggers, configuration parameters, permissions, and documentation. This chapter teaches how to evaluate, install, test, update, and remove an extension safely.

## 1. What an Extension contains

An Extension is a reusable integration that installs resources such as Cloud Functions and connects them to Firebase or Google Cloud services. It can listen for events, call APIs, transform data, or automate a workflow.

Before installing, inspect:

- what the extension does and which events it handles;
- which Google APIs and services it enables;
- what IAM roles and resources it creates;
- what parameters and secrets it requires;
- whether billing is required and which services may incur charges;
- what data it reads, writes, or sends to third parties.

Installing is not necessarily free to operate. Extensions require the Blaze plan, and their Cloud resources/API usage may incur charges. Review current pricing and set budget alerts before production use.

## 2. Choose an extension and environment

Start in a development or test Firebase project. Do not first install an unfamiliar extension in production. Use the CLI to inspect details where appropriate:

```powershell
firebase ext:info PUBLISHER_ID/EXTENSION_ID
```

The publisher and extension identifier are shown in the extension listing. Read the pre-install and post-install instructions, then test with synthetic data.

## 3. Configure an instance

An extension instance is one installed copy of an extension. The instance ID identifies it within the project. Parameters are configuration values such as a source collection, destination bucket, schedule, or provider credential. A project can install multiple instances with separate configuration.

Example configuration plan:

```text
Instance ID: resize-profile-images
Source: uploads/profile-images
Output: generated/profile-thumbnails
Maximum image width: 320
Secret: stored using the supported secret mechanism, not committed to source
```

Use least-privilege service access. Provide only the permissions and data scope required for the workflow. Do not paste secret credentials into a public repository or ordinary logs.

## 4. Install and manage with the CLI

Firebase CLI can manage extension instances. Exact interactive prompts and options depend on the CLI version. Examples of command shapes include:

```powershell
firebase ext:install PUBLISHER_ID/EXTENSION_ID
firebase ext:list
```

For repeatable team configuration, Firebase supports an extensions manifest and local configuration workflow. Treat configuration files as source-controlled infrastructure, but keep secret values in the approved secret store or protected environment mechanism.

Deploying a manifest may affect instances that are not listed, depending on the confirmation and command behavior. Review the planned changes before accepting deletion or replacement.

## 5. Test triggers and backfills

An extension may react to Firestore writes, Storage uploads, schedules, or other triggers. Verify:

1. A valid event triggers the expected action.
2. Invalid/missing input is handled safely.
3. Retries do not create duplicate side effects.
4. Permissions restrict the function to required resources.
5. Large backfills are bounded, monitored, and cost-aware.
6. Logs do not expose user secrets or private content.

Some emulator workflows may still make calls to third-party or non-emulated Google APIs. Do not assume an emulator run is fully isolated; inspect the extension's behavior and use test credentials.

## 6. Update, reconfigure, and uninstall

An update can replace extension-specific logic and may add/change parameters or resources. Read the release notes and compare configuration before applying it. Reconfiguration changes future trigger behavior but does not automatically rewrite artifacts the extension already created.

Uninstalling removes extension-specific resources such as its service account and functions, but it may leave data/artifacts created by the extension and shared resources such as a database or bucket. Plan data cleanup separately.

As of the official Firebase release information available in December 2026, Firebase has announced that after **March 31, 2027**, console/CLI management actions for certain installed Extensions will no longer be available, and publishers can migrate extension logic to Cloud Functions. Check the current Firebase release notice and your installed extension's migration path before relying on long-term manageability.

## 7. Monitor the instance

After install, check:

- instance status and parameter values;
- created functions/resources and service-account permissions;
- invocation count, errors, retries, and latency;
- resource usage and billing;
- output data quality and downstream effects.

Set alerts and budgets. An extension is code running in your project; treat it like a dependency you must inventory, update, and monitor.

## 8. Common mistakes

- Installing in production without understanding permissions or costs.
- Treating an extension as a black box and never reading its code/behavior description.
- Giving broad project permissions when a narrower scope is possible.
- Storing secrets in a manifest or source control.
- Assuming uninstall deletes every artifact the extension ever created.
- Updating without checking parameter or resource changes.
- Running a backfill without rate/cost limits.
- Assuming emulators prevent every external API call.

## 9. Exercises with answers

### Exercise 1

Does installing an extension guarantee that all operation is free?

**Answer:** No. Installation may be free, but the Blaze plan and underlying service usage can create charges. Review current costs and set budgets/alerts.

### Exercise 2

Why use a separate instance ID for two different image-processing configurations?

**Answer:** Each instance can have its own parameters, resources, logs, and lifecycle, making the workflows easier to distinguish and manage.

### Exercise 3

What should you check before accepting an update?

**Answer:** Changed code, required parameters, APIs/IAM permissions, generated resources, compatibility, and release notes. Test in a non-production project first.

### Exercise 4

After uninstalling, old generated thumbnails still exist. Is that necessarily a bug?

**Answer:** No. Extension-created artifacts may remain after uninstall. Review the extension's documented deletion behavior and clean up retained data separately if appropriate.

### Exercise 5

Why should a manifest not contain a plaintext API secret committed to a public repository?

**Answer:** Anyone with repository access could copy and misuse it. Keep secrets in the supported secret manager or protected deployment configuration.

## 10. Solved coding challenge: evaluate before install

**Challenge:** Decide whether to install an extension that copies uploaded images into a thumbnail bucket.

**Solution checklist:**

```text
1. Verify the publisher, source behavior, trigger, and supported version.
2. Confirm required billing plan, APIs, IAM roles, and resource costs.
3. Create a test project and use synthetic sample images.
4. Configure source/output paths and least-privilege permissions.
5. Test valid uploads, unsupported files, duplicate events, and retries.
6. Inspect logs and output; confirm no private data leaks.
7. Document instance ID, parameters, owner, update cadence, and uninstall cleanup.
8. Review current Extensions management lifecycle notices before production adoption.
```

If the extension's permissions or lifecycle cannot be understood, do not install it until the gaps are resolved. For the announced 2027 management change, confirm whether your exact extension instance is affected and plan a supported migration.

## Chapter checklist

- [ ] I inspect behavior, APIs, permissions, parameters, and cost before installation.
- [ ] I test extensions in an isolated project and with synthetic data.
- [ ] I manage secrets and instance configuration safely.
- [ ] I monitor and review updates; I know uninstall may leave artifacts.
- [ ] I check current lifecycle notices and have an owner/migration plan.

## References

- [Firebase Extensions](https://firebase.google.com/docs/extensions)
