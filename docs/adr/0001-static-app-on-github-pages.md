# 0001: Static application on GitHub Pages

Status: Proposed
Date: 2026-12-05

## Context

The product should be hosted on GitHub Pages. Pages serves static files only: there is no server code, no server-side secret storage, and no control over response headers. The product direction also calls for required Google sign-in and server-side storage in the future, likely through Firebase (see [0003](0003-google-sign-in-and-server-storage.md)).

## Decision

Build Journease as a static single-page application served from GitHub Pages. All application logic runs in the browser. Anything that needs a server, such as accounts and stored maps, comes from a hosted backend service that the app calls directly from the browser.

The first version (Phase 1) is a local editor that saves to browser storage and needs no backend. Authentication and persistence sit behind their own modules from the start, so that adding the backend in Phase 2 does not reshape the app.

## Alternatives considered

- **A custom backend with its own API.** Full control, but it adds operations work and a second deployment target for a small team.
- **Hosting the front end with the backend provider** (for example Firebase Hosting). This would give custom headers, rewrites for client-side routes, and preview deployments. It departs from the stated hosting preference. It remains an easy move later, since the app is static files either way.

## Consequences

- No hosting cost for the app itself, and deployment is a single workflow.
- The front end and the backend are separate concerns, connected only through the storage and authentication modules.
- Client-side routing, base paths, and content security policy need Pages-specific handling.
- Nothing secret can be shipped in the build. Protection of data depends on server-side access rules.
- Phase 1 maps exist only in the browser, so Phase 2 needs an import path into accounts.
