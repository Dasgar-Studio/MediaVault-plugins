# MediaVault Native API & Electron Bridge

MediaVault runs with `contextIsolation: true` and `nodeIntegration: false`. Renderer code and plugins interact with native capabilities through `window.api` (`api.nativeApi` inside plugins) and custom Electron protocols.

---

## 1. Custom Schemes & Asset Loading

- **`vault-asset://`**: Registered as a privileged scheme (`standard: true`, `secure: true`, `supportFetchAPI: true`, `corsEnabled: true`, `stream: true`). Resolves local image files on disk, normalizes Windows drive prefixes, detects MIME types (`.jpg`/`.jpeg`, `.png`, `.webp`, `.gif`, `.svg`), and responds with `Cache-Control: no-store`.
- **`vault-plugin://`**: Registered as a privileged scheme (`standard: true`, `secure: true`, `supportFetchAPI: true`, `corsEnabled: true`).

---

## 2. Plugin IPC Channels & Methods (`window.api`)

| Method / Property | IPC Channel | Arguments & Return |
| :--- | :--- | :--- |
| `scanPlugins(vaultBasePath)` | `plugins:scan` | Scans `<vaultBasePath>/.plugins` and returns plugin metadata objects (`id`, `folderName`, `name`, `version`, `author`, `description`, `icon`, `permissions`, `slots`, `entryFile`, `entryPoint`, `hasStyles`, `manifest`). |
| `loadPluginSource(payload)` | `plugins:load-source` | `{ vaultBasePath, folderName, file }` -> reads UTF-8 source text with path traversal sanitization. |
| `loadPluginStyles(payload)` | `plugins:load-styles` | `{ vaultBasePath, folderName }` -> reads `styles.css` UTF-8 text. |
| `selectPluginZip()` | `plugins:select-zip` | Opens native file dialog filtered to `.zip` and returns selected path or `null`. |
| `installPluginZip(payload)` | `plugins:install-zip` | `{ vaultBasePath, zipPath }` -> extracts, validates, and installs a `.zip` plugin archive. |
| `installRemotePlugin(payload)` | `plugins:install-remote` | `{ vaultBasePath, downloadUrl }` -> downloads a remote `.zip` package and installs it. |
| `uninstallPlugin(payload)` | `plugins:uninstall` | `{ vaultBasePath, folderName }` -> removes plugin directory from `.plugins`. |
| `downloadPluginAsset(payload)` | `plugins:download-asset` | `{ vaultBasePath, url, title }` -> downloads image into `.assets/` and returns `".assets/<file>"` or `null`. |
| `openPluginsFolder(vaultBasePath)` | `plugins:open-folder` | Ensures `.plugins` exists and opens it in the OS file explorer. |

---

## 3. Vault, Path & Utility Methods on `window.api`

- **Path & Existence:** `joinPath(...segments)` (`vault:join-path`) builds OS-safe paths; `pathExists(targetPath)` (`vault:path-exists`) checks whether a path exists on disk.
- **Vault & Config:** `scanVault(basePath)` (`vault:scan`), `getVaultConfig(basePath)` (`vault:get-config`), and `saveVaultConfig({ basePath, config })` (`vault:save-config`) read/write vault data and `.vault-config.json`.
- **Items & Categories:** `readItem(filePath)` (`vault:read-item`), `saveItem(data)` (`vault:save-item`), `moveItem(payload)` (`vault:move-item`), `createCategoryFolder(payload)` (`vault:create-category`), `renameCategoryFolder(payload)` (`vault:rename-category`), `deleteCategoryFolder(payload)` (`vault:delete-category`), and `cleanupEmptyCategories(payload)` (`vault:cleanup-empty-categories`).
- **Assets & External URLs:** `listAssets(vaultPath)` (`vault:list-assets`), `readAssetBase64(filePath)` (`vault:read-asset-base64`), `checkAssetUsage(payload)` (`vault:check-asset-usage`), `deleteAsset(payload)` (`vault:delete-asset`), `selectCoverImage(vaultPath)` (`vault:select-cover-image`), and `openExternalUrl(targetUrl)` (`vault:open-external-url`).
- **Runtime & Subscriptions:** `isStoreBuild` boolean flag, `getAppVersion()` (`updater:get-version`), `getSystemInfo()` (`updater:get-system-info`), and `onExternalChange(callback)` (`vault:external-change` subscription returning an unsubscribe function).