# 0003: Required Google sign-in with server-side storage

Status: Proposed (direction set, details deferred)
Date: 2026-12-05

## Context

The owner's direction is that Google sign-in should become mandatory, and that maps should be stored on a server. Firebase is the likely backend. The specifics are intentionally left for later, and nothing in Phase 1 depends on them.

The app is static and hosted on GitHub Pages (see [0001](0001-static-app-on-github-pages.md)), so the backend has to be a hosted service that a browser can call directly, with access enforced on the server side.

## Decision

Record the direction now and defer the detailed design to a follow-up record at the start of Phase 2.

- From the start of Phase 2, using Journease requires signing in with Google. The first release (Phase 1) has no sign-in. This timing was confirmed on 2026-12-12.
- Journease moves to a custom domain before sign-in ships, so the sign-in origin is not shared with other sites on the default Pages address.
- Maps are stored on a server and tied to the signed-in user, with sharing controlled by server-side rules.
- The working assumption for the backend is Firebase: Firebase Authentication with the Google provider, and one of its databases for maps.
- The map remains a JSON document with the schema in [data-model.md](../data-model.md), whatever stores it. Export and import of `.journease.json` files stay available.
- Until the follow-up record is accepted, code keeps authentication and persistence behind their own interfaces and makes no vendor-specific assumptions elsewhere.

## Questions for the follow-up record

- **Backend.** Confirm Firebase, or choose a comparable service such as Supabase.
- **Database and layout.** Which database, and whether a map is stored as one document or split into parts (for example one record per node). Document size limits, cost per read and write, and real-time behavior all depend on this.
- **Sharing model.** Per-map invitations, roles (view, comment, edit), link sharing, and whether workspaces or teams exist.
- **Access rules.** How rules express ownership and sharing, and how they are tested.
- **Offline and conflicts.** Whether the app keeps a local cache and works offline, and what happens when two sessions edit the same map.
- **Phase 1 data.** How local maps are brought into an account.
- **Media.** Where captured photos and voice notes are stored, how access rules cover them, size limits, and how deletion works.
- **Offline sync.** Field capture requires working offline, so the offline question above is a requirement to meet and not an option to weigh.
- **Demo before sign-in.** Sign-in is required from the start of Phase 2 (decided 2026-12-12). Still to settle: whether a read-only demo map is available without an account.
- **Cost and limits.** Free tier limits, budget alerts, and abuse protection.
- **Privacy.** What is collected at sign-in, data location, retention, export, and account deletion.
- **Environments.** Separate projects for development and production, and local emulators for tests.
- **Hosting.** Whether the front end stays on GitHub Pages or moves alongside the backend.

## Alternatives considered

- **Google Drive as the store, with no backend.** Each map would be a file in the user's own Drive. The project would hold no user data and run no database, but there would be no real account system, no server-enforced sharing beyond Drive's own, and no path to real-time editing. This was the earlier draft of this record, and it was set aside in favor of server-side storage.
- **Optional sign-in, local by default.** Lower friction for first-time visitors, but it means supporting two classes of user and two storage paths indefinitely.
- **A custom backend.** Ruled out for now by 0001.

## Consequences

- One kind of user and one primary storage path, which simplifies sharing, collaboration, and support.
- A foundation for real-time editing, comments, and integrations in later phases.
- The project becomes responsible for user data: access rules, privacy documents, deletion, cost, and uptime of a third-party service.
- First-time visitors meet a sign-in step, so the landing page needs to show the product's value before it.
- Some dependence on the chosen vendor, limited by keeping the document format portable and vendor calls contained.
