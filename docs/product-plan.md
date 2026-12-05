# Product plan

This plan narrows the [vision](vision.md) into phases that can be built and shipped one at a time. It should be read with the [data model](data-model.md) and [architecture](architecture.md) documents.

Status: draft for review. Dates are deliberately absent, since each phase ends when its exit criteria are met.

## Product summary

Journease is a browser-based tool for building user journey maps and service blueprints. An experience is modeled as **nodes** assigned to **flows**, stored in an open **JSON document**, and shown through several views. It is hosted as a static site on GitHub Pages, works locally without an account, and uses Google sign-in to sync maps to the user's own Google Drive.

## Constraints that shape the plan

| Constraint | Consequence |
| --- | --- |
| Hosted on GitHub Pages | Static files only. No server code, no server-side secrets, no response headers we control. |
| Google auth | Sign-in and authorization happen entirely in the browser through Google Identity Services. |
| JSON at the core | The schema and the operations on it are designed and tested before the interface. |
| Small team | Each phase must leave something usable. Prefer libraries over custom infrastructure. |

## Core concepts

A short glossary. The [data model](data-model.md) has the full definitions.

- **Map**: one JSON document describing one experience.
- **Node**: one thing that happens, exists, or is felt at a point in the experience.
- **Kind**: the type of a node (customer action, touchpoint, backstage action, pain point, and so on).
- **Lane**: a row that groups nodes by who or what is involved. Lanes belong to blueprint layers (customer, frontstage, backstage, support).
- **Phase** and **moment**: the time axis. Phases are the large stages, and moments are the columns within them.
- **Flow**: a named, ordered path through nodes. Nodes can belong to many flows.
- **Link**: a typed relationship between two nodes that is not about sequence (supports, triggers, depends on).
- **View**: a saved way of looking at the map (grid, flow, graph, table).

## Primary use cases

1. **Blueprint a service from scratch.** Start from a template, add phases and lanes, fill in nodes, connect the customer's actions to what supports them.
2. **Map multiple paths.** Define the happy path as a flow, then add variants that reuse the shared nodes and branch where they differ.
3. **Find and frame problems.** Mark pain points and opportunities against the moments where they occur, and see where they cluster.
4. **Share and present.** Export a clean image or PDF, or walk stakeholders through a flow in presentation mode.
5. **Work with the data.** Export the JSON, edit it with a script or an AI assistant, import it back, and trust that it validates.

## Roadmap

### Phase 0: Foundations

Goal: a repository that builds, tests, and deploys, with the data model defined in code.

- Repository scaffolding, tooling, CI, and deployment to GitHub Pages (see [SDLC](sdlc.md))
- `core` package: schema v1, validation, ID generation, and the first operations (add, update, move, and remove for nodes, lanes, phases, moments, flows, and links)
- Published JSON Schema file and two or three example maps used as test fixtures
- A placeholder app shell deployed at the Pages URL

Exit criteria: a pull request merged to `main` deploys automatically, and the example maps validate in CI.

### Phase 1: Local editor (MVP)

Goal: one person can build a real blueprint in the browser and keep it.

- Blueprint grid view: lanes by moments, grouped into phases
- Create, edit, move, and delete nodes, with keyboard support
- Lane, phase, and moment management (add, rename, reorder, remove)
- Flows: create, assign nodes, reorder the path, highlight a flow on the grid
- Node detail panel: kind, title, description, tags
- Undo and redo
- Automatic local persistence (IndexedDB)
- JSON import and export, with validation errors shown clearly
- Starter templates: blank journey map, blank service blueprint, one worked example
- Multiple maps in a local library

Out of scope for this phase: accounts, sync, sharing, graph view, image export.

Exit criteria: the worked example can be rebuilt from blank using only the interface, survives a reload, and round-trips through export and import unchanged.

### Phase 2: Sign-in, sync, and sharing

Goal: maps follow the user across devices and can be shown to other people.

- Google sign-in
- Google Drive storage: save, open, and list maps as `.journease.json` files in the user's Drive
- Conflict detection when a file changed elsewhere, with a choice to keep either or both
- Export to PNG, SVG, and PDF
- Read-only presentation mode for a flow
- Sharing through Drive permissions (people the file is shared with can open it in Journease)
- Privacy policy and terms pages, which Google requires for a published OAuth app

