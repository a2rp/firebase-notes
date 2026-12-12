# Chapter 019: Emulator Workflows, Test Data, and Debugging

Once the Local Emulator Suite is installed, a good workflow makes tests repeatable: start the right services, load known test data, exercise both allowed and denied behavior, inspect logs, and clean up. Repeatability matters because a test that passes only on one developer's machine is difficult to trust.

## Learning goals

After this chapter, you can:

- Start and stop emulators for a specific task.
- Use a consistent project ID and test data set.
- Understand import/export behavior.
- Run tests with the CLI and inspect emulator output.
- Catch common configuration and rule-testing mistakes.

## Configure the services and rules

Use `firebase init emulators` to select the emulators required by the project. The local configuration typically stores ports and paths to rules in `firebase.json`. Review those paths carefully.

Security warning: database and Storage emulators can start with open rules if a rules file is missing or not configured. A test run with open rules may appear successful while failing to test your real security policy. Confirm the rules file is loaded and include denied-access tests.

Start selected emulators:

```sh
firebase emulators:start --only auth,firestore,storage
```

For an automated test script, `emulators:exec` starts configured emulators, runs the script, and stops the emulators afterwards:

```sh
firebase emulators:exec --only auth,firestore "npm test"
```

The exact project and flags depend on the local configuration and CLI version. Use a demo or dedicated test project ID and ensure app SDKs connect to local endpoints.

## Seed and reset test data

Tests should use predictable accounts and records. A test can create its own data before each case and clean it afterwards, or use an exported emulator baseline.

Export data when the emulators stop:

```sh
firebase emulators:start --import=./emulator-data --export-on-exit
```

You can also export from a running emulator using the CLI export command. Import can overwrite data currently held in emulator memory, so use a directory meant for test fixtures and do not point at valuable files casually.

An exported baseline might contain:

```text
test user: uid = user-alice
owned note: notes/note-1, ownerId = user-alice
other user's note: notes/note-2, ownerId = user-bob
```

Avoid using real production user data as fixtures. Keep test data synthetic and remove sensitive values from logs.

## Test rules with positive and negative cases

For a private note, test at least:

| Actor | Action | Expected result |
| --- | --- | --- |
| Alice | Read Alice's note | Allowed |
| Alice | Read Bob's note | Denied |
| Signed-out visitor | Read private note | Denied |
| Alice | Change owner ID to Bob | Denied |

Rules tests should use the appropriate rules testing library or SDK support. Admin/server SDK calls do not behave like ordinary client SDK calls for rules testing; server libraries use privileged credentials. Use client-style test contexts when testing user-level security rules.

## Debug through the Emulator Suite UI and logs

The Emulator Suite UI can show local product state and request activity when enabled. Logs can help answer:

- Did the app call the emulator or a live service?
- Which project ID was used?
- Did the request reach the right service?
- Which rule or validation condition denied it?
- Did a local function trigger after the write?

Keep emulator logs focused. Debug output is useful locally, but do not put tokens, private credentials, or sensitive user content in logs.

## Test isolation

Each test should avoid depending on a previous test's side effects. One approach is:

1. Clear relevant emulator data before a test group.
2. Create known users and documents.
3. Run one behavior assertion.
4. Verify the expected allowed or denied result.
5. Clear data before the next group.

If tests run in parallel, ensure they do not overwrite the same records or emulator project state unexpectedly. Use unique IDs or isolated test environments.

## Example: access-rule test plan

Rule intention: a user may read a note only when the document's `ownerId` matches that authenticated user's UID.

Test cases:

1. Alice reads a document with `ownerId: "alice"` → expected allow.
2. Alice reads a document with `ownerId: "bob"` → expected deny.
3. No signed-in user reads a private note → expected deny.
4. Alice updates a note to set `ownerId: "bob"` → expected deny.

Do not count only the first case as sufficient. A rule that allows everyone would pass the first case too.

## Common mistakes

- Starting an emulator without confirming the rules file path.
- Connecting the browser to production while assuming it uses the emulator.
- Using different project IDs in the app and CLI.
- Running test code with the Admin SDK and expecting Firestore rules to reject it.
- Keeping tests dependent on data left by an earlier run.
- Importing test data and forgetting that import can overwrite current in-memory data.
- Testing success cases but not denied cases.

## Exercise 1: pick expected outcomes

Alice owns `notes/a1`; Bob owns `notes/b1`. Under an owner-only rule, predict the outcome.

1. Alice reads `notes/a1`.
2. Alice reads `notes/b1`.
3. A signed-out visitor reads `notes/a1`.

### Answers

1. Allowed, assuming the rest of the rules and document shape are valid.
2. Denied.
3. Denied.

## Exercise 2: diagnose an insecure test

All tests pass, including one where User A reads User B's record. The emulator log says the request succeeded. What should you inspect?

### Answer

Check whether the emulator loaded the intended rules file, whether those rules actually enforce ownership, and whether the test client is using the intended project ID and emulator endpoint. Add an explicit expected-denial test. Passing tests do not prove the tested rules are the correct rules.

## Coding challenge: make a repeatable test command

Create a command that runs Authentication and Firestore emulators, executes `npm test`, and stops emulators afterwards. Then write one sentence on what the tests must check.

### Solution

```sh
firebase emulators:exec --only auth,firestore "npm test"
```

The tests should verify that an authenticated user can perform an allowed operation and that a different user or signed-out client is denied access to the same private data. Ensure the configured rules files are loaded.

## Quick review

- Configure emulators and rules explicitly.
- Use synthetic, repeatable test data.
- `emulators:exec` is useful for automated test runs.
- Import/export data carefully; imports can overwrite in-memory emulator state.
- Test both permitted and denied requests with client-style identities.

## Check your understanding

1. Why test denied operations? **An overly permissive rule can pass all success-only tests.**
2. What happens if a database emulator starts without rules configured? **It may use open rules, so the test can be unsafe or misleading.**
3. Can an Admin SDK call validate end-user Firestore rules? **No.** It uses privileged server access; use client-style test contexts for user rules.

## References

- [Emulator Suite connect and prototype](https://firebase.google.com/docs/emulator-suite/connect_and_prototype)
