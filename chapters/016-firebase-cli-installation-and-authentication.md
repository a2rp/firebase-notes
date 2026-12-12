# Chapter 016: Install and Sign In to the Firebase CLI

The Firebase command-line interface (CLI) lets you inspect projects, configure local Firebase workflows, run emulators, and deploy supported resources. Learn the basics before using deployment commands: confirm which account is signed in and which project is selected.

## Learning goals

After this chapter, you can:

- Install and check the Firebase CLI.
- Sign in and verify which projects your account can access.
- Understand what a local Firebase configuration directory represents.
- Ask the CLI for command help.
- Sign out or update the CLI using the method used for installation.

## Prerequisites

If installing with npm, install a supported Node.js version first. The Firebase CLI's current requirements can change; check the current CLI reference before updating a machine or CI environment.

Install with npm:

```sh
npm install -g firebase-tools
```

Check that the command is available:

```sh
firebase --version
firebase --help
```

You can also install a standalone CLI binary. Use the method that fits your machine and team; the update command depends on that installation method.

## Sign in

Authenticate with the Google account that has access to the intended Firebase project:

```sh
firebase login
```

The command opens a browser flow to grant local CLI access. If you are on a remote machine without a local browser, use the CLI's documented alternative login flow for that environment. Never paste an account password or access token into source code.

After signing in, list projects:

```sh
firebase projects:list
```

Compare the displayed project IDs with the Firebase console. If the expected project is missing, check the signed-in account and its project permissions rather than creating a duplicate project immediately.

## Work from the correct directory

Commands run relative to the current directory. Go to the root of the application before initializing Firebase configuration:

```sh
cd path/to/your-app
firebase init
```

`firebase init` asks which Firebase features to configure locally and creates project files such as `firebase.json`. It does not mean every selected service is fully secured or deployed. Review generated files and understand each selected feature before committing them.

## Useful discovery commands

```sh
firebase --help
firebase projects:list
firebase apps:list
firebase emulators:start --help
```

Use command-specific help before running a command that changes a project. Many Firebase CLI commands have a `--project` option, which can make the target explicit. Check the CLI help for the exact flags available in your installed version.

## Local login versus deployment credentials

An interactive `firebase login` stores authentication for the local user environment. For automated builds, use a CI-appropriate identity and the current recommended authentication approach. Do not commit a local credential cache or a service-account private key to a repository.

Use separate identities and permissions for development and deployment where practical. Give automation access only to the projects and operations it needs.

## Update or sign out

If installed with npm, update using:

```sh
npm install -g firebase-tools
```

If installed using a binary or another method, follow that method's update process. To remove the local account session, use:

```sh
firebase logout
```

Run `firebase --version` afterwards to confirm the CLI is still available when updating. In a team, document the supported version or update policy rather than relying on each developer to remember it.

## Example: first safe project check

```sh
firebase login
firebase projects:list
cd path/to/study-app
firebase --help
```

Before running a command that writes or deploys, identify the project by ID and check the command's target. A terminal can be pointed at a different project than the browser tab you last viewed.

## Common errors

| Symptom | What to check |
| --- | --- |
| `firebase` is not recognized | Confirm installation and that the executable is on `PATH`; reopen the terminal if needed. |
| Project list is empty or incomplete | Check which account logged in and whether it has project access. |
| Browser sign-in does not return | Check the CLI's remote or no-localhost login instructions and local network restrictions. |
| Permission denied during deployment | Confirm the identity, project, role, and feature-specific requirements. |
| Unexpected project selected | Use an explicit project option or configure aliases in the next chapter. |

## Exercise 1: verify a CLI installation

Write two commands that confirm the CLI can run and your account can see Firebase projects.

### Answer

```sh
firebase --version
firebase projects:list
```

The version command checks installation; the project list checks authentication and access.

## Exercise 2: diagnose a missing project

Your teammate can see `classroom-dev-91a2` in the console, but `firebase projects:list` does not show it. What should you check first?

### Answer

Check the Google account used by `firebase login`, then ask whether that account has the required project access. Do not assume the project ID is wrong or create another project until identity and permissions are checked.

## Coding challenge: safe deployment pre-check

Create a terminal checklist to run before a deployment. It must include account verification, project listing, and a project-ID check. Do not deploy in the challenge.

### One possible solution

```text
1. Run `firebase login:list` and confirm the expected account.
2. Run `firebase projects:list` and locate the expected project ID.
3. Check local Firebase aliases and the explicit project target.
4. Inspect the changes and deployment command with `firebase <command> --help`.
5. Stop if the target is unclear; do not run the deployment command.
```

## Quick review

- Install the CLI with a supported method and check the version.
- Sign in with an account that has appropriate project access.
- `firebase projects:list` helps verify access and project IDs.
- Run setup commands from the correct application directory.
- Never commit local login credentials or private automation keys.

## Check your understanding

1. Does `firebase login` create a new Firebase project? **No.** It authenticates the local CLI.
2. Why use project IDs rather than display names for checks? **IDs identify the exact project and help avoid similarly named environments.**
3. Should you deploy if you are unsure which project is selected? **No.** Verify account and target first.

## References

- [Firebase CLI reference](https://firebase.google.com/docs/cli)
