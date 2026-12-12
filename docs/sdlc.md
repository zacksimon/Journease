# SDLC and repository management

How work moves from idea to production in this repository. The process is sized for a solo maintainer working with AI coding agents, and it leaves room for more contributors without restructuring.

## Principles

- `main` is always deployable, and what is on `main` is what is live.
- Small changes, merged often, each one reviewed through a pull request.
- Automated checks carry the weight that a second human reviewer would carry on a larger team.
- Documentation and decisions live in the repository next to the code.
- The data model gets stricter change control than the interface, because files outlive releases.

## Work tracking

**GitHub Issues** hold all planned work. **Milestones** match the roadmap phases in the [product plan](product-plan.md). A **GitHub Project** board gives the working view.

| Board column | Meaning |
| --- | --- |
| Backlog | Captured, not yet shaped |
| Ready | Meets the definition of ready |
| In progress | Has an assignee and a branch |
| In review | Pull request open |
| Done | Merged and deployed |

**Epics** are tracking issues with a task list of child issues, one per roadmap bullet that is too large for a single pull request.

### Labels

| Group | Labels |
| --- | --- |
| Type | `type:feature`, `type:bug`, `type:chore`, `type:docs`, `type:spike`, `type:epic` |
| Area | `area:core`, `area:web`, `area:storage`, `area:auth`, `area:infra`, `area:docs`, `area:design` |
| Priority | `priority:high`, `priority:medium`, `priority:low` |
| Status | `needs-triage`, `blocked`, `good first issue` |
| Special | `schema-change`, `breaking`, `accessibility`, `security` |

### Definition of ready

An issue is ready when it states the user-facing outcome, has acceptance criteria that can be checked, notes any schema impact, and is small enough for one pull request (or is marked as an epic).

### Definition of done

- Acceptance criteria met
- Tests added or updated, and all checks pass
- Interface changes work at phone width with touch, and with a keyboard, and accessibility has been considered
- Documentation updated (user-facing docs, data model, or an ADR as applicable)
- Changelog entry present for user-visible changes
- Deployed from `main` and verified on the live site

## Branching

Trunk-based development with short-lived branches.

- `main` is the only long-lived branch. It is protected.
- Work happens on a branch created from `main`, named `<type>/<short-topic>` (for example `feat/flow-highlight`, `fix/import-validation`, `docs/data-model`). Branches created by tooling or agent sessions may use their own generated names.
- Branches should live for days, not weeks. Larger features merge in slices behind a feature flag.
- No `develop` or release branches while there is a single deployed version.

### Protection for `main`

Configured as a repository ruleset:

- Changes arrive through pull requests only
- Required status checks: lint, typecheck, unit tests, build, and end-to-end smoke tests once they exist
- Branch must be up to date before merging
- Linear history (squash merges)
- No force pushes and no deletion
- Required approvals: 0 while there is one maintainer, 1 once there are regular contributors

## Commits and pull requests

**Commits** follow [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): summary`, with types `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`, `build`, `ci`. Scopes match the areas above (`core`, `web`, `storage`, `auth`, `infra`).

**Pull requests:**

- Open as a draft early, and mark ready when checks pass
- Title in Conventional Commits form, since it becomes the squash commit message
- Link the issue (`Closes #123`)
- Fill in the [template](../.github/pull_request_template.md), including screenshots for interface changes
- Keep them reviewable: one concern per pull request, ideally under about 400 changed lines excluding generated files
- Merge by squash, then delete the branch

**Review.** With one maintainer, the review step is a self-review of the diff after a pause, supported by automated checks and optionally an AI review pass. Changes labeled `schema-change`, `security`, or touching authentication get a deliberate second look before merge, whatever the team size.

## Continuous integration

A GitHub Actions workflow runs on every pull request and on pushes to `main`.

| Job | What it checks |
| --- | --- |
| Lint and format | Code style and common mistakes |
| Typecheck | TypeScript across the workspace |
| Unit tests | `core` operations, validation, migrations, and selectors, with a coverage threshold on `core` |
| Schema check | Example maps validate, and the generated JSON Schema matches the committed copy |
| Build | Production build of the web app |
| End-to-end smoke | Playwright against the built app, in a phone-sized touch profile and a desktop profile: create a map, add steps, track values, reload, export |
| Accessibility | Automated axe checks on main screens within the end-to-end run |

Supporting automation:

- Dependabot for dependency and Actions updates, grouped weekly
- CodeQL code scanning
- Secret scanning and push protection
- A bundle size report on pull requests once the app has real content

## Continuous delivery

- **Production.** Every merge to `main` builds the app and deploys it to GitHub Pages using the official Pages actions, through the `github-pages` environment. Pages is set to deploy from GitHub Actions, not from a branch.
- **Previews.** GitHub Pages does not provide per-pull-request previews. To begin with, each pull request uploads the built site as a workflow artifact that can be downloaded and served locally. If previews become important, options are publishing each pull request to a subfolder or using a host that has previews built in.
- **Rollback.** Revert the offending commit on `main`, which redeploys the previous state. Because saved maps outlive any deployment, a rollback must never be paired with a schema downgrade (see below).
- **Feature flags.** Unfinished features merge behind simple build-time or local-storage flags, so `main` stays releasable.

### Configuration

The app is static, so nothing secret can be part of the build. Build-time configuration is passed as environment variables.

| Setting | Where it lives | Notes |
| --- | --- | --- |
| Backend web config (for example the Firebase project config or an OAuth client ID) | Repository variable | Public by design. Access is controlled by server-side rules, not by hiding these values. Never put a client secret or service account key in this repository or in the build. |
| Base path | Build config | `/Journease/` on the default Pages address, `/` on a custom domain |

