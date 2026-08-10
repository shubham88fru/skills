# Agent Skills

A collection of reusable skills for AI coding agents. The repository can contain
original workflows as well as opinionated variants of existing skills.

## Skills

| Skill | Purpose | Notes |
| --- | --- | --- |
| [`to-tickets-micro`](./to-tickets-micro) | Break plans and specs into dependency-linked tickets sized for small pull requests. | Part of the [micro ticket workflow](./docs/micro-ticket-workflow.md). |
| [`implement-micro`](./implement-micro) | Implement exactly one review-sized ticket while enforcing its production code-file budget. | Part of the [micro ticket workflow](./docs/micro-ticket-workflow.md). |

## Install

Install a specific skill at user scope:

```bash
gh skill install shubham88fru/skills <skill-name> --scope user
```

For example:

```bash
gh skill install shubham88fru/skills to-tickets-micro --scope user
```

Preview a skill before installing it:

```bash
gh skill preview shubham88fru/skills <skill-name>
```

Install every skill only when you deliberately want the entire collection:

```bash
gh skill install shubham88fru/skills --all --scope user
```

## Local development

Install one skill from a local checkout:

```bash
gh skill install . <skill-name> --from-local --scope user
```

Validate all skills before publishing:

```bash
gh skill publish --dry-run
```

## Repository layout

Each top-level skill directory contains a required `SKILL.md` and may include
optional scripts, references, assets, or agent-specific metadata:

```text
skill-name/
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
|-- references/
|-- scripts/
`-- assets/
```

Add each new skill to the catalog above so users can discover and install it
individually.

## Publish

Publish a tagged GitHub release:

```bash
gh skill publish --tag v1.0.0
```
