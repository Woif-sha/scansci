# Domain docs

This repository uses a single-context domain documentation layout.

## Before exploring

Read these sources when they exist and are relevant:

- `CONTEXT.md` at the repository root.
- ADRs under `docs/adr/`.

If either source is absent, proceed silently. Domain documentation is created only when terminology or a durable architectural decision needs to be recorded.

## Expected layout

```text
/
├── CONTEXT.md
├── docs/
│   └── adr/
└── SKILL.md
```

## Vocabulary and decisions

Use domain terms exactly as defined in `CONTEXT.md`. If a required concept is missing, reconsider whether the term belongs to the project or record the gap for domain modeling.

Surface conflicts with an existing ADR explicitly instead of silently overriding the decision.
