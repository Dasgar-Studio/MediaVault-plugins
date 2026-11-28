# MediaVault Data Schema & Plugin Storage

MediaVault stores public library entries as Markdown (`.md`) files with YAML frontmatter, caches metadata using `mtimeMs`, and normalizes frontmatter on read and write.

---

## 1. Item & Frontmatter Fields (`frontmatterParser.js`)

Each item object passed across the renderer and vault helpers contains `id`, `filePath`, `metadata`, `content`, and `isSecure`.

- **Core Identity & Classification:** `id`, `title`, `type` (section label), `category` (defaults to `'General'`), `status`, `publication_status`, `favorite`.
- **Ratings, Dates & Credits:** `rating` (number), `release_year`, `start_date`, `end_date`, `completed_date`, `created_at`, `updated_at`, `creator`, `studio`.
- **Media, Links & Relations:** `cover_url`, `cover_local`, `url`, `external_urls` (`[{ id, label, url }]`), `relations` (`[{ id, targetId, targetTitle, relationType }]`), `tags` (array of strings).
- **Text, Breakdown & Custom Fields:** `synopsis`, `synopsis_collapsible`, `personal_review`, `notes_collapsible`, `seasons`, `custom_fields` (`[{ id, key, value }]`).
- **Progress Object:** `progress: { mode, current, total, unit }`, where `mode` and `unit` align with the item's section configuration (`resolveSectionForType`) when available.

---

## 2. Field Caps & Sanitization (`FIELD_LIMITS`)

`normalizeMetadata` and `sanitizeMetadataForSave` enforce fixed limits and strip `undefined` values so YAML serialization never throws:

- `title`: max `120` chars
- `category`: max `60` chars
- `tag`: max `30` chars, up to `tagsMaxCount` (`20`) tags
- `synopsis`: max `2000` chars
- `personalReview`: max `10000` chars
- `markdownBody` (`content`): capped at `20000` chars on read/save
- `folderName`: max `80` chars; `fileName`: max `100` chars via `sanitizeWindowsName`
- `pluginDataMaxBytes`: `16384` bytes

---

## 3. Isolated Plugin Data (`plugin_data.<pluginId>`)

When a plugin calls `api.saveItem(payload)`, `PluginContext` routes the write through `savePluginItem(pluginId, payload)`:

1. Extracts plugin namespace data from `payload.pluginData` if provided, or falls back to `payload.metadata?.plugin_data?.[pluginId]`.
2. Sanitizes that object with `sanitizePluginNamespaceData` (stripping `undefined` keys and enforcing non-array object + `16384`-byte serialized limit; resetting to `{}` if exceeded).
3. Writes the sanitized payload under `metadata.plugin_data[pluginId]` alongside normalized item metadata.