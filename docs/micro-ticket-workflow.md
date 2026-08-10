# Micro Ticket Workflow

`to-tickets-micro` and `implement-micro` are drop-in, review-sized alternatives
to `/to-tickets` and `/implement`.

## Origin

These skills are opinionated variants of Matt Pocock's
[`/to-tickets` and `/implement` skills](https://github.com/mattpocock/skills).
In our usage, the original vertical-slice constraint could produce tickets with
a large implementation scope, which in turn led agents to open huge pull
requests that were difficult to review.

The micro variants preserve the original tracker, dependency, testing, review,
and commit workflow while prioritizing smaller, independently mergeable
changes. The original skills remain separate and can stay installed alongside
these variants.

## Scope model

Every micro ticket:

- Represents one pull request and one behavior or enabling change.
- Targets one to three production code files, with a hard maximum of five.
- Lists expected production code-file paths and explicit non-goals.
- Requires justification when its budget is four or five files.
- Stops and splits when implementation crosses its declared boundary.

Test files, fixtures, snapshots, documentation, lockfiles, and generated
artifacts do not count toward the production code-file budget.

## Workflow

1. Run `/to-tickets-micro` on a conversation, plan, or spec.
2. Review and approve the proposed file boundaries and blocking edges.
3. Run `/implement-micro` once per ready ticket in a fresh context.
