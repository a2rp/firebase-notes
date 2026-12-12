# Chapter 038: Firestore Transactions and Concurrency

## What you will learn

When two people update the same data at nearly the same time, a simple read-then-write sequence can lose an update. A Firestore transaction groups reads and writes so the result is based on current data and either all transaction writes succeed or none do. This chapter uses the Web modular SDK.

## 1. The lost-update problem

Suppose a counter document contains `count: 10`. Two clients read 10 at the same time. Each adds 1 and writes 11. The final value may be 11, even though two increments were requested. This is a lost update.

For a read-modify-write operation, the new value should be computed from data that remains valid at commit time. A transaction lets Firestore detect conflicts and retry the transaction handler when necessary.

## 2. Basic transaction

    import { doc, runTransaction } from "firebase/firestore";
    import { db } from "./firebase.js";

    const counterRef = doc(db, "counters", "visits");

    const finalCount = await runTransaction(db, async (transaction) => {
      const snapshot = await transaction.get(counterRef);
      const current = snapshot.exists() ? snapshot.data().count : 0;
      const next = current + 1;
      transaction.set(counterRef, { count: next }, { merge: true });
      return next;
    });

    console.log("Counter is now", finalCount);

The transaction reads the document, computes a new value, and schedules a write. The SDK may run the handler more than once if another operation changes a document the transaction read.

## 3. Read before writing

Complete the transaction's reads before scheduling writes. Do not write and then try to read another document in the same transaction. If a later write depends on another record, read that record first and then schedule all writes.

Example: inspect both a product and an order before reducing stock and marking the order paid. First read product and order; verify stock and order state; then write both changes.

## 4. Transaction callback may run again

The callback is not a one-time block. If there is contention, Firestore can retry it. Therefore:

- Do not charge a credit card inside the callback.
- Do not send an email or notification inside the callback.
- Do not navigate the interface or mutate application state inside the callback.
- Do not generate external side effects that would happen twice if retried.

Return a value from the callback, then perform appropriate application actions after `runTransaction` succeeds. For external actions, use a reliable backend workflow and idempotency strategy.

## 5. Safe counter example

Validate data before performing arithmetic. Here is a counter that treats a missing field as zero and rejects corrupt data:

    async function incrementCounter() {
      const ref = doc(db, "counters", "visits");

      return runTransaction(db, async (transaction) => {
        const snapshot = await transaction.get(ref);
        const raw = snapshot.exists() ? snapshot.data().count : 0;

        if (!Number.isInteger(raw) || raw < 0) {
          throw new Error("Counter data is invalid.");
        }

        const updated = raw + 1;
        transaction.set(ref, { count: updated }, { merge: true });
        return updated;
      });
    }

For a very high-traffic counter, one document can become a contention point. Consider a distributed counter or another scalable design when write volume requires it.

## 6. Transfer between two accounts

A transfer must update both balances atomically. If one update succeeds and the other fails, money would be created or lost. Use integer minor units such as cents rather than floating-point currency values.

    async function transferCents(fromId, toId, amountCents) {
      if (fromId === toId) throw new Error("Choose two different accounts.");
      if (!Number.isSafeInteger(amountCents) || amountCents <= 0) {
        throw new Error("Amount must be a positive whole number of cents.");
      }

      const fromRef = doc(db, "accounts", fromId);
      const toRef = doc(db, "accounts", toId);

      return runTransaction(db, async (transaction) => {
        const fromSnapshot = await transaction.get(fromRef);
        const toSnapshot = await transaction.get(toRef);

        if (!fromSnapshot.exists() || !toSnapshot.exists()) {
          throw new Error("An account does not exist.");
        }

        const fromBalance = fromSnapshot.data().balanceCents;
        const toBalance = toSnapshot.data().balanceCents;
        if (!Number.isSafeInteger(fromBalance) || !Number.isSafeInteger(toBalance)) {
          throw new Error("Account balance data is invalid.");
        }
        if (fromBalance < amountCents) {
          throw new Error("Insufficient funds.");
        }

        transaction.update(fromRef, {
          balanceCents: fromBalance - amountCents
        });
        transaction.update(toRef, {
          balanceCents: toBalance + amountCents
        });

        return { fromBalance: fromBalance - amountCents, toBalance: toBalance + amountCents };
      });
    }