Exit criteria: a map created on one device opens on another after sign-in, and a second Google account can open a shared map.

### Phase 3: Depth

Goal: the map carries insight, not only structure.

- Graph view for links and dependencies
- Table view for bulk editing
- Typed links between nodes, with the blueprint's vertical "supports" relationships drawn on the grid
- Actors and personas
- Emotion curve on the journey view
- Evidence attachments (quotes, links, images) on nodes
- Custom properties and custom node kinds
- Pain point and opportunity scoring, with a derived opportunity list
- Filters and overlays (by flow, actor, kind, tag, property)
- Current state and future state, with a visual diff
- CSV import and export, Markdown export

Exit criteria: a map can answer "where is the pain, what causes it, and what are we proposing?" without a separate document.

### Phase 4: Collaboration and ecosystem

Goal: teams work on maps together, and maps connect to other tools.

- Comments on nodes
- Named versions and history
- Real-time co-editing (this requires a sync service, see [architecture](architecture.md#growth-path))
- Issue tracker links for opportunities (GitHub Issues first)
- Embeddable read-only viewer
- Command line tool: validate, convert, diff
- MCP server exposing map operations to AI agents
- AI-assisted drafting from a text description or transcript

Exit criteria: two people can edit the same map without overwriting each other, and an opportunity on the map shows the status of its linked issue.

### Later horizons

Nested maps and shared node libraries, workshop mode, a plugin system, analytics integrations, organization features, localization. These stay in the [vision](vision.md) until earlier phases show which ones matter.

## MVP definition

The MVP is the end of Phase 1. It is useful on its own for a solo practitioner, and it proves the two riskiest ideas: that the node and flow model can express real blueprints, and that a grid editor over that model feels fast enough to replace a whiteboard for this job.

## Measuring progress

Early on, with no analytics backend, the measures are qualitative and manual.

| Question | Measure |
| --- | --- |
| Is the model expressive enough? | Three or more real, published blueprints rebuilt in Journease without workarounds |
| Is the editor fast enough? | Time for a new user to produce a 5-phase, 5-lane blueprint from a template |
| Is the data portable? | Example maps round-trip through export, external edit, and import in CI |
| Is it accessible? | Core editing tasks completed by keyboard alone, and automated accessibility checks pass |

Usage analytics can be considered after Phase 2, and only with a privacy-respecting approach that is documented before it ships.

## Risks

| Risk | Mitigation |
| --- | --- |
| The model is too rigid or too loose for real maps | Rebuild real blueprints as fixtures during Phase 0, before interface work |
| Grid editing performance on large maps | Set a size budget (for example 500 nodes) and test against it from Phase 1 |
| Browser-only Google auth has short-lived tokens and changing browser privacy rules | Keep sign-in optional, isolate it behind one module, and re-verify against current Google documentation when Phase 2 starts |
| Google OAuth verification takes longer than expected | Use the narrowest Drive scope, and start the consent screen and policy pages early in Phase 2 |
| Real-time collaboration needs a backend that GitHub Pages cannot host | Defer to Phase 4, and keep storage behind an adapter so a sync service can be added without rewriting the app |
| Scope creep from a wide vision | Each phase has exit criteria, and new ideas go to the vision document first |

## Open decisions

These need an owner's call. Each has a recommendation so work is not blocked.

1. **License.** The repository is public and has no license. Recommendation: choose before accepting outside contributions (MIT or Apache-2.0 for permissive, AGPL-3.0 if hosted forks should stay open).
2. **Storage after sign-in.** Recommendation: Google Drive with the per-file scope, as described in [ADR 0003](adr/0003-google-identity-and-drive-storage.md). The alternative is Firebase (Auth plus Firestore), which brings real-time sync sooner at the cost of a hosted database and usage limits.
3. **Custom domain.** Recommendation: start on the default `github.io` address and move to a custom domain before promoting the product, for the reasons in [architecture](architecture.md#hosting).
4. **Naming of the time axis.** "Phase" and "moment" are working names. Alternatives are "stage" and "step".
5. **Interface framework and canvas library.** Recommendation in [architecture](architecture.md#technology-choices), to be confirmed with a short spike in Phase 0.
