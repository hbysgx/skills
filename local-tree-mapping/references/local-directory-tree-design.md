# Local Directory Tree Mapping Design

## Scope

Use this reference when designing a feature where a local directory is represented as an interactive tree in an application. The guidance assumes the app can read/write the local filesystem and that users may also edit the directory outside the app.

## Goals

- The UI tree reflects the local directory one-to-one.
- App-owned file operations update disk first, then refresh the tree.
- External file changes can be reconciled by a refresh command.
- Node identity remains correct even if file contents contain duplicate ids.
- Session-specific data such as presets/config/logs refreshes when switching nodes.

## Node Model

Use a recursive tree model:

```ts
type NodeKind = "folder" | "session" | "file";

interface TreeNode {
  id: string;          // runtime UI id
  name: string;        // display name
  kind: NodeKind;
  filePath: string;    // absolute path; strongest local identity
  sessionId?: string;  // optional domain id parsed from file
  children: TreeNode[];
  expanded: boolean;
}
```

Important distinctions:

- `id` is for the current UI tree only. It may be regenerated on scan.
- `filePath` identifies the local item and should be used to save or validate active state.
- `sessionId` or similar domain ids are useful for data semantics, but can be duplicated if a file is copied.

## Filesystem Scan

Implement scanning as a pure tree build from disk:

1. Read directory entries.
2. For each entry:
   - Directory: create `folder`, recurse.
   - Known domain file: parse and create `session` or equivalent.
   - Unknown file: either hide or create `file`, depending on product requirements.
3. Sort every level.
4. Return a fresh tree.

Type detection should use structured parsing, not filename alone, when possible. For example, a JSON session file can require `version`, `id`, and `config` fields.

## Sorting

Sort by type first, then by natural name order:

1. `folder`
2. domain file type such as `session`
3. ordinary `file`

Use locale-aware natural sort:

```ts
const kindOrder = { folder: 0, session: 1, file: 2 };
nodes.sort((a, b) => {
  const byKind = kindOrder[a.kind] - kindOrder[b.kind];
  if (byKind) return byKind;
  return a.name.localeCompare(b.name, "zh-CN", {
    numeric: true,
    sensitivity: "base",
  });
});
```

## CRUD Semantics

### Create

- Determine the parent directory from the selected folder, otherwise root.
- Generate a collision-free filename.
- Create the file or directory on disk.
- Rebuild the tree from disk.
- Return the new tree to the UI.

For domain files, prefer a template:

- Store template at a known path such as `~/.app/template.json`.
- If missing, create a default template.
- New files copy config, presets, or starter content from the template.
- Avoid copying the current active session unless explicitly requested.

### Rename

- Compute the new path carefully.
- Remember that `extname("a.json")` returns `.json`, including the dot.
- Rename on disk.
- Update internal file content if the display name is stored inside the file.
- Rebuild the tree from disk.

### Move

- Verify target is a folder or root.
- Reject moving a folder into itself or a descendant.
- Rename/move on disk.
- Rebuild the tree from disk.

### Delete

- Delete file or directory on disk.
- Rebuild the tree from disk.
- If the deleted path is active, clear active state and any derived UI data.

## Active State

Track active state with both domain id and file path:

```ts
let activeSessionId: string | null = null;
let activeSessionPath: string | null = null;
```

When saving the active domain file, prefer `activeSessionPath`:

```ts
const node = activeSessionPath
  ? findByFilePath(tree, activeSessionPath)
  : findBySessionId(tree, activeSessionId);
```

Why: two files can have the same internal id after a copy, manual edit, import, or earlier bug. If the app saves by internal id only, switching or saving may update the wrong file.

## Refresh Strategy

Use these refresh triggers:

- App startup.
- Client initial connection or `get_tree`.
- After app-owned create/delete/rename/move.
- After save if the operation can change visible metadata.
- Manual refresh button.

On refresh:

1. Rebuild tree from disk.
2. Validate active path still exists.
3. Clear active state if path is gone.
4. Return active state and any derived data needed by the UI.

Manual refresh is essential because external edits are common. Filesystem watching is optional and should include debounce and atomic-write handling.

## UI Behavior

### Selection and Loading

- Single click selects and loads a domain file.
- If double-click also renames, delay the single-click action slightly.
- Cancel pending single-click work when a double-click is detected.

### Rename

Rename can be entered from context menu and double-click.

Pitfalls:

- Double-click fires after click events.
- A delayed load response may re-render the tree and destroy the input.
- Input blur may commit immediately and exit edit mode.

Recommendations:

- Use one `beginRename(nodeId)` path for context menu and double-click.
- Cancel pending click timers inside `beginRename`.
- During the first short guard window, ignore accidental blur or refocus the input.
- Do not re-render the tree from unrelated async responses while editing.

### Drag and Drop

- Make rows draggable only when not editing.
- Allow folder rows to receive drops.
- On folder drop, call `preventDefault()` and `stopPropagation()`.
- Root drop should only run when the drop lands on the root container.
- Add visual feedback with a lightweight outline.

Failure pattern: dropping into a folder appears to do nothing because the folder drop moves the node into the folder, then the root drop handler also fires and moves it back to root.

## Data Refresh Between Domain Files

When switching sessions or domain files:

1. Save current active file using `activeSessionPath`.
2. Load the selected file from disk.
3. Apply its config/presets/content to app state.
4. Update active id and active path.
5. Broadcast or return the complete refreshed state.

If a side panel such as "presets" does not change when switching nodes, check:

- The backend loaded the selected file.
- The selected file actually has different data.
- The response includes the refreshed data.
- The frontend assigns the refreshed data before rendering.
- Duplicate internal ids are not causing the previous file to be saved/loaded.

## Error Handling

- If parsing a known file fails, classify it as ordinary `file` or hide it; do not crash scan.
- If rename/move fails, keep the old tree and surface a user-visible error.
- If template loading fails, use defaults and log the template error.
- If active file disappears, clear active state and show empty state.

## Validation Checklist

- Create a file and verify it appears after rebuild.
- Delete a file externally, click refresh, verify it disappears.
- Rename a session and verify no duplicate extension such as `name..json`.
- Copy a session file so two files share the same internal id; verify saving updates the active path only.
- Drag a session into a folder and verify it stays there after refresh.
- Drag a folder into its child and verify the operation is rejected.
- Switch between two sessions with different presets and verify the side panel changes.
- Double-click rename a loaded session and verify edit mode stays active.
- Restart the app and verify the tree matches disk.

## Example API Surface

Backend methods:

- `get_tree`: rescan disk and return `{ tree, activeSessionId, activeFilePath }`.
- `new_session`: create from template, rebuild tree, optionally load new session.
- `new_folder`: create directory, rebuild tree.
- `load_session`: save current by active path, load selected, return refreshed state.
- `rename_node`: rename on disk, rebuild tree.
- `move_node`: move on disk, rebuild tree.
- `delete_node`: delete on disk, rebuild tree and clear invalid active state.

Frontend functions:

- `renderTree(tree)`
- `refreshTree(loadFirst?: boolean)`
- `beginRename(nodeId)`
- `loadSession(nodeId)`
- `toggleFolder(nodeId)`
- `handleDrop(sourceId, targetFolderId | null)`
