# Product plan

This plan narrows the [vision](vision.md) into phases that can be built and shipped one at a time. It should be read with the [requirements](requirements.md), which describe the user flow and functionality in detail, and with the [data model](data-model.md) and [architecture](architecture.md) documents.

Status: draft for review. Dates are deliberately absent, since each phase ends when its exit criteria are met.

## Product summary

Journease is a browser-based tool for building user journey maps and service blueprints. An experience is modeled as **nodes** assigned to **flows**, stored in an open **JSON document**, and shown through several views. The app is hosted as a static site on GitHub Pages. The first version is a local editor. After that, Google sign-in becomes required and maps are stored on a server, likely Firebase.

## Constraints that shape the plan

| Constraint | Consequence |
| --- | --- |
| Hosted on GitHub Pages | The app is static files only. Anything that needs a server (accounts, stored data) comes from a hosted service the app calls from the browser. |
| Google auth, required in the future | Phase 1 can ship without accounts. From Phase 2 the app is designed around a signed-in user. |
| Server-side storage, likely Firebase | The choice and its details are deferred to the start of Phase 2. Until then, persistence stays behind an adapter so the choice remains open. |
| JSON at the core | The schema and the operations on it are designed and tested before the interface. |
| Phone for capture, larger screens for review and presentation | The phone experience is optimized for recording a journey in the field, quickly and with little attention. Shaping, analysis, and presentation are optimized for larger screens. |
| Mobile first | The primary layout is a step-by-step view that fits a phone, and the wide grid is a second layout over the same map. Interactions cannot rely on hover, right-click, or a physical keyboard. |
| Small team | Each phase must leave something usable. Prefer libraries over custom infrastructure. |

## Core concepts

A short glossary. The [data model](data-model.md) has the full definitions.

- **Map**: one JSON document describing one experience.
- **Node**: one thing that happens, exists, or is felt at a point in the experience.
- **Kind**: the type of a node (customer action, touchpoint, backstage action, pain point, and so on).
- **Lane**: a row that groups nodes by who or what is involved. Lanes belong to blueprint layers (customer, frontstage, backstage, support).
- **Aspect** and **track**: an aspect is something recorded at every moment (emotion, channel, duration, owner, status). A track is the row that shows it.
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

Goal: one person can quickly assemble an experience flow, track the main aspects of each moment, and keep the result.

- Grid view: lanes and tracks by moments, grouped into phases, with journey and blueprint presets
- Rapid assembly: type and continue, paste a list, insert, reorder, and group into phases, all by touch or by keyboard
- Create, edit, move, and delete cards (nodes) in place
- Lane, phase, and moment management (add, rename, reorder, hide, remove)
- Flows: create, set the active flow, assign nodes, branch a variant, and focus a flow on the grid
- Tracks for the built-in aspects (emotion, channel, thought or quote, duration, owner, status), with fast entry and a display suited to each type
- Moment panel showing everything at one moment, and a card detail panel
- Mobile-first layout: a step list and moment page for small screens, and the grid for larger ones, both fully usable by touch
- Capture mode on phones: record steps as they happen, with automatic timing, quick notes, and one-tap marks, then sort the raw captures on a larger screen
- Undo and redo
- Automatic local persistence (IndexedDB)
- JSON import and export, with validation errors shown clearly
- Starter templates: blank journey map, blank service blueprint, one worked example
- Multiple maps in a local library

Out of scope for this phase: accounts, sync, sharing, graph view, image export. Maps made in this phase live only in the browser, and Phase 2 provides a way to bring them into an account.

