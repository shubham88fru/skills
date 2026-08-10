# Micro ticket skills

Drop-in, review-sized alternatives to `/to-tickets` and `/implement`:

- `/to-tickets-micro` turns a plan, spec, or conversation into dependency-linked
  tickets sized for small pull requests.
- `/implement-micro` implements exactly one of those tickets while enforcing its
  production code-file budget.

Both skills target one to three production code files per ticket and enforce a
hard maximum of five. Test files, fixtures, snapshots, documentation, lockfiles,
and generated artifacts do not count toward that limit.

## Install

Install both skills from a local checkout:

```bash
skills install ./to-tickets-micro --global --all --yes
skills install ./implement-micro --global --all --yes
```

Install from GitHub:

```bash
git clone https://github.com/shubham88fru/skills.git
cd skills
skills install ./to-tickets-micro --global --all --yes
skills install ./implement-micro --global --all --yes
```

The original skills remain installed. Invoke the replacements explicitly with
`/to-tickets-micro` and `/implement-micro`.
