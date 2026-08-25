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

## Support batch and independent runs at the same time

Confirm that `subagent_batch` and ordinary `subagent` calls can run concurrently. If they cannot, remove the shared-state or scheduling restriction that prevents it and add an integration test for the mixed case.

The UI must keep ownership clear when both kinds of run are active. Batch members should appear inside their batch group, while independent runs remain separate. Status updates and completion cleanup must affect only the owning batch or independent run.

## Track live context and cost

Show each subagent's live context usage and accumulated cost while its session is running. Keep the final values after completion and aggregate them for each batch and for the parent session.

Persist enough usage data to compare subagent-assisted work with the estimated cost of doing the same work in the parent session. Define the comparison before presenting a "money saved" figure, since there is no exact counterfactual cost. At minimum, record model, input tokens, output tokens, cache tokens when available, context-window usage, provider-reported cost, and timestamps. Clearly label calculated costs or savings as estimates.

This work needs investigation into which usage events pi exposes during child sessions, how model pricing is obtained, and whether providers report costs consistently enough for live display.

## Split the oversized extension entry point

`pi-extension/subagents/index.ts` is already much larger than the surrounding modules. Refactor it before adding the usage-tracking work or more complex UI changes, otherwise those changes will make its state and lifecycle logic harder to follow.

Split it by responsibility rather than by line count. Good candidates include tool registration, batch coordination, independent-run coordination, completion delivery, child-session bookkeeping, and UI state. Keep shared mutable state behind a small owner instead of exporting it across the new modules. The entry point should compose these parts and register extension hooks, not contain their implementations.

Treat this as a behavior-preserving change. Add characterization tests for mixed batch and independent runs, completion ordering, reload behavior, and UI cleanup before moving code. Avoid combining the split with performance changes. If "optimized" means faster or less memory-intensive, first measure the current paths and record a benchmark so any improvement is verifiable.
