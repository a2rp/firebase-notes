# Chapter 042: Test Firestore Rules with the Emulator

## What you will learn

This chapter turns Security Rules expectations into repeatable tests. You will configure a local Firestore emulator, create authenticated and unauthenticated test clients, seed test data without rules, and assert both allowed and denied operations.

## 1. Why test rules locally?

Security Rules can look correct while still allowing a forbidden read or rejecting a normal user action. Testing only the happy path misses the most important failures. A good test suite proves both:

- A permitted action succeeds for the intended identity.
- The same or similar action fails for an identity that should not have access.

Use emulator data rather than real user data. A demo project ID such as `demo-rules-lab` helps prevent accidental interaction with production services. Ensure the test environment actually loads the intended rules file; missing rules can produce misleading results.

## 2. Configure the Firestore emulator

In an existing Firebase project, initialize the Firestore emulator if it has not been configured. Your Firebase configuration should reference the rules file and emulator port, for example:

    {
      "firestore": {
        "rules": "firestore.rules"
      },
      "emulators": {
        "firestore": {
          "port": 8080
        }
      }
    }

Start the emulator from the project directory:

    firebase emulators:start --only firestore --project demo-rules-lab

The emulator project ID used by tests and app initialization should match the CLI project ID. A demo project has no live Firebase resources; if code tries to access a product for which no emulator is running, the request will fail instead of reaching a real project.

## 3. Install the testing tools

For a JavaScript project, add the Firebase client SDK, the rules test library, and a test runner as development dependencies. For example:

    npm install --save-dev @firebase/rules-unit-testing vitest
    npm install firebase

Exact package versions belong in your project's lockfile. The unit testing library supports mocked Auth identities and emulator-specific helpers.

## 4. Example rules to test

This small policy allows a task owner to read, create, update, and delete their own task. It prevents changing the owner on update:

    rules_version = '2';
    service cloud.firestore {
      match /databases/{database}/documents {
        match /tasks/{taskId} {
          allow read, delete: if request.auth != null
            && resource.data.ownerId == request.auth.uid;
          allow create: if request.auth != null
            && request.resource.data.ownerId == request.auth.uid;
          allow update: if request.auth != null
            && resource.data.ownerId == request.auth.uid
            && request.resource.data.ownerId == resource.data.ownerId;
        }
      }
    }

Do not deploy an example rule without reviewing the whole collection schema and all access paths. The following tests exercise the intent of this example.

## 5. Initialize a rules test environment

The testing library can load the contents of the rules file and connect to the local emulator:

    import { readFile } from "node:fs/promises";
    import { beforeAll, afterAll, beforeEach, describe, it } from "vitest";
    import {
      assertFails,
      assertSucceeds,
      initializeTestEnvironment
    } from "@firebase/rules-unit-testing";
    import { doc, getDoc, setDoc, updateDoc } from "firebase/firestore";

    let testEnv;

    beforeAll(async () => {
      const rules = await readFile("firestore.rules", "utf8");
      testEnv = await initializeTestEnvironment({
        projectId: "demo-rules-lab",
        firestore: { rules }
      });
    });

    afterAll(async () => {
      await testEnv.cleanup();
    });

`initializeTestEnvironment` requires the emulator to be running. It configures the test project with the supplied rules. If the emulator's host or port differs from the normal default, configure the matching emulator details in the test environment.

## 6. Seed documents with rules disabled

Tests often need existing documents. Use `withSecurityRulesDisabled` only for setup or cleanup, not for the request being tested:

    beforeEach(async () => {
      await testEnv.clearFirestore();

      await testEnv.withSecurityRulesDisabled(async (context) => {
        const adminDb = context.firestore();
        await setDoc(doc(adminDb, "tasks", "alice-task"), {
          ownerId: "alice",
          title: "Alice task",
          done: false
        });
        await setDoc(doc(adminDb, "tasks", "bob-task"), {
          ownerId: "bob",
          title: "Bob task",
          done: false
        });
      });
    });

The test context in the setup callback bypasses Security Rules so it can prepare fixtures. The normal Alice and Bob client contexts must still go through rules.

## 7. Test an allowed owner read

    describe("task ownership rules", () => {
      it("allows Alice to read her task", async () => {
        const aliceDb = testEnv.authenticatedContext("alice").firestore();
        await assertSucceeds(
          getDoc(doc(aliceDb, "tasks", "alice-task"))
        );
      });
    });

`authenticatedContext` provides a mocked UID. It is not a production login; it is a controlled identity for a rules test.

