# Architecture

This describes the intended technical shape of Journease. Nothing here is built yet. Decisions with lasting consequences are recorded as [ADRs](adr/README.md).

## Overview

Journease is a static single-page application, and all application logic runs in the browser. Phase 1 is a local editor with no backend. From Phase 2, Google sign-in is required and maps are stored on a hosted backend, likely Firebase, which the app calls directly from the browser.

```
+--------------------------------------------------------------+
|  Browser                                                     |
|                                                              |
|  +--------------------+      +---------------------------+   |
|  |  Web app (views,   | uses |  core (schema, validate,  |   |
|  |  editor, panels)   +----->+  operations, migrations)  |   |
|  +---------+----------+      +---------------------------+   |
|            |                                                 |
|            v                                                 |
|  +--------------------+                                      |
|  |  Storage adapters  |                                      |
|  +--+-------+-------+-+                                      |
|     |       |       |                                        |
+-----|-------|-------|----------------------------------------+
      v       v       v
  IndexedDB  File   Hosted backend, likely Firebase
  (Phase 1,  import/  (Phase 2: Google sign-in,
  then cache) export   maps stored per user)
```

Three boundaries matter:

1. **`core` knows nothing about the interface or storage.** It is plain TypeScript with no browser dependencies, so it also runs in Node for the command line tool, tests, and an MCP server.
2. **The app changes documents only through `core` operations.** No view writes to the document directly.
3. **Persistence sits behind a storage adapter interface.** The app does not know whether a map came from IndexedDB, a file, or the backend. Authentication sits behind a similar boundary.

## Planned repository layout

A small monorepo, so the model can be versioned and tested separately from the interface.

```
.
├── apps/
│   └── web/                 # the single-page application
├── packages/
│   └── core/                # schema, validation, operations, migrations
├── examples/                # example .journease.json maps, also used as fixtures
├── docs/                    # product and engineering documentation
│   └── adr/                 # architecture decision records
└── .github/                 # workflows, issue and pull request templates
```

Later additions would be `packages/cli`, `packages/mcp`, and `packages/viewer` (the embeddable read-only viewer).

## Technology choices

The core stack of TypeScript, React, and Vite was chosen on 2026-12-12 and is confirmed with a short spike in Phase 0. The other rows are recommendations to confirm then. The preference throughout is for widely used, well-documented tools.

| Area | Recommendation | Notes |
| --- | --- | --- |
| Language | TypeScript, strict mode | Shared types between `core` and the app |
| Package manager | pnpm workspaces | Suits a small monorepo |
| Build | Vite | Static output that suits GitHub Pages |
| Interface | React | Large ecosystem for canvas and accessibility libraries |
| Schema | Zod as the source, with JSON Schema generated from it | One definition gives types, runtime validation, and the published schema. TypeBox is a reasonable alternative. |
| State | A small store (Zustand) holding the document, with Immer producing patches | Patches drive undo, history, and sync |
| Step layout | Standard responsive components | The primary layout on phones: a step list and a moment page |
| Grid view | Custom layout with CSS grid | The wide-screen layout. It benefits from full control, including accessibility. |
| Styling | Mobile-first CSS with container queries | Base styles target a phone, and wider layouts are added on top |
| Input | Pointer events, with a drag library that supports touch and keyboard | One code path for touch, mouse, and pen |
| Graph view | React Flow (xyflow) | Phase 3. Check its license terms when adopting. |
| Local storage | IndexedDB through a thin wrapper | Larger and more robust than localStorage |
| Unit tests | Vitest | |
| End-to-end tests | Playwright | |
| Lint and format | ESLint and Prettier, or Biome | Pick one setup in Phase 0 |

## Hosting

