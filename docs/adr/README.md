# Architecture decision records

Short records of decisions that are costly to reverse, and the reasoning behind them.

## Process

1. Copy the format below into `NNNN-short-title.md`, using the next number.
2. Open a pull request with status **Proposed**.
3. On merge, the status becomes **Accepted**. A later record can mark an earlier one **Superseded**.

Records are not edited after acceptance, apart from the status line. A changed decision gets a new record.

## Format

```markdown
# NNNN: Title

Status: Proposed | Accepted | Superseded by NNNN
Date: YYYY-MM-DD

## Context
What situation and constraints led to this decision.

## Decision
What we are doing.

## Alternatives considered
What else was on the table, and why it was not chosen.

## Consequences
What becomes easier, what becomes harder, and what we will need to revisit.
```

## Index

| Record | Status |
| --- | --- |
| [0001: Static, local-first application on GitHub Pages](0001-static-local-first-app.md) | Proposed |
| [0002: A normalized JSON document as the core](0002-json-document-core.md) | Proposed |
| [0003: Google Identity Services with Google Drive storage](0003-google-identity-and-drive-storage.md) | Proposed |
