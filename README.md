# Micro ticket skills

Drop-in, review-sized alternatives to `/to-tickets` and `/implement`:

- `/to-tickets-micro` turns a plan, spec, or conversation into dependency-linked
  tickets sized for small pull requests.
- `/implement-micro` implements exactly one of those tickets while enforcing its
  production code-file budget.

Both skills target one to three production code files per ticket and enforce a
hard maximum of five. Test files, fixtures, snapshots, documentation, lockfiles,
and generated artifacts do not count toward that limit.

## Origin

These are opinionated variants of Matt Pocock's
[`/to-tickets` and `/implement` skills](https://github.com/mattpocock/skills).
They were created because the original vertical-slice constraint could produce
tickets with a large implementation scope, which in turn led agents to open
huge pull requests that were difficult to review. The micro variants preserve
the original workflow while prioritizing smaller, independently mergeable
changes.

## Install

Install both skills directly from GitHub at user scope:

```bash
gh skill install shubham88fru/skills --all --scope user
```

Install only one skill:

```bash
gh skill install shubham88fru/skills to-tickets-micro --scope user
gh skill install shubham88fru/skills implement-micro --scope user
```

Install both from a local checkout while developing:

```bash
gh skill install . --all --from-local --scope user
```

## Publish

Validate and publish a tagged GitHub release:

```bash
gh skill publish --dry-run
gh skill publish --tag v1.0.0
```

The original skills remain installed. Invoke the replacements explicitly with
`/to-tickets-micro` and `/implement-micro`.
