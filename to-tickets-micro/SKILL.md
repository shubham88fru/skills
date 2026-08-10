---
name: to-tickets-micro
description: Break a plan, spec, or conversation into dependency-linked, review-sized tickets capped at five production code files, then publish them to the configured tracker.
disable-model-invocation: true
---

# To Tickets Micro

Break a plan, spec, or conversation into tickets that preserve the workflow of
`/to-tickets` while making each ticket the scope of one small pull request.

The issue tracker and triage label vocabulary should have been provided to you.
Run `/setup-matt-pocock-skills` if not.

## The micro contract

Every ticket must satisfy all of these rules:

- One ticket produces one independently reviewable pull request.
- It contains exactly one behavior slice or one enabling change.
- It targets one to three production code files.
- It declares a hard production code-file budget no greater than five.
- It lists the expected production code-file paths.
- It names explicit non-goals.
- It can land green and be merged independently.

A budget of four or five requires a written explanation of why an enabling seam
or smaller behavior slice cannot reduce it to three. The file cap is a guardrail,
not a quota: a broad rewrite in one file is still too coarse when it contains
separable outcomes.

A **production code file** is a hand-edited source file whose contents execute
or ship in the product. Executable migrations and schema code count. Test and
spec files, test fixtures, snapshots, documentation, lockfiles, and generated
artifacts do not count. Count only files changed for this ticket, not unrelated
changes already present in the worktree. File role, not extension, decides.

Expected paths are a forecast, not an instruction to touch every listed file.
An implementer may substitute paths or add a newly discovered path only while
remaining within the ticket's declared budget and the same single outcome.
Needing another outcome, another subsystem, or a file beyond the declared
budget means the ticket must be split.

The number of tickets is not a cost. Prefer several obvious pull requests over
one pull request that requires explanation.

## Process

### 1. Gather context

Work from the current conversation. If the user passes a spec path, issue
number, or URL, fetch and read its full body and comments.

This step is complete when the requested behavior, decisions, constraints, and
out-of-scope work are accounted for.

### 2. Map the code surface

Explore the codebase unless the current context already contains an up-to-date
exploration. Use the project's domain glossary and respect relevant ADRs.

Identify the likely production code-file paths before sizing tickets. Read
enough surrounding code to distinguish required changes from speculative ones.
If the paths remain vague, continue exploring rather than publishing a vague
ticket.

Look for narrow prefactoring that creates a useful seam: make the change easy,
then make the easy change.

This step is complete when every proposed outcome has a concrete set of likely
production code-file paths.

### 3. Draft micro slices

Use two ticket types:

1. **Behavior slice** - the smallest independently verifiable behavior. Touch
   only the layers that behavior actually requires; a slice does not need to
   include schema, API, and UI unless all are necessary.
2. **Enabling change** - a narrow, behavior-preserving prerequisite that creates
   a seam or compatibility path. It must not also implement feature behavior.

Start with the smallest safe behavior. If it exceeds the micro contract, split
it repeatedly:

1. Separate behavior-preserving prefactoring from feature behavior.
2. Split independent entry points, user flows, commands, endpoints, screens, or
   variants into separate behavior slices.
3. Use an additive compatibility seam or feature gate when an intermediate
   behavior must not be exposed yet.
4. Split mechanical migrations into batches of at most five production code
   files.

Do not bundle tickets merely because they belong to the same feature. A title
with two independent outcomes joined by "and" is a split signal. Broad cleanup,
polish, telemetry, or adjacent fixes belong in separate tickets unless they are
strictly required for the one outcome.

For a wide mechanical refactor, use expand-contract: add the compatible new
form, migrate callers in batches that each obey the micro contract, then remove
the old form after every migration ticket is complete. If no batch can land
green independently, surface that constraint instead of silently creating an
oversized ticket.

Give each ticket its blocking edges. A ticket with no blockers can start
immediately.

Before presenting the draft, verify every ticket against this gate:

- One primary outcome
- Behavior slice or enabling change
- Expected production code-file paths listed
- Declared budget between zero and five; zero is only for work with no
  production code
- Target of one to three production code files unless genuinely unavoidable
- A concrete "why this cannot be smaller" explanation for a budget of four or
  five
- Explicit non-goals
- Independently green and mergeable
- Only genuine blocking edges

This step is complete only when every ticket passes the gate.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket show:

- **Title**
- **Type**: behavior slice or enabling change
- **What it delivers**
- **Expected production code files**: exact paths
- **Production code-file budget**: declared maximum, never above five
- **Why this cannot be smaller**: required for budgets of four or five
- **Non-goals**
- **Blocked by**

Ask whether the granularity, file boundaries, and blocking edges are correct,
and whether any ticket should be split or merged. Iterate until the user
approves the breakdown.

### 5. Publish the tickets

Publish the approved tickets to the configured tracker:

- **Local files** - write one file per ticket under
  `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in
  dependency order. Never combine tickets into one file.
- **A real issue tracker** - publish one issue per ticket in dependency order so
  blocking edges can reference real identifiers. Use native blocking or
  sub-issue relationships when available; otherwise write the references in
  "Blocked by". Apply the `ready-for-agent` triage label unless instructed
  otherwise.

Do not close or modify a parent issue.

<local-ticket-template>

# <NN> - <Ticket title>

**Type:** Behavior slice | Enabling change

**What to build:** The single outcome this ticket delivers.

**Production code-file budget:** Maximum <N>, where N is no greater than 5.

**Expected production code files:**

- `path/to/file`

**Why this cannot be smaller:** Required when the budget is 4 or 5; otherwise
omit.

**Non-goals:**

- Explicitly excluded behavior, refactoring, or cleanup

**Blocked by:** The ticket numbers/titles that genuinely gate this work, or
"None - can start immediately".

**Status:** ready-for-agent

## Acceptance criteria

- [ ] Observable completion criterion

## Split guard

Stop and split this ticket before editing beyond its declared production
code-file budget, introducing another independent outcome, or expanding into
another subsystem.

</local-ticket-template>

<issue-template>

## Parent

A reference to the parent issue, if the source was an existing issue. Otherwise
omit this section.

## Type

Behavior slice | Enabling change

## What to build

The single outcome this ticket delivers.

## Production code-file budget

Maximum <N>, where N is no greater than 5.

## Expected production code files

- `path/to/file`

## Why this cannot be smaller

Required when the budget is 4 or 5; otherwise omit.

## Non-goals

- Explicitly excluded behavior, refactoring, or cleanup

## Acceptance criteria

- [ ] Observable completion criterion

## Blocked by

- A reference to each blocking ticket, or "None - can start immediately"

## Split guard

Stop and split this ticket before editing beyond its declared production
code-file budget, introducing another independent outcome, or expanding into
another subsystem.

</issue-template>

Code snippets usually go stale and should be omitted. Exact expected file paths
are required because they define the review boundary. A prototype snippet may
be included only when it records an implementation decision more precisely than
prose.

Work the frontier one ticket at a time with `/implement-micro`, clearing context
between tickets.
