---
name: implement-micro
description: Implement one ticket or review-sized piece of a spec as a small pull request, enforcing a declared maximum of five production code files.
disable-model-invocation: true
---

# Implement Micro

Implement one review-sized piece of work using the same testing, review, and
commit workflow as `/implement`, with a strict production code-file boundary.

## The micro boundary

One invocation implements exactly one ticket and produces one coherent pull
request. If given several tickets, choose exactly one unblocked frontier ticket
and state which one before editing. Never combine tickets.

A **production code file** is a hand-edited source file whose contents execute
or ship in the product. Executable migrations and schema code count. Test and
spec files, test fixtures, snapshots, documentation, lockfiles, and generated
artifacts do not count. Count only files changed for this ticket, not unrelated
changes already present in the worktree. File role, not extension, decides.

Target one to three production code files. The hard maximum is five.
A budget of four or five must explain why the outcome cannot be reduced to
three by introducing an enabling seam or taking a smaller behavior slice. The
file cap does not make a broad rewrite review-sized when it still contains
separable outcomes.

## Process

### 1. Load the work

Read the ticket, spec, or current conversation. If given an issue reference,
read its full body and comments. Identify its outcome, acceptance criteria,
non-goals, blockers, expected production code files, and declared budget.

Do not start a blocked ticket.

This step is complete when exactly one ready outcome has been selected.

### 2. Run the scope preflight

Before editing:

1. Inspect the worktree so unrelated existing changes remain separate.
2. Explore the relevant code and verify the expected paths.
3. Write down the likely production code files for this implementation.
4. Set the working budget to the ticket's declared maximum. If the ticket has no
   budget, declare one no greater than five.
5. Confirm the work contains one behavior or one behavior-preserving enabling
   change and can land green independently.
6. For a budget of four or five, verify the ticket explains why it cannot be
   smaller. If it does not, attempt a smaller split before editing.

Expected paths may be substituted when the codebase shows a better boundary.
Additional production code files are allowed only within the declared budget
and the same outcome.

If the work requires another independent outcome, another subsystem, more than
the declared budget, or more than five production code files, stop before
editing. Return a proposed ticket split suitable for `/to-tickets-micro`
instead of implementing a partial or oversized change.

This step is complete only when the selected outcome, expected paths, and
working budget are explicit and satisfy the micro boundary.

### 3. Implement within the boundary

Use `/tdd` where possible at the pre-agreed seams. Test files do not count
toward the production code-file budget.

Before touching any production code file not named during preflight, re-check
the file set. A substitution is acceptable. Crossing the working budget or
adding an independent outcome is a split trigger: do not edit the newly
discovered file and do not expand the ticket.

Keep the implementation focused on the acceptance criteria. Leave non-goals,
opportunistic cleanup, and adjacent fixes for separate tickets.

This step is complete when the one selected outcome works without crossing its
scope boundary.

### 4. Validate and review the diff

Run typechecking regularly, targeted test files regularly, and the full
existing test suite once at the end.

Review the final diff and verify:

- It contains only the selected outcome.
- The production code-file count is within the working budget and no greater
  than five.
- Every unexpected path is a justified substitution within the same outcome.
- Unrelated pre-existing work is not included.

Use `/code-review` to review the work. Resolve any finding that belongs to this
ticket. A finding that requires expanding beyond the micro boundary becomes a
follow-up ticket rather than scope growth.

### 5. Commit

Commit only this ticket's completed changes to the current branch. Do not
include unrelated existing changes. Do not commit an incomplete implementation
or one that exceeds the micro boundary.

Report the outcome, the production code files changed as `<actual>/<budget>`,
and any substitutions from the expected paths.