GitHub Pages serves the built app from this repository, deployed by a GitHub Actions workflow (see [SDLC](sdlc.md#continuous-delivery)). The repository is public, which the free Pages tier requires.

Things to account for:

- **Base path.** A project site is served from `/Journease/`, so the build must set that base path. A custom domain removes it.
- **Client-side routing.** Pages has no rewrite rules. Use hash-based routes, or the `404.html` fallback technique. Hash routes are the simpler starting point.
- **No custom response headers.** A content security policy has to be set with a `<meta>` tag, and some header-only protections are unavailable.
- **Shared origin.** Every project site of an account is served from the same origin (`<account>.github.io`). Browser storage and the OAuth authorized origin are scoped to the origin, not the path, so they are shared with any other site published under the same account. A custom domain gives Journease an origin of its own, so Journease moves to one before Google sign-in ships in Phase 2.
- **Service limits.** Pages has soft limits on site size and bandwidth that a static app is unlikely to approach.

## Authentication and authorization

The direction is required Google sign-in backed by a hosted service, likely Firebase Authentication. See [ADR 0003](adr/0003-google-sign-in-and-server-storage.md). The design is deferred to the start of Phase 2, and this section records what is already known.

- **Phase 1 has no sign-in.** It is a local editor, and it exists to prove the model and the editing experience.
- **From Phase 2, sign-in is required.** The app is designed around a signed-in user, and there is one storage path, not a signed-out mode maintained in parallel.
- **A static site can do this.** The browser talks to the authentication service directly. The service's web configuration is public by design, and the Pages domain is registered with it as an authorized domain.
- **Protection comes from server-side rules.** Because the client is public code, every read and write is checked by the backend against the signed-in user. Rules deny by default, live in this repository, and are tested.
- **Only basic profile information is requested** at sign-in (name, email, picture), with no wider Google scopes unless a later feature needs them.
- **The project becomes a holder of user data**, which brings a privacy policy, export and deletion, and cost monitoring into scope.

Setup details (consent screen, authorized domains, browser sign-in behavior) change over time, so they should be checked against current Google and Firebase documentation when Phase 2 starts.

The authentication boundary the app codes against is small:

```ts
interface AuthProvider {
  currentUser(): User | null;
  onChange(listener: (user: User | null) => void): () => void;
  signIn(): Promise<User>;
  signOut(): Promise<void>;
}
```

## Storage

```ts
interface StorageAdapter {
  list(): Promise<MapSummary[]>;
  load(id: string): Promise<{ doc: MapDocument; revision: string }>;
  save(id: string, doc: MapDocument, baseRevision?: string): Promise<{ revision: string }>;
  remove(id: string): Promise<void>;
}
```

| Adapter | Phase | Behavior |
| --- | --- | --- |
| IndexedDB | 1 | The only store in Phase 1. Afterward it may serve as a local cache, depending on the offline decision. |
| File | 1 | Import and export of `.journease.json`. This stays available in every phase, so users can always take their data with them. |
| Hosted backend | 2 | Maps stored per signed-in user, with sharing enforced by server-side rules. Likely Firebase. |

Questions left for the Phase 2 decision record include which database to use, whether a map is stored as one record or split into parts, how offline editing and conflicts are handled, and how Phase 1 maps are imported into an account. The interface above is a starting point, and it may gain a subscription method if the backend pushes live changes.

**Conflicts.** `baseRevision` lets an adapter detect that a map changed elsewhere since it was loaded. The minimum behavior is to stop and ask the user which version to keep. Because changes are recorded as patches against stable IDs, automatic merging and real-time editing are realistic later steps.

## Rendering and views

Each view is a pure function of the document plus view settings. Views read derived data through shared selectors in `core` (for example "nodes in this cell", "flows through this node", "links crossing the line of visibility"), so different views agree with each other.

Image and PDF export render the same view components to SVG, so exports match what is on screen.

## Quality attributes

- **Mobile first.** The interface is designed at 360 pixels wide first. Layout adapts to available width, nothing depends on hover, and touch targets are at least 44 points. Views share components for cards, values, and editors, so the step layout and the grid stay consistent.
- **Performance.** Budget: smooth editing on a map of 500 nodes on a mid-range phone and a mid-range laptop, and a small initial download so the app opens quickly on a mobile connection. Measured from Phase 1 with a generated large fixture and a bundle size budget.
- **Accessibility.** Target WCAG 2.2 AA. The grid follows established keyboard patterns for grids, the step list and table views provide non-spatial ways to read and edit a map, and every drag interaction has a non-drag alternative.
- **Offline and installable.** Field capture on a phone cannot depend on signal. Captures are written to local storage first and synced when a connection is available. A web app manifest and service worker (Phase 2) let the app be added to a home screen and opened offline.
- **Media.** Photos and voice notes (Phase 2) are captured through the browser's camera and microphone access, compressed on the device, queued locally, and uploaded to file storage on the backend. The map document refers to them by ID. Browser support for these capabilities on iOS and Android should be confirmed with a spike before Phase 2.
- **Privacy.** No analytics by default. Third-party requests are limited to sign-in and the storage backend, and what is collected is documented before Phase 2 ships.
- **Resilience.** Validation on every load, a backup copy before any migration, and no loss of in-progress edits when a save fails.

## Growth path

The Phase 2 backend is the base for later server-dependent features. The static app stays the product, and services are added only when a feature needs one.

| Need | Option |
| --- | --- |
| Real-time co-editing | Live updates from the backend database, or a CRDT library such as Yjs with a relay. The document's keyed, normalized shape suits both. |
| Roles, teams, and workspaces | Extensions of the Phase 2 access rules and data layout |
| Integrations that need secrets (issue trackers, AI providers) | Serverless functions on the backend platform |
| Front-end needs that Pages cannot meet (custom headers, route rewrites, preview deployments) | Move the static build to the backend provider's hosting, which is a deployment change only |

The storage and authentication boundaries, together with the patch-based change model, are what keep these additions from requiring a rewrite.
