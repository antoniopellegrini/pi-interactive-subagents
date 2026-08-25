# Future subagent batch work

These items came out of the first live `subagent_batch` test. They are intentionally deferred.

## Persist batches across reloads and crashes

Batch membership and completion state currently live in memory. If the parent session reloads or exits while members run, the extension may lose the information needed to produce the joined result.

A future implementation should write a batch manifest under the parent session's artifacts directory. It should record the batch name, ordered members, child identifiers, launch status, completion status, and whether the joined result was delivered. On startup or reload, the extension should restore unfinished batches and resume their completion watchers. Delivery must remain idempotent.

## Add an all-settled integration test

Add a controlled integration test with one successful member and one member that fails to launch or exits with an error. Assert that:

- the successful member is allowed to finish;
- the batch does not fail fast;
- the parent receives one joined result;
- the result contains both the success and the failure in task order;
- the parent starts only one follow-up turn.

Run this test only after the Windows psmux concurrency setup is stable enough for repeatable integration runs.
