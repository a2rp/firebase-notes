# Chapter 078: App Hosting Backends, Builds, and Environments

An App Hosting backend ties a source repository and application to a build pipeline, a managed runtime, a region, and a live URL. A project can have multiple backends. A backend has settings such as its repository, live branch, root directory, environment, runtime configuration, and secrets.

This chapter explains how those settings work together and how to keep staging separate from production.

## 1. What a backend represents

A backend is the deployable App Hosting unit for an application. During setup you choose a GitHub repository, the branch that should roll out live, the app's root directory, and a primary region. A commit to the configured branch can trigger a new build and rollout.

For a monorepo, each backend should point at the app's own root directory. Example:

```text
repository/
  apps/
    shop/
      package.json
      apphosting.yaml
    admin/
      package.json
      apphosting.yaml
```

The `shop` backend root would be `apps/shop`. A second backend may serve `apps/admin` if it is configured independently.

## 2. Build pipeline and rollout

An App Hosting rollout generally:

1. Detects a commit or manual rollout request.
2. Checks out the selected code and installs dependencies.
3. Runs the framework build through its adapter.
4. Creates a deployable artifact and launches a managed runtime revision.
5. Routes the backend's live URL to the new rollout after it is ready.

Use the build logs to diagnose dependency installation, framework adapter, missing files, or environment-variable problems. The App Hosting dashboard and GitHub checks show rollout status and the commit that triggered it.

Keep a lock file in the application root to make dependency installation repeatable. Run the same production build locally or in CI before merging when feasible.

## 3. Configure runtime behavior with `apphosting.yaml`

Place `apphosting.yaml` in the app's root directory. It can define runtime resources and environment variables. Example:

```yaml
runConfig:
  minInstances: 0
  maxInstances: 8
  concurrency: 40
  cpu: 1
  memoryMiB: 1024

env:
  - variable: PUBLIC_API_URL
    value: https://api.example.com
    availability:
      - BUILD
      - RUNTIME

  - variable: DATABASE_URL
    secret: projects/PROJECT_ID/secrets/app-db-url/versions/latest
    availability:
      - RUNTIME
```

The resource settings control the serving instances. Values such as concurrency, CPU, memory, and minimum instances interact and have limits; check current App Hosting and Cloud Run constraints before changing them. `minInstances` can reduce cold starts but may increase idle runtime cost. `maxInstances` helps bound capacity but can limit throughput during a spike.

An environment variable can be exposed during build, runtime, or both. Prefer `RUNTIME` only for secrets that the build does not need. A setting marked `BUILD` may become available to build tooling, so do not expose a credential unnecessarily.

## 4. Store secrets safely

`apphosting.yaml` can reference a Cloud Secret Manager secret without containing its value. The YAML file is safe to check into source control when it contains references, not literal credentials. Grant the required build/runtime service identities access to the secret.

Do not write a private token like this:

```yaml
env:
  - variable: PAYMENT_SECRET
    value: "live-secret-value"
```

Instead, create the secret in Secret Manager, bind its secret reference, and restrict its availability to the runtime when possible. Review the Firebase console configuration as well: console values with the same key may take precedence over YAML during build/runtime. That precedence can explain why a deployment seems to ignore a committed config change.

## 5. Separate staging and production

Use separate Firebase projects for production and staging. Each project has its own backend, service identities, secrets, database, and billing. Do not deploy multiple environments into one project as a shortcut when they should be isolated.

Create a safe default `apphosting.yaml`, then use an environment-specific override. For example, set the staging backend's environment name to `staging` and create:

```text
apphosting.yaml
apphosting.staging.yaml
```

The staging file uses the same YAML structure and overrides selected values:

```yaml
runConfig:
  minInstances: 0
  maxInstances: 2
  concurrency: 10
  cpu: 1
  memoryMiB: 512

env:
  - variable: API_BASE_URL
    value: https://staging-api.example.com
    availability:
      - BUILD
      - RUNTIME

  - variable: DATABASE_URL
    secret: projects/STAGING_PROJECT_ID/secrets/app-db-url/versions/latest
    availability:
      - RUNTIME
```

When a rollout starts, App Hosting checks for `apphosting.{environment}.yaml` and uses it to override the base configuration. The base file acts as a fallback. Keep production defaults safe, and avoid storing production-only secret values in a staging project.

## 6. Understand rollback choices

App Hosting offers two useful rollback approaches:

- **Instant rollback to a previous build:** reuses a previously built container image and its build-time configuration. This is fast, but it does not rebuild against newly changed secrets or configuration.
- **Rebuild an earlier commit:** starts a new rollout from older source while using current backend configuration and secret versions. This takes longer but can incorporate updated configuration.

Choose based on the problem. If the new code is faulty but the old image is known good, an instant rollback can restore service quickly. If a secret or runtime configuration has changed and must be included, rebuild from the earlier commit. Test the resulting backend after either operation.

## 7. Operational checklist for a backend change

Before merging or changing a backend:

1. Confirm the repository, branch, app root, and Firebase project.
2. Confirm framework and Node runtime compatibility.
3. Check the lock file and run the production build.
4. Review `apphosting.yaml` and the selected environment override.
5. Confirm secret names, access permissions, and availability phase.
6. Check runtime resources and expected cost.
7. Watch the build and rollout result.
8. Test server rendering, API routes, Firebase access, and health behavior.
9. Keep a rollback plan and monitor after release.

## 8. Exercises with answers

### Exercise 1: Locate a monorepo app

The app's `package.json` is in `services/catalog/`. What should its backend root directory use?

**Answer:** `services/catalog/`, so the build runs from the directory containing the app manifest and config.

### Exercise 2: Secret in build or runtime?

The server reads a database password only when handling requests. Which availability should you prefer?

**Answer:** `RUNTIME` only, to avoid exposing the secret to build scripts that do not need it.

### Exercise 3: Staging config selection

The backend environment name is `staging`. Which override file is checked?

**Answer:** `apphosting.staging.yaml`, located next to `apphosting.yaml` in the app root.

### Exercise 4: Why keep separate projects?

Why should staging and production use separate Firebase projects?

**Answer:** Separate projects isolate data, credentials, resources, and billing. A staging bug is less likely to modify production records.

### Exercise 5: Instant rollback or rebuild?

The source code is good, but the production secret value changed and the old revision must use the new value. Which rollback approach is more appropriate?

**Answer:** Rebuild an earlier commit so the new rollout uses current backend configuration and secret versions.

## 9. Coding challenge with solution

**Challenge:** Write a base App Hosting configuration for a production backend that uses two warm instances, caps at 12, handles 50 concurrent requests per instance, allocates 2 CPU and 2 GiB memory, and reads a private secret only at runtime.

**Solution:**

```yaml
runConfig:
  minInstances: 2
  maxInstances: 12
  concurrency: 50
  cpu: 2
  memoryMiB: 2048

env:
  - variable: SERVICE_TOKEN
    secret: projects/PROJECT_ID/secrets/service-token/versions/latest
    availability:
      - RUNTIME
```

Replace the project and secret identifiers. Verify the CPU/memory/concurrency combination is supported and estimate idle plus peak costs before production. Give the runtime identity access to only the required secret.

## Chapter checklist

- I know a backend's repository, branch, root directory, region, and environment settings.
- I understand the role of `apphosting.yaml` and environment-specific overrides.
- I store secret references instead of values and limit build-time exposure.
- I keep staging and production isolated in separate Firebase projects.
- I can choose an instant rollback or a rebuild based on what configuration must change.

## References

- [App Hosting configuration](https://firebase.google.com/docs/app-hosting/configure)
