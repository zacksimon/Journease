# Architecture

This describes the intended technical shape of Journease. Nothing here is built yet. Decisions with lasting consequences are recorded as [ADRs](adr/README.md).

## Overview

Journease is a static single-page application. All logic runs in the browser. There is no Journease server in the first three phases.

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
  IndexedDB  File   Google Drive  (later: sync service)
            import/  (after Google
            export    sign-in)
```

Three boundaries matter:

1. **`core` knows nothing about the interface or storage.** It is plain TypeScript with no browser dependencies, so it also runs in Node for the command line tool, tests, and an MCP server.
2. **The app changes documents only through `core` operations.** No view writes to the document directly.
3. **Persistence sits behind a storage adapter interface.** The app does not know whether a map came from IndexedDB, a file, or Drive.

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

These are recommendations to confirm in Phase 0. The preference throughout is for widely used, well-documented tools.

| Area | Recommendation | Notes |
| --- | --- | --- |
| Language | TypeScript, strict mode | Shared types between `core` and the app |
| Package manager | pnpm workspaces | Suits a small monorepo |
| Build | Vite | Static output that suits GitHub Pages |
| Interface | React | Large ecosystem for canvas and accessibility libraries |
| Schema | Zod as the source, with JSON Schema generated from it | One definition gives types, runtime validation, and the published schema. TypeBox is a reasonable alternative. |
| State | A small store (Zustand) holding the document, with Immer producing patches | Patches drive undo, history, and sync |
| Grid view | Custom layout with CSS grid | The blueprint grid is the main surface and benefits from full control, including accessibility |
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
- **Shared origin.** Every project site of an account is served from the same origin (`<account>.github.io`). Browser storage and the OAuth authorized origin are scoped to the origin, not the path, so they are shared with any other site published under the same account. A custom domain gives Journease an origin of its own, and it is recommended before wider release.
- **Service limits.** Pages has soft limits on site size and bandwidth that a static app is unlikely to approach.

## Authentication and authorization

Google sign-in runs fully in the browser using Google Identity Services. See [ADR 0003](adr/0003-google-identity-and-drive-storage.md).

How it fits together:

- An OAuth client of type "Web application" is created in a Google Cloud project. Its client ID is public and is compiled into the app. There is no client secret in a browser-only flow.
- The Pages origin and `http://localhost:<port>` are registered as authorized JavaScript origins.
- The app requests an access token for the narrowest Drive scope that works, `drive.file`, which covers only files the app created or the user explicitly opened with it.
- Tokens obtained in the browser are short lived (about an hour) and there is no refresh token without a server. The app requests a new token when needed and keeps working locally if that fails.

What this means for the product:

- **Sign-in is optional.** Without it, everything works against local storage and file export.
- **There is no Journease account system.** "Signing in" means granting the app access to the user's own Drive. Access control on shared maps is whatever Google Drive enforces on the file.
- **The app holds no user data on our side.** Maps live in the browser and in the user's Drive.
- **Google's requirements apply.** A published OAuth app needs a consent screen, a privacy policy, and a homepage on a verified domain. Scope sensitivity levels, verification rules, and the browser sign-in mechanics change over time, so they should be checked against current Google documentation at the start of Phase 2.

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
| IndexedDB | 1 | Default. Every change is saved locally, so the app works offline and without an account. |
| File | 1 | Import and export of `.journease.json`. Where the browser supports it, open and save in place. |
| Google Drive | 2 | One Drive file per map. Saves are debounced. `baseRevision` lets the adapter detect that the file changed elsewhere. |
| Sync service | 4 | Real-time collaboration. See below. |

The local copy is always written first. Remote adapters sync from it, which keeps editing responsive and makes a failed network call recoverable.

**Conflicts.** In Phase 2, when the Drive revision differs from the one the local copy was based on, the app stops and asks the user to keep theirs, take the remote one, or save a copy. Because changes are recorded as patches against stable IDs, an automatic three-way merge is a realistic later improvement.

## Rendering and views

Each view is a pure function of the document plus view settings. Views read derived data through shared selectors in `core` (for example "nodes in this cell", "flows through this node", "links crossing the line of visibility"), so different views agree with each other.

Image and PDF export render the same view components to SVG, so exports match what is on screen.

## Quality attributes

- **Performance.** Budget: smooth editing on a map of 500 nodes on a mid-range laptop. Measured from Phase 1 with a generated large fixture.
- **Accessibility.** Target WCAG 2.2 AA. The grid follows established keyboard patterns for grids, and the outline and table views provide non-spatial ways to read and edit a map.
- **Privacy.** No analytics or third-party requests by default. Google is contacted only after the user chooses to sign in.
- **Resilience.** Local-first saving, validation on every load, and a backup copy before any migration.

## Growth path

GitHub Pages cannot host server code, and some later features need it. The intended sequence keeps the static app as the product and adds services only when a feature needs one.

| Need | Option |
| --- | --- |
| Real-time co-editing | A CRDT library such as Yjs in the client, with a hosted relay or a serverless WebSocket service. The document's keyed, normalized shape maps well to CRDT maps. |
| Accounts, roles, and server-enforced access | A backend-as-a-service (Firebase or Supabase), both of which support Google sign-in and work with a static front end |
| Integrations that need secrets (issue trackers, AI providers) | Small serverless functions, or user-supplied tokens kept in the browser for personal use |
| Refresh tokens and long sessions | A minimal token exchange service |

The storage adapter boundary and the patch-based change model are what keep these additions from requiring a rewrite.
