# 0003: Google Identity Services with Google Drive storage

Status: Proposed
Date: 2026-12-05

## Context

Google sign-in is wanted, and the app is static (see [0001](0001-static-local-first-app.md)). Without a server, sign-in on its own identifies the user to the browser but gives nowhere to keep their maps. Something has to hold synced data and enforce who can open a shared map.

## Decision

Use Google Identity Services in the browser to obtain an access token for the user's Google Drive, limited to the per-file scope (`drive.file`). Each map is stored as a `.journease.json` file in the user's Drive. Sharing uses Drive's own permissions.

Sign-in stays optional. It is requested when the user chooses to connect Drive, and local use never depends on it.

## Alternatives considered

- **Firebase Authentication with Firestore.** Works from a static site, supports Google sign-in, offers security rules and near real-time sync. It means the project holds user data in a database it operates, with quotas and billing to manage, and the document would need to fit Firestore's size and structure limits. This remains the likely route if server-enforced workspaces or real-time editing are prioritized (Supabase is a comparable option).
- **Sign-in only, with no remote storage.** Simple, but it gives the user nothing beyond what local storage already provides.
- **Storing maps in a GitHub repository.** A good fit for the diffable file format and for review through pull requests, but it would require GitHub sign-in in place of or alongside Google. Worth revisiting as an additional adapter.
- **A custom backend.** Ruled out for now by 0001.

## Consequences

- Users own their files, can see them in Drive, and can share them in a familiar way.
- The project holds no user data and has no database to run.
- The per-file scope keeps the consent request narrow. It also means the app sees only files it created or that the user opened with it, so opening a shared map goes through a Google file picker or a Drive "Open with" entry.
- Browser-obtained tokens are short lived, so the app must handle re-authorization smoothly and keep working locally when a token cannot be renewed.
- Concurrent edits are detected by revision and resolved by the user. Real-time co-editing is not possible on Drive alone.
- A published OAuth app needs a consent screen, privacy policy, and domain verification. Scope classifications and browser sign-in behavior change over time, so they should be confirmed against current Google documentation when Phase 2 begins.
- The OAuth authorized origin on the default Pages address is shared by all of the account's Pages sites, which is one reason to move to a custom domain.
