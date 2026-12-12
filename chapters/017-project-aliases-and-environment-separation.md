# Chapter 017: Project Aliases and Environment Separation

A local application directory can work with more than one Firebase project. This is useful when the same codebase has development, staging, and production environments. Project aliases make the target easier to remember, but developers must still verify it before running a command that changes remote resources.

## Learning goals

After this chapter, you can:

- Add and inspect Firebase CLI project aliases.
- Switch the active project for a local directory.
- Override the target for one command.
- Keep development and production resources separate.
- Avoid committing incorrect project mappings to templates.

## What is an alias?

An alias is a short local name associated with a Firebase project ID. For example:

```text
dev  -> reading-list-dev-42ab
prod -> reading-list-prod-8f10
```

Aliases are stored in a `.firebaserc` file in the project directory. They help a developer remember the intended environment; they are not a security boundary and do not replace proper permissions.

## Add and inspect aliases

From the application's root directory, add a project alias:

```sh
firebase use --add
```

Choose the project and assign a name such as `dev` or `staging`. Inspect the aliases with:

```sh
firebase use
```

Set the active project by alias:

```sh
firebase use dev
```

The active project is used by many CLI commands unless you override it. To remove the active project selection, use the CLI's documented clear option. To inspect the current `.firebaserc`, open it as a text file and verify that the aliases point to the expected project IDs.

## Override a single command

Use an explicit project option for a one-time command:

```sh
firebase hosting:sites:list --project=reading-list-dev-42ab
```

The exact command can differ by product and CLI version. The pattern is to use `--project` with the command. Explicit project IDs are especially useful in scripts because they reduce dependence on a developer's active local selection.

## Development, staging, and production

A useful environment plan separates data and deployments:

```text
local development -> emulator or development project
staging            -> staging project with test accounts/data
production         -> production project with real users/data
```

Not every team needs three projects. Choose a separation that fits release risk and operations. At minimum, make it hard to accidentally test destructive changes against production.

Separate projects can provide distinct data, settings, usage monitoring, and IAM roles. They also require maintaining configuration and access policies for each environment. Ensure that production rules receive the same review and testing discipline as development rules.

## Source control practices

Firebase CLI recommends checking `.firebaserc` into source control for a team so aliases are shared. However, a public starter template or open-source sample should generally avoid committing a mapping to someone's private development or production project. Review the file's contents and repository purpose before committing it.

Never commit local login caches, access tokens, service-account private keys, or other private credentials. An alias file is a project mapping; it should not contain credentials.

## Safe deployment habit

Before deployment:

1. Run `firebase use` and inspect the selected alias.
2. Read the matching project ID from `.firebaserc`.
3. Compare it with the intended environment and deployment change.
4. Use `--project` explicitly in repeatable scripts.
5. Stop if the target is ambiguous.

It is possible for the browser console to show production while the terminal uses development, or vice versa. Verify both independently.

## Example: alias file

An illustrative `.firebaserc` file can look like this:

```json
{
  "projects": {
    "dev": "reading-list-dev-42ab",
    "prod": "reading-list-prod-8f10"
  }
}
```

Use the actual IDs from your Firebase account. Do not copy sample IDs into a real deployment. The active alias may also be stored as a default selection in the file.

## Exercise 1: pick the safer command

You need to list Hosting sites for development. Which command states the target more clearly?

```sh
firebase hosting:sites:list
```

or

```sh
firebase hosting:sites:list --project=reading-list-dev-42ab
```

### Answer

The second command explicitly names the development project. The first may still be correct if the active project is verified, but it depends on local CLI state.

## Exercise 2: should this file be committed?

A team repository's `.firebaserc` contains shared aliases for its official development and production projects, but no credentials. Should it be committed?

### Answer

For a team repository, committing a reviewed `.firebaserc` can help everyone share the same alias mapping. For a public starter template, a personal project mapping may be inappropriate. Decide based on the repository purpose and confirm there are no credentials.

## Coding challenge: write an environment preflight

Write a short shell checklist for deploying only to staging. It should show the active project, include an explicit project override, and stop for a human review before a deploy.

### One possible solution

```text
1. Run `firebase use` and confirm the staging alias.
2. Read `.firebaserc` and verify the staging project ID.
3. Run a non-mutating command with `--project=<staging-project-id>` to confirm access.
4. Review the files and target with a teammate.
5. Only after review, run the deployment command with the explicit staging project ID.
```

The challenge deliberately does not deploy. Human review is useful for destructive or production-sensitive changes.

## Quick review

- Aliases map short names to project IDs in `.firebaserc`.
- `firebase use` displays or changes the active target; `--project` can make a single command explicit.
- Aliases help prevent mistakes but do not provide security.
- Separate environments help isolate data and settings, but each still needs proper access rules.
- Review `.firebaserc` before committing it, especially in public templates.

## Check your understanding

1. Does the alias `prod` protect production by itself? **No.** It is a convenience label; permissions and careful targeting still matter.
2. Why is `--project` useful in automation? **It makes the target explicit instead of relying on local active-project state.**
3. Can `.firebaserc` contain service-account keys? **It should not.** Keep credentials separate and secure.

## References

- [Firebase CLI project aliases](https://firebase.google.com/docs/cli#project_aliases)
