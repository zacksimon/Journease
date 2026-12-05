# 0001: Static, local-first application on GitHub Pages

Status: Proposed
Date: 2026-12-05

## Context

The product should be hosted on GitHub Pages. Pages serves static files only: there is no server code, no server-side secret storage, and no control over response headers. The team is small, and running infrastructure early would take time away from the product.

## Decision

Build Journease as a static single-page application in which all logic runs in the browser. Maps are saved to browser storage first, and the app is fully usable without an account or a network connection. Remote storage and sign-in are optional layers behind a storage adapter interface.

## Alternatives considered

- **A hosted backend from the start** (custom API or a backend-as-a-service). This would allow accounts, sharing, and real-time editing sooner. It adds cost, operations, and data custody before the core model is proven.
- **A different static host with serverless functions.** This would allow small server features such as token exchange. It departs from the stated hosting preference, and nothing in the first three phases needs it.

## Consequences

- No hosting cost and no user data held by the project.
- Users can try the product instantly, with no sign-up.
- Features that need a server (real-time co-editing, integrations with secrets, long sessions) are deferred, and each will need its own decision.
- Client-side routing, base paths, and content security policy need Pages-specific handling.
- The storage adapter boundary must be kept clean, since it is the route to adding services later.
