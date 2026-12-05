# Guidance for AI coding agents

Journease is a planned journey mapping and service blueprint tool: a static, local-first web app on GitHub Pages, built around a JSON map document of nodes assigned to flows. The repository currently contains documentation only.

## Read first

- `docs/product-plan.md` for scope and the current phase
- `docs/data-model.md` before touching anything related to the map document
- `docs/architecture.md` for structure and technology choices
- `docs/sdlc.md` for process

## Rules

- All document changes go through operations in `packages/core`. Views never mutate the document directly.
- `packages/core` stays free of browser and framework dependencies.
- Persistence goes through the storage adapter interface.
- Any change to the document shape updates `docs/data-model.md` in the same pull request and follows the schema change rules in `docs/sdlc.md`.
- No secrets in the repository or client bundle. The Google OAuth client ID is public, and a client secret must never be added.
- Keep sign-in optional. Local use must not depend on the network.
- Interface work must be keyboard accessible.

## Conventions

- Conventional Commits: `type(scope): summary`, scopes `core`, `web`, `storage`, `auth`, `infra`
- Work on a branch, open a draft pull request, squash merge
- Add a `CHANGELOG.md` line under "Unreleased" for user-visible changes
- Writing style in docs: plain and measured, and no em dashes

## Commands

To be added with the Phase 0 scaffolding (install, dev server, lint, typecheck, test, build).