This demonstrates database atomicity, not a complete financial system. Real money movement also needs trusted server authorization, audit records, idempotency, fraud controls, and careful rules. Do not let a browser directly decide the authoritative transfer.

## 7. Transactions need a connection

Client transactions require communication with the backend and fail when the client is offline. Offline writes can be queued for later synchronization, but a transaction cannot safely decide based on unavailable current data. Show a retryable error or require connectivity for that action.

Server SDKs have their own transaction behavior and should run in a trusted environment. Keep server workloads close to the database when possible to reduce latency and contention risk.

## 8. Contention and retries

Contention occurs when operations compete to change documents read by a transaction. Firestore retries transaction handlers a finite number of times. If the data keeps changing, the transaction eventually fails. Handle that failure and consider redesigning a hot document or reducing the amount of work in the transaction.

Keep transaction handlers short. Read only the documents needed, avoid slow external calls, and avoid building a design where every user updates the same popular document on every action.

## 9. Transactions versus batched writes

Use a transaction when the write values depend on current data you must read. Use a batched write when you already know all writes and do not need a read-dependent decision. Both can apply multiple writes atomically, but a batch does not read documents and make a decision based on their values.

Examples:

- Increase stock only if current stock is positive: transaction.
- Write three known audit documents with predetermined values: batch.
- Create a parent and child using already generated IDs where no current read is needed: batch.

The next chapter covers batched writes in more detail.

## 10. Common beginner mistakes

- **Reading outside the transaction and then writing based on stale data.** Read values inside the transaction when the decision depends on them.
- **Performing external side effects in the callback.** The callback can run more than once.
- **Writing before all reads are complete.** Read first, then schedule writes.
- **Assuming the transaction works offline.** Client transactions need the backend.
- **Ignoring a failed transaction.** Surface a retry or error state; no partial transaction writes are committed.
- **Using a transaction for writes that do not depend on reads.** A batch may be simpler.
- **Putting high traffic on one counter document indefinitely.** Contention can limit throughput.
- **Treating the sample transfer as a complete payment system.** Sensitive financial logic belongs in a trusted, audited backend.

## Exercises with answers

### Exercise 1

Two clients read a stock value of 5 and both try to sell 4 items. Why is a plain read followed by a write unsafe?

**Answer:** Both clients may make a decision based on the same stale stock value, allowing total sales to exceed inventory. Use a transaction that reads and conditionally updates stock atomically.

### Exercise 2

Can a transaction callback send an email safely if it might be retried?

**Answer:** No. It could send duplicate emails. Return from the transaction and trigger an idempotent external workflow after a successful commit.

### Exercise 3

What must a client transaction do before it schedules writes?

**Answer:** Perform all transaction reads first, then schedule writes based on those read values.

### Exercise 4

When is a batched write preferable to a transaction?

**Answer:** When all write operations are already known and no write depends on reading current document values.

### Exercise 5

What happens when a client is offline and tries a transaction?

**Answer:** The transaction fails because it needs the backend to read and validate current data. The app should show that connectivity is required or offer a retry.

## Coding challenge: reserve limited seats

Implement a function that reserves one seat for an event only if seats remain. Use a transaction, reject a missing event or invalid count, and return the new remaining-seat count. Do not send a confirmation message inside the transaction callback.

### Sample solution

    async function reserveSeat(eventId) {
      const eventRef = doc(db, "events", eventId);

      const remaining = await runTransaction(db, async (transaction) => {
        const snapshot = await transaction.get(eventRef);
        if (!snapshot.exists()) throw new Error("Event not found.");

        const seats = snapshot.data().seatsRemaining;
        if (!Number.isSafeInteger(seats) || seats < 0) {
          throw new Error("Seat count is invalid.");
        }
        if (seats === 0) throw new Error("No seats remain.");

        transaction.update(eventRef, { seatsRemaining: seats - 1 });
        return seats - 1;
      });

      return remaining;
    }

Only after the transaction succeeds should the application show a confirmed result or start a separate idempotent notification workflow. For a real booking system, trusted backend authorization and a reservation record are also needed.

## Key takeaways

- Transactions protect read-dependent updates from lost-update races.
- Read all required documents before scheduling transaction writes.
- A transaction handler can run more than once; keep external side effects out of it.
- Client transactions require network access and can fail after repeated contention.
- Use a batch for atomic writes that do not depend on current reads.

## References

- [Firestore transactions](https://firebase.google.com/docs/firestore/manage-data/transactions)
