---
name: local-tree-mapping
description: Design and implement application tree UIs backed by a local filesystem directory. Use when building or reviewing features where folders/files/sessions in a directory must map one-to-one to an app tree, including scan, sort, CRUD, rename, drag-move, refresh, active selection, templates, duplicate identity handling, and external file changes.
---

# Local Tree Mapping

## Purpose

Use this skill to design or implement a UI tree whose source of truth is a local directory. Treat disk as authoritative, and treat in-memory UI state as a cache that must be refreshed after filesystem mutations or external changes.

For detailed functional design, read [references/local-directory-tree-design.md](references/local-directory-tree-design.md).

## Core Workflow

1. Define the node model before coding:
   - `id`: UI/runtime id, not persistent identity.
   - `kind`: `folder`, domain file type such as `session`, and optionally `file`.
   - `name`: display name derived from the filesystem path or parsed file content.
   - `filePath`: absolute path; use this as the strongest local identity.
   - `children`: recursive nodes for folders.
   - Domain identity such as `sessionId`: useful, but not sufficient when files can be copied.

2. Build the tree by recursively scanning the directory.
   - Parse known file types into domain nodes.
   - Keep unknown files only if the product wants to expose them.
   - Sort every level by type first, then natural name order.

3. Make filesystem operations transactional from the user's perspective:
   - Create/write/mkdir/rename/move/delete on disk first.
   - Rebuild the tree from disk immediately after successful mutation.
   - Broadcast or return the rebuilt tree to the UI.
   - Never rely on only mutating the in-memory tree after disk writes.

4. Track the active item by `filePath` when possible.
   - Domain ids inside files can be duplicated by copy/rename bugs or user actions.
   - Use domain ids for app semantics, but use `filePath` to save the currently opened local file.

5. Provide explicit refresh.
   - Local directory contents can change outside the app.
   - Add a visible "refresh tree" command that rescans disk and clears invalid active state.
   - Add filesystem watching only when the project can handle debounce, atomic writes, and platform differences.

6. Separate click, double-click, drag, and context menu behavior.
   - Single click can load/select after a short delay.
   - Double-click should cancel pending single-click work before entering rename.
   - Drag/drop must stop propagation on folder drops so root drops do not also fire.

7. Validate with real filesystem cases:
   - Delete a file externally and refresh.
   - Rename a node and verify extension handling.
   - Copy a session file so two files share the same internal id.
   - Move nodes into folders and root.
   - Switch active sessions and verify per-session data refreshes.

## Design Defaults

- Source of truth: local disk.
- In-memory tree: disposable cache.
- Persistent local identity: absolute file path.
- Display order: folders, domain files, ordinary files; then natural name sort.
- UI refresh policy: explicit refresh plus rebuild after app-owned mutations.
- Templates: use a template file for new domain files rather than cloning the current active state unless the user explicitly asks for cloning.

## Common Failure Modes

- Tree shows deleted files: backend is returning stale in-memory tree; rescan disk.
- Two nodes act like one session: app uses internal file id instead of `filePath`.
- Rename creates `name..json`: code appends `.` before an extension that already includes a dot.
- Drop into folder appears to do nothing: folder drop bubbles to root drop and moves node back.
- Double-click rename flashes and exits: single-click load response or blur commits rename; cancel pending click and guard rename focus.