## Versioning and releases

Two version numbers are tracked separately.

- **App version** follows [Semantic Versioning](https://semver.org/). It stays below 1.0 until the end of Phase 2. Each roadmap phase ends with a minor release.
- **Schema version** is a single integer in every map file. See the next section.

Release process:

1. User-visible changes add a line to `CHANGELOG.md` under "Unreleased" in the same pull request. (This can later be automated from commit messages with a tool such as release-please.)
2. To cut a release, move "Unreleased" under a new version heading, tag `vX.Y.Z` on `main`, and publish a GitHub Release with the notes.
3. The live site always tracks `main`. Tags mark points that are worth describing, and they are not deployment gates.

## Schema change management

Map files are long lived and may be stored where we cannot reach them, so schema changes follow extra rules.

- Any change to the document shape is labeled `schema-change` and updates [data-model.md](data-model.md) in the same pull request.
- Additive, optional fields do not bump `schemaVersion`.
- A change that older readers would misread bumps `schemaVersion` and must include a forward migration, fixture files for the old and new versions, and a test that migrates one to the other.
- Older schema files stay published at their URLs.
- The app never writes a version lower than the one it read. If it opens a file newer than it understands, it opens it read-only and says so.
- Decisions with wide effect are recorded as an ADR first.

## Testing strategy

| Level | Scope | Tools |
| --- | --- | --- |
| Unit | `core`: every operation, integrity rule, selector, and migration | Vitest |
| Property-based | Operation invariants: a valid document stays valid after any operation, and applying the inverse patch restores the original | fast-check with Vitest |
| Fixture | Example maps validate and round-trip through export and import unchanged | Vitest |
| Component | Interactive components, with keyboard behavior | Vitest and Testing Library |
| End-to-end | The acceptance scenarios in a real browser, run in phone and desktop profiles | Playwright with device emulation |
| Device | A manual pass on a real iPhone and a real Android phone before each phase release, since emulation does not catch on-screen keyboard and gesture problems | Manual |
| Accessibility | Automated checks in end-to-end runs, and a manual keyboard and screen reader pass before each phase release | axe |
| Performance | Large generated fixture against the 500-node budget, with CPU throttling to approximate a mid-range phone, and a bundle size budget | Playwright traces |

Sign-in and server storage are tested in CI against a mocked adapter or a local emulator, and server access rules get their own tests. A short manual check against the real services comes before each release that touches them.

## Documentation

| Document | Purpose | Update when |
| --- | --- | --- |
| `README.md` | What the project is and where to start | Status or setup changes |
| `docs/vision.md` | The widest scope | New ideas arrive or direction shifts |
| `docs/product-plan.md` | Phases and scope | A phase starts or ends, or scope moves |
| `docs/requirements.md` | User flow and functional requirements | Behavior is added, cut, or reprioritized |
| `docs/data-model.md` | The document format | Any schema change |
| `docs/architecture.md` | Technical shape | Structure or key technology changes |
| `docs/adr/` | Why significant decisions were made | A decision is proposed, accepted, or superseded |
| `CONTRIBUTING.md` | How to contribute | Process changes |
| `CHANGELOG.md` | What changed for users | Every user-visible change |
| `CLAUDE.md` | Guidance for AI coding agents | Conventions or commands change |

## Security and privacy

- No secrets in the repository or the client bundle
- Request only basic profile information at sign-in, and no wider Google scopes unless a feature needs them
- Once data is stored on a server: access rules deny by default, are reviewed like code, and are tested in CI
- Backend changes (rules, indexes, configuration) are kept in the repository and deployed through a workflow, not edited by hand in a console
- Content security policy set in the page, since Pages cannot send custom headers
- Captured photos and recordings can contain personal data about other people: they follow the same access rules as their map, and deletion removes the stored file
- Treat imported files as untrusted input: validate before use, and sanitize any rich text before rendering
- A `SECURITY.md` with a private reporting route is added before the first public release
- A privacy policy, and a documented way for users to export and delete their data, are published before sign-in is opened to the public

## Working with AI agents

- Agents work on branches and open draft pull requests, the same as people.
- `CLAUDE.md` holds the conventions an agent needs: commands, structure, and the rules above in short form.
- An agent-authored pull request gets the same checks and the same human decision to merge.
- Schema changes proposed by an agent are reviewed against [data-model.md](data-model.md) before any implementation is merged.

## Phase 0 setup checklist

Repository settings that have to be made by the owner in GitHub or Google Cloud.

- [ ] Add the MIT `LICENSE` file (MIT chosen on 2026-12-12)
- [ ] Enable GitHub Pages with "GitHub Actions" as the source
- [ ] Add a ruleset protecting `main` as described above
- [ ] Set merge options: allow squash merging only, delete branches on merge
- [ ] Create the labels and the phase milestones
- [ ] Create the GitHub Project board
- [ ] Enable Dependabot alerts, secret scanning, and push protection
- [ ] Add repository topics and the Pages URL to the repository description

And in code, through pull requests:

- [ ] Workspace scaffolding (`apps/web`, `packages/core`)
- [ ] Lint, format, and typecheck configuration
- [ ] CI workflow
- [ ] Pages deployment workflow
- [ ] Dependabot and CodeQL configuration
- [ ] First example maps in `examples/`

Before Phase 2:

- [ ] Write the backend decision record (ADR 0003 follow-up)
- [ ] Create the backend project (likely Firebase), enable Google sign-in, and authorize the Pages domain and localhost
- [ ] Set up a separate backend project or emulator for development and tests, plus budget alerts
- [ ] Set up a custom domain before Google sign-in ships, and authorize it with the backend
- [ ] Publish privacy policy and terms pages
