# Guidance for AI coding agents

Journease is a planned journey mapping and service blueprint tool: a static web app on GitHub Pages, built around a JSON map document of nodes assigned to flows. The repository currently contains documentation only.

## Read first

- `docs/product-plan.md` for scope and the current phase
- `docs/requirements.md` for intended behavior, with requirement IDs to cite in issues and pull requests
- `docs/data-model.md` before touching anything related to the map document
- `docs/architecture.md` for structure and technology choices
- `docs/sdlc.md` for process

## Rules

- All document changes go through operations in `packages/core`. Views never mutate the document directly.
- `packages/core` stays free of browser and framework dependencies.
- Persistence goes through the storage adapter interface.
- Any change to the document shape updates `docs/data-model.md` in the same pull request and follows the schema change rules in `docs/sdlc.md`.
- No secrets in the repository or client bundle. Public identifiers such as an OAuth client ID or Firebase web config are fine. Client secrets and service account keys must never be added.
- Phase 1 is a local editor with no sign-in. From Phase 2, Google sign-in is planned to be required, with maps stored on a server (likely Firebase). Keep authentication and persistence behind their own modules so that change stays contained.
- Mobile first: design and build each interface change for a 360 pixel wide touch screen first, then extend it for wider screens. Nothing may depend on hover, and every drag needs a non-drag alternative.
- Interface work must also be keyboard accessible.

## Conventions

- Conventional Commits: `type(scope): summary`, scopes `core`, `web`, `storage`, `auth`, `infra`
- Work on a branch, open a draft pull request, squash merge
- Add a `CHANGELOG.md` line under "Unreleased" for user-visible changes
- Writing style in docs: plain and measured, and no em dashes

## Commands

To be added with the Phase 0 scaffolding (install, dev server, lint, typecheck, test, build).