## 8. Test denied access and owner immutability

    it("denies Bob from reading Alice's task", async () => {
      const bobDb = testEnv.authenticatedContext("bob").firestore();
      await assertFails(
        getDoc(doc(bobDb, "tasks", "alice-task"))
      );
    });

    it("denies unauthenticated access", async () => {
      const guestDb = testEnv.unauthenticatedContext().firestore();
      await assertFails(
        getDoc(doc(guestDb, "tasks", "alice-task"))
      );
    });

    it("denies Alice from transferring ownership", async () => {
      const aliceDb = testEnv.authenticatedContext("alice").firestore();
      await assertFails(
        updateDoc(doc(aliceDb, "tasks", "alice-task"), {
          ownerId: "bob"
        })
      );
    });

`assertSucceeds` and `assertFails` make the intended security outcome clear in the test. A denied request is an expected result when the test is asserting that a policy blocks it.

## 9. Test invalid document shape

If your rules require a string title and boolean done field, test a malformed create:

    it("denies a task with the wrong field type", async () => {
      const aliceDb = testEnv.authenticatedContext("alice").firestore();
      await assertFails(
        setDoc(doc(aliceDb, "tasks", "bad-task"), {
          ownerId: "alice",
          title: 123,
          done: "no"
        })
      );
    });

The rule must contain those type checks for the test to pass. Tests do not create the policy; they verify the policy you wrote.

## 10. Test query constraints

For owner-only data in a top-level tasks collection, a query should constrain the owner field. Use an authenticated client and test both the scoped query and an unsafe broad query. With the modular API, import `collection`, `query`, and `where`, then assert that the scoped query succeeds and the broad query fails under the ownership rule.

The exact query behavior depends on the rule and dataset, so do not write tests that rely only on currently seeded records. Rules must be valid for every possible document returned by the query.

## 11. Run the tests safely

Run the test runner in a terminal while the emulator is available. A common project script might be:

    "scripts": {
      "test:rules": "vitest run"
    }

Never point rule tests at a live database. Never use an Admin SDK test client for the action whose permission you intend to test; Admin bypasses Security Rules. Clean up environments and listeners so the test process exits predictably.

## 12. Common beginner mistakes

- **Testing only allowed behavior.** Include denial tests for unauthenticated and wrong-owner users.
- **Seeding data through normal clients.** Setup may be denied; use the test library's disabled-rules context only for fixtures.
- **Using disabled-rules context for the assertion.** That bypasses the very policy under test.
- **Forgetting to load the rules file.** The emulator may not be exercising the intended rules.
- **Using a real production project ID.** Use a demo project and emulator-only workflows.
- **Assuming admin operations validate client rules.** Admin bypasses them.
- **Failing to clear test data.** Tests can become order-dependent if old documents remain.
- **Testing queries against a tiny fixture only.** Ensure the rules logically constrain all possible query results.

## Exercises with answers

### Exercise 1

Which context should seed test documents without going through the rule being tested?

**Answer:** `testEnv.withSecurityRulesDisabled(...)`, used only for setup or cleanup.

### Exercise 2

How do you simulate a signed-in user with UID `alice`?

**Answer:** Use `testEnv.authenticatedContext("alice").firestore()` to obtain a client context whose request is authenticated as Alice.

### Exercise 3

Why is an Admin SDK write unsuitable for testing whether a client write is denied?

**Answer:** Admin SDK operations bypass Firestore Security Rules, so they do not exercise the client policy.

### Exercise 4

Name three useful rule tests for a private task collection.

**Answer:** Owner read succeeds, another user's read fails, and unauthenticated read fails. Also test cross-owner updates and invalid fields.

### Exercise 5

Why should tests clear emulator data between cases?

**Answer:** To prevent old fixtures from changing later test results and making the suite order-dependent.

## Coding challenge: write a rules test matrix

For owner-only notes, create a test matrix covering owner, another signed-in user, and guest. Include read, create, update, and delete. State the expected result for each category.

### Sample solution

| Identity and operation | Expected result |
| --- | --- |
| Alice reads Alice's note | Allow |
| Bob reads Alice's note | Deny |
| Guest reads Alice's note | Deny |
| Alice creates a note with ownerId Alice | Allow |
| Alice creates a note with ownerId Bob | Deny |
| Alice updates text on her note | Allow if valid |
| Alice changes her note's ownerId to Bob | Deny |
| Bob deletes Alice's note | Deny |
| Alice deletes her note | Allow if product permits deletion |

Implement each row as an emulator test using a normal authenticated or unauthenticated test context. Seed the notes using the rules-disabled setup callback. If any expected outcome is surprising, inspect both the rule and the test's actual request path.

## Key takeaways

- Rules tests should include both successful and denied requests.
- Use `initializeTestEnvironment`, mocked auth contexts, `assertSucceeds`, and `assertFails`.
- Seed data with rules disabled only for fixture setup, then test through ordinary clients.
- Use a demo project and local emulator so tests cannot damage production data.
- Test queries and field validation as well as individual document reads.

## References

- [Test Security Rules with the Emulator Suite](https://firebase.google.com/docs/rules/unit-tests)
