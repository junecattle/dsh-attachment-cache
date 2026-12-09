# Changelog

## 0.1.5 — 2026-12-10

Last hardening pass on the Client half.

- The stylesheet is injected inside a `try` block. A failure while creating or appending the `<style>` element used to abort the module body, which the loader reports as `loaded without registering "dsh-attachment-cache"` — the same visible symptom as the 0.1.2 bug, for a completely different reason.

## 0.1.4 — 2026-12-10

One more crash vector closed.

- The route handler attaches no-op `error` listeners to the request and the response. A browser that navigates away or reloads while a large `/state` payload is still being written destroys the socket, and an unlistened stream `error` would otherwise surface as an uncaught exception in the host process.

## 0.1.3 — 2026-12-10

Hardening after a full failure-mode audit; no feature change.

- The inventory yields to the event loop between session logs, so a scan on a large store no longer freezes the whole Web UI for about a second.
- Deletion and derived-cache cleanup answer `409 busy` while a relocation job is copying, instead of mutating the store under the copy.
- Route registration falls back to a direct `webServer.register` when `ctx.effect` is unavailable, so the endpoints never silently disappear.
- Client: slot registration errors are caught inside the injection callback (previously only the call that set the callback up was guarded), and progress polling stops after ~6 minutes with a readable message instead of polling forever.

## 0.1.2 — 2026-12-10

Client half fix: the module registered itself under its old private name.

- `client.js` now registers with `window.__ModuleLoader__.load({ id: 'dsh-attachment-cache' })`. Until 0.1.1 it still declared `@local/attachment-cache-manager` (the package name before the public release was prepared), so a fresh install failed with `web boot: 1 entry did not activate` / `loaded without registering "dsh-attachment-cache" via __ModuleLoader__.load` and the sidebar entry never appeared.
- The injected `<style>` element's `data-plugin` / `data-plugin-css` markers use the same name.

## 0.1.1 — 2026-12-09

Startup-failure guidance, no behaviour change.

- Documented the two ways this plugin can appear to break `dsh` startup: a leftover process holding port 3080 (`EADDRINUSE`), and a profile that installs the plugin through a symlink into a folder or drive that is not available at boot. Recommend a repository install, which copies the package into the profile.
- Documented that a relocated store whose target disk is offline blocks startup, and how to remove the junction without touching the data on the other disk.

## 0.1.0 — 2026-11-08

First public release.

- Sidebar panel listing every object in `~/.dsh/attachments/v1`, grouped by the conversation that references it, with image/document/other tabs and unreferenced-object sweep.
- Search across file names, extensions and owning conversation titles; extension filter.
- Per-file impact explanation (share count, what breaks after deletion) before any destructive action.
- Batch selection: whole group, current filter, or manual, with a confirmation dialog and a freed-bytes report.
- Derived-cache cleanup for `~/.dsh/cache/attachments`.
- Storage relocation through an NTFS directory junction: copy → digest-level verification → junction swap, in `move`, `keep-backup` or `switch` mode, with progress polling and one-click undo.
- Host half reads session logs from disk (zstd multi-frame) instead of calling the live `sessionPersistence` service, and never lets a rejected promise escape a route handler.