Exit criteria: acceptance scenarios 1 to 5, 7, and 8 in the [requirements](requirements.md#acceptance-scenarios) pass, and the worked example survives a reload and round-trips through export and import unchanged.

### Phase 2: Accounts and cloud storage

Goal: every user has an account, and maps follow them across devices and can be shown to other people.

This phase starts with a decision record that settles the backend. The working assumption is Firebase (Authentication plus a database), described in [ADR 0003](adr/0003-google-sign-in-and-server-storage.md).

- A custom domain in place before sign-in ships
- Google sign-in, required to use the app
- Maps stored on the server, tied to the signed-in user
- Access rules enforced by the server: private by default, with sharing by invitation
- Import of local maps from Phase 1 into the account
- Handling for edits made on two devices, at minimum detecting the conflict and letting the user choose
- Export to PNG, SVG, and PDF
- Photo and voice note capture on phones, stored with the map
- Offline use with sync when the connection returns, and installation to the home screen
- Presentation mode for a flow, designed for larger screens
- Share a map with another Google account, with view or edit access
- Privacy policy and terms pages, and a way for a user to export and delete their data

Exit criteria: a map created on one device opens on another after sign-in, and a second Google account can open a shared map.

### Phase 3: Depth

Goal: the map carries insight, not only structure.

- Graph view for links and dependencies
- Table view for bulk editing
- Typed links between nodes, with the blueprint's vertical "supports" relationships drawn on the grid
- Actors and personas
- Custom aspects, targets, roll-ups, and heat map overlays
- Tracked values that differ by flow
- Summary panel and gap checks
- Evidence on cards: quotes, links, and files, alongside the photos and voice notes captured in Phase 2
- Custom card kinds with their own fields
- Pain point and opportunity scoring, with a derived opportunity list
- Filters and overlays (by flow, actor, kind, tag, property)
- Current state and future state, with a visual diff
- CSV import and export, Markdown export

Exit criteria: a map can answer "where is the pain, what causes it, and what are we proposing?" without a separate document.

### Phase 4: Collaboration and ecosystem

Goal: teams work on maps together, and maps connect to other tools.

- Comments on nodes
- Named versions and history
- Real-time co-editing, building on the Phase 2 backend (see [architecture](architecture.md#growth-path))
- Issue tracker links for opportunities (GitHub Issues first)
- Embeddable read-only viewer
- Command line tool: validate, convert, diff
- MCP server exposing map operations to AI agents
- AI-assisted drafting from a text description or transcript

Exit criteria: two people can edit the same map without overwriting each other, and an opportunity on the map shows the status of its linked issue.

### Later horizons

Nested maps and shared node libraries, workshop mode, a plugin system, analytics integrations, organization features, localization. These stay in the [vision](vision.md) until earlier phases show which ones matter.

## MVP definition

The MVP is the end of Phase 1. It is useful on its own for a solo practitioner, and it tests the ideas the product depends on: that the node and flow model can express real blueprints, that assembling a flow feels about as fast as typing a list, and that tracking aspects per moment is quick enough that people keep doing it.

## Measuring progress

Early on, with no analytics backend, the measures are qualitative and manual.

| Question | Measure |
| --- | --- |
| Is the model expressive enough? | Three or more real, published blueprints rebuilt in Journease without workarounds |
| Is the editor fast enough? | Time for a new user to produce a 5-phase, 5-lane blueprint from a template |
| Is the data portable? | Example maps round-trip through export, external edit, and import in CI |
| Does it work on a phone? | The same blueprint task completed on a phone, with the time compared to a laptop |
| Is it accessible? | Core editing tasks completed by keyboard alone and by touch alone, and automated accessibility checks pass |

Usage analytics can be considered after Phase 2, and only with a privacy-respecting approach that is documented before it ships.

## Risks

| Risk | Mitigation |
| --- | --- |
| The model is too rigid or too loose for real maps | Rebuild real blueprints as fixtures during Phase 0, before interface work |
| Photos and recordings are large, personal, and may include other people | Store media outside the map document, apply the same access rules, compress on the device, set size limits, and make deletion real |
| Field capture happens with poor or no connection | Local-first saving for captures, with offline sync treated as a Phase 2 requirement and not an enhancement |
| A dense grid is hard to use on a small screen | Make the step list and moment page the primary phone layout, design them first, and test on real phones from the first prototype |
| Maintaining two layouts doubles interface work | Both layouts share the same components for cards, values, and editors, and differ only in arrangement |
| Grid editing performance on large maps | Set a size budget (for example 500 nodes) and test against it from Phase 1 |
| Required sign-in adds friction for first-time visitors | Consider a read-only demo map on the landing page that needs no account |
| The backend choice is deferred, and early code could assume local-only storage | Keep persistence and authentication behind their own modules from Phase 1, and write the Phase 2 decision record before building on it |
| Holding user data brings cost and responsibility (quotas, billing, access rules, privacy, deletion requests) | Budget alerts, access rules tested in CI, and privacy and data handling documents written before launch |
| Dependence on one backend vendor | The map stays a portable JSON document, export is always available, and vendor calls stay inside the storage and auth modules |
| Sign-in setup details (consent screen, authorized domains, browser privacy changes) shift over time | Re-verify against current Google and Firebase documentation when Phase 2 starts |
| Scope creep from a wide vision | Each phase has exit criteria, and new ideas go to the vision document first |

## Decisions

The owner settled the open decisions on 2026-12-12. They can be revisited, and a change should be recorded here and in the documents it affects.

Before the first build:

1. **License.** MIT. The `LICENSE` file is added before outside contributions are accepted (see the [SDLC setup checklist](sdlc.md#phase-0-setup-checklist)).
2. **Interface stack.** TypeScript, React, and Vite, as recommended in [architecture](architecture.md#technology-choices), confirmed with a short spike in Phase 0.
3. **Naming of the time axis.** "Phase" and "moment" are kept.
4. **First tracked aspects.** Emotion, channel or touchpoint, customer thought or quote, duration, owner, and status, as in the [requirements catalog](requirements.md#suggested-catalog-of-built-in-aspects).
5. **Capture style.** Capture is mainly live, as the journey happens. Fast list entry (MOB-3) stays in Phase 1 for capture after the fact.
6. **Where tracked values live.** One value per moment in Phase 1. Values that differ by flow (TRK-8) come in Phase 3.
7. **Media in the first release.** Phase 1 captures text only. Photos and voice notes come in Phase 2, with file storage on the backend.
8. **Status.** Status is an optional aspect, not the center of the product.
9. **Blueprint structure at the start.** A new map starts simple, with customer actions and a few tracks, and blueprint layers are revealed as needed.

For Phase 2:

10. **When sign-in becomes required.** At the start of Phase 2, not in the first release. Phase 1 stays a local editor with no sign-in.
11. **Backend details.** Firebase remains the direction. The database, data layout, sharing model, and offline behavior are settled in the follow-up to [ADR 0003](adr/0003-google-sign-in-and-server-storage.md) when Phase 2 starts.
12. **Custom domain.** Journease moves to a custom domain before Google sign-in ships, because on the default `github.io` address the sign-in origin and browser storage are shared with every other Pages site on the account (see [architecture](architecture.md#hosting)).

Still open:

- Whether measured values keep a history over time (TRK-15, [requirements](requirements.md#decisions-on-the-questions-for-discussion)), which is placed late on purpose.
- The open questions in the [data model](data-model.md#open-questions), to settle during Phase 0.
