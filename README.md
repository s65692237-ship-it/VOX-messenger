# VOX NEO

A Russian-language web messenger prototype built as a single-page HTML app with Firebase Authentication and Firebase Realtime Database. The current development branch is VOX NEO 1.7.

## Current structure

- `index.html` — application UI and client-side logic.
- `manifest.json` — PWA manifest.
- `sw.js` — service worker and app-shell caching.
- `privacy.html` — current data-handling notes and known limitations.

## Run locally

A secure context is required for service workers and browser media APIs. Serve the repository over localhost rather than opening `index.html` as a file.

For example, with Python installed:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Firebase configuration

The Firebase project configuration is currently embedded in `index.html`. Firebase Authentication and Realtime Database must be enabled in the configured project.

**Before any public deployment:**
1. Publish and review strict Realtime Database security rules. No database rules file is included in this repository.
2. Verify that users can only read/write conversations and media they are authorized to access.
3. Add server-side validation and rate limits for user-generated content.
4. Decide how account deletion, data export, retention, and moderation will work.
5. Do not describe the app as end-to-end encrypted. The current client does not implement E2EE.
6. Review Firebase quotas and avoid storing large base64 media payloads directly in Realtime Database for a production service. Use Firebase Storage with access rules for media.

## Usability updates in 1.7

- Copy text from a message context menu.
- Click a reply preview to jump to the original message.
- Use `Ctrl+K` / `Cmd+K` to open global search and `Escape` to close overlays.
- Improve Firebase Authentication error messages for common sign-in and registration failures.
- Improve voice-recording MIME type fallback across browsers.
- Keep the stored online status in sync when the user changes the hide-status privacy setting.

## Current limitations

- The app is a prototype, not a production-hardened messenger.
- There is no verified account deletion workflow.
- No automated test suite or build pipeline is included.
- No Firebase security rules are included, so backend access control cannot be audited from this repository alone.
- Offline support caches the app shell only; Firebase authentication and messaging still require network access.

## Development

Changes for the stability update are collected in the draft pull request linked from the repository. Test against a non-production Firebase project before merging.
