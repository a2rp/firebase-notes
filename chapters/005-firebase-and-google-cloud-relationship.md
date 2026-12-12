# Chapter 005: Firebase and Google Cloud

Firebase projects are backed by Google Cloud projects. This connection matters because Firebase apps can use Firebase products alongside Google Cloud services, and some project administration, billing, identity, and resource settings are managed through Google Cloud.

## Learning goals

After this chapter, you can:

- Explain how a Firebase project relates to its Google Cloud project.
- Recognize that Firebase and Google Cloud tools may show different parts of the same project.
- Understand why billing, IAM permissions, and APIs matter.
- Avoid creating duplicate projects just because a project appears in another console.
- Keep privileged cloud credentials on trusted infrastructure.

## One project, connected views

When you create a Firebase project, it is associated with a Google Cloud project. Firebase surfaces Firebase-specific setup and product workflows; Google Cloud surfaces broader cloud resources and administration. A single project can therefore appear in more than one console, with different tools for different tasks.

```text
Firebase project
    ↕ connected to
Google Cloud project
    ├── project identity and access controls
    ├── billing relationship (when configured)
    └── cloud resources and APIs used by enabled products
```

Treat the project ID as the shared identity to verify. A display name can be changed or duplicated in ways that make it less reliable as a unique identifier.

## Why you may open Google Cloud tools

Depending on the service and task, you may need Google Cloud tools to:

- Review IAM roles and project-level access.
- Link or inspect billing configuration.
- Manage APIs, quotas, or cloud resources.
- Configure certain server-side services or deployment identities.
- Investigate logs, metrics, or infrastructure behavior.

The exact location of a setting depends on the product and can change. Follow the product's current setup instructions and confirm that the project ID matches the Firebase project you intend to manage.

## IAM and product security are related but different

**IAM** controls which people, services, or automated identities may administer or use Google Cloud resources. It is not the same as the end-user access rules for a database.

For example:

- IAM can control which developer may deploy a function.
- Firestore Security Rules can control whether a signed-in app user may read a particular document.

Both layers matter. Giving a developer access to deploy does not automatically define app-user permissions. Conversely, safe database rules do not necessarily prevent an untrusted person from receiving an overly powerful cloud role.

## Billing and quotas

Billing is associated with cloud project configuration. Products may have free usage, quotas, limits, or charges that depend on plan, region, usage, and current terms. Never assume that a project is cost-free simply because it is small or because a feature has a free allowance.

Good habits:

1. Review the current billing plan and product pricing before a real deployment.
2. Understand which operations consume usage (for example, reads, writes, storage, or compute).
3. Configure budgets or alerts where available; alerts may notify you but do not necessarily stop spending.
4. Monitor actual usage and set application-level limits where appropriate.
5. Delete unused test resources when you are certain they are no longer needed.

## APIs and service identities

Cloud products may depend on APIs being enabled and may use service identities to communicate. A service identity is not the same as an end-user account. Grant it only the permissions it needs and avoid manually changing generated permissions unless you understand the effect.

For automation, prefer controlled identity mechanisms such as an appropriately configured workload identity or secret manager where supported, instead of storing long-lived private keys in a repository. The correct approach depends on the execution environment.

## Example: deploying a backend function

A team writes a function that validates a purchase receipt.

1. The function is deployed to the intended cloud project.
2. The deployment identity receives the permissions needed for that deployment.
3. The running function receives access only to the backend resources it needs.
4. The function validates the caller and input before changing trusted data.
5. Logs and usage are monitored without recording unnecessary sensitive information.

Project IAM controls who can deploy or administer the function. The function's application logic controls whether a given request is valid. Do not confuse these responsibilities.

## Exercise 1: IAM or end-user rules?

Choose the primary control to investigate.

1. Which developer can deploy a cloud function?
2. Whether a signed-in user may edit their own database record.
3. Which service identity can read a storage object from server code?

### Answers

1. Google Cloud IAM permissions for the deployment action.
2. Database security rules and application authorization design.
3. The service identity's IAM or product-specific permissions, plus any relevant resource controls.

## Exercise 2: project mismatch

The Firebase console shows project ID `garden-dev-a123`, but a deployment command targets `garden-prod-b987`. Should you proceed because both projects have “Garden” in their display names?

### Answer

No. Stop and verify which environment the change should affect. Use the exact project ID, inspect the pending deployment, and only continue after the target is clear. Similar display names are not sufficient confirmation.

## Coding challenge: access matrix

Create a small access matrix for three actors: app user, developer, and deployment automation. Include one allowed operation and one operation that should be denied for each actor.

### One possible solution

| Actor | Allowed operation | Denied operation |
| --- | --- | --- |
| App user | Read and update their own profile through the app | Change another user's private profile |
| Developer | Inspect development logs and deploy to the development project if authorized | Read production secrets without a need |
| Deployment automation | Deploy the approved service to its assigned project | Administer unrelated projects or change billing |

The exact roles and rules depend on the architecture. Keep app-user rules separate from administrator permissions.

## Quick review

- A Firebase project is connected to a Google Cloud project; different consoles expose different workflows.
- Confirm project IDs when switching tools or deploying.
- IAM manages people and service identities; product rules often govern end-user data access.
- Billing and quotas depend on current plans, settings, and usage; monitor actual consumption.
- Keep privileged credentials controlled and out of client apps and source repositories.

## Check your understanding

1. Why might a Firebase project also appear in Google Cloud? **They are connected views and tools for the same underlying project.**
2. Does IAM replace Firestore rules? **No. They protect different actions and actors.**
3. Do budget alerts always stop charges? **No. Treat them as notifications unless the specific control explicitly guarantees otherwise.**

## References

- [Firebase and Google Cloud](https://firebase.google.com/docs/projects/learn-more)
