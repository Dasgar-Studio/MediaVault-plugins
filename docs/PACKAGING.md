# MediaVault Plugin Packaging (.zip)

Plugins in MediaVault are distributed and installed exclusively as `.zip` archives (`selectPluginZip`, `installPluginZip`, `installRemotePlugin`).

---

## 1. Archive Layout & Entry Rules

A plugin `.zip` package must contain `plugin.json` and its entry JavaScript file (`manifest.entry || manifest.main || 'main.js'`), plus optional `styles.css`:

    <plugin-archive>.zip
    ├── plugin.json
    ├── main.js
    └── styles.css   (optional)

- `plugin.json` may sit at the root of the `.zip` or inside a single top-level directory (folders starting with `.` or `__MACOSX` are ignored during root detection).
- Required `plugin.json` fields: `id`, `name`, and `version`.
- The entry file (`entry` or `main`, defaulting to `main.js`) must exist inside the extracted plugin directory.

---

## 2. Single-File ESM Requirement (`Blob URL`)

- The renderer loads the entry script from UTF-8 text and imports it dynamically via a temporary `Blob` URL (`URL.createObjectURL`).
- Relative imports (`./...`) or unbundled external modules that are not inlined into the entry script will fail when evaluated from a `Blob` URL. Bundle multi-file code into a single `main.js` before creating the `.zip`.

---

## 3. Installation & Registry Format (`registry.json`)

- **Target Folder:** `installPluginFromZip` sanitizes `manifest.id` (`[^a-zA-Z0-9_-]` -> `_`), removes any previous `<VaultPath>/.plugins/<safePluginId>` folder, copies the validated plugin files into it, and cleans up temporary extraction directories.
- **Catalog Entries (`registry.json`):** Each entry in `plugins` defines `id`, `name`, `version`, `author`, `description`, `icon`, `slots`, `permissions`, and `downloadUrl` pointing to the `.zip` archive.