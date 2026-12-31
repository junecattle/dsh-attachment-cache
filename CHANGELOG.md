# Changelog

## 0.4.1 — 2026-12-31

- Session logs decode much faster on Node 24.24+: the whole zstd frame chain is passed to `zstdDecompressSync` in one call, with a structural frame-prefix fallback for a live writer's torn tail and the old per-frame loop on Node releases that stop after one frame.
- Verified on a copy of this profile's session store under DSH 0.4.0-rc.2 + Node 24.24.0: 16 sessions / 1,119 items in 2.8 s, no scan warnings.

## 0.4.0 — 2026-12-31

DeepSeek Harness 0.4 compatibility.

- Reads the 0.4 `workspace` storage domain (v3): workspace paths now come from the `environments` table and each workspace's `defaultEnvironmentId`; the earlier v2 `path` field is still understood. Without this, workspace headings lost their directory after DSH migrated `workspace.json`.
- Declares `engines.dsh` `>=0.2.2-rc.1 <0.5.0-0` so DSH's plugin compatibility check can accept it on both the 0.2.2 and 0.4 lines.
- The HTTP route keeps working with the 0.4 web server: its authentication default remains required, and the optional `connection.requestRejection` call is still guarded. The footer ordering card and panel are unaffected by the 0.2.3 list-item DOM wrapper because the card itself carries its own `order` and the stylesheet is scoped under `.acm-` classes.

## 0.3.2 — 2026-12-10

One way in, a clearer readout, and the panel folds itself away.

- The extra sidebar entry above the workspace list is gone. The panel now has a single entry point: the pinned card at the sidebar foot (or the `附件` chip under the composer when the conversation has attachments).
- The footer card reports two separate numbers instead of mislabelling the store total as the conversation: `本对话 <size> · <count>`, then `全部 <size> · <count>`. With no conversation yet visited, the first row reads `—`.
- Workspaces start folded, and every conversation card inside them stays folded too, so opening the panel is an overview of workspaces rather than a wall of open conversations. `展开全部` opens both levels.
- The panel has a footer bar at the bottom left with 回到当前对话 / *Back to chat*, alongside the one in the header, so the way out is always under the cursor.

## 0.3.1 — 2026-12-10

The footprint readout moves to the sidebar foot, and the panel gains an exit.

- The pinned readout now lives at the bottom left, in the `sidebar.footer.action` slot, right under the balance card. Its id is `attachment-cache-footer` and its order is 3, so it stacks in the footer column instead of sharing the balance card's own ids — no overlap, no shared element.
- It shows the conversation you were last reading: the composer chip forwards its `sessionId` to a module-level record, so after you open the panel the footer keeps reporting that conversation's size. Before any conversation has rendered it falls back to the whole store total.
- It collapses to a 32 px icon button when the sidebar is narrow.
- The panel header has 回到当前对话 / Back to chat: it calls `layout.selectPanel(null)`, which shows the Conversation without recreating or interrupting it.

## 0.3.0 — 2026-12-10

Workspace folding and an always-visible footprint readout.

- Workspace sections fold. The workspace header is a button with a chevron: clicking it hides every conversation card under that workspace, and the toolbar's expand/collapse-all now clears or fills both levels at once.
- The composer dock shows how much the open conversation stores: 附件 834 MB · 12 项 next to the token counters. It reads the same cached inventory the panel uses (60 s), shows nothing for a conversation without attachments, and opens the panel when clicked.
- Isolation audit: the client touches no global beyond the module registration, one deduplicated `<style data-plugin-css>` tag and timers; every one of the 175 CSS rules is scoped to `.acm-`; slot ids (`attachment-cache-manager`, `attachment-cache-usage`), the locale namespace `attachment-cache` and the route prefix `/attachment-cache-manager` are unique to this package, and both registrations are additive, so other dock or panel entries are untouched.

## 0.2.1 — 2026-12-10

- The inventory is reused for 60 s instead of 15 s, so reopening the panel usually performs no scan at all.
- 重新扫描 now sends `?refresh=1` and bypasses that window, so the button means "scan again" rather than "maybe scan again".
- A rebuild with a warm scan cache measured 501 ms of host time; a request inside the window measured 10 ms.
## 0.2.0 — 2026-12-10

Conversation identity and scan reuse.

- Conversations are grouped by workspace. The panel reads the workspace registry from `~/.dsh/storages/workspace.json`, so each card sits under the workspace it belongs to, sessions that are not in any workspace fall into an "Unknown workspace" section, and archived sessions get their own "Archived conversations" category.
- Cards show the conversation title (the name you gave it in the sidebar, `session/title` events) instead of the first message, with a `renamed` marker when the title came from an explicit rename, and the first-message excerpt is kept only as a fallback for logs that carry no title event.
- Scans are cached per session log in `~/.dsh/cache/attachment-cache-manager/sessions-v1.json`, keyed by size and mtime. A warm start went from 2.7 s to about 1 ms; deletions and relocations do not invalidate the cache because it stores only log-derived facts.
- The host warms that cache 8 s after boot, and the Client keeps the last payload at module scope, so reopening the panel paints the previous inventory immediately and refreshes in the background.
- The stylesheet guard, busy guard, read-body guards and the polling ceiling from 0.1.3–0.1.5 are unchanged.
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

