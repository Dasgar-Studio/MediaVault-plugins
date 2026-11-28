# MediaVault Official Plugins

Official plugin catalog and packages for **MediaVault**, built by **Dasgar Studio**. Browse available extensions in the app's **Explore** view or package your own local `.zip` extensions using the developer reference.

---

## Installing Plugins in MediaVault

### From the Official Catalog (Explore)
1. Open **MediaVault** and go to **Plugins -> Explore**.
2. Review the first-visit notice and browse the available plugins listed from `registry.json`.
3. Click **Install** on the plugin you want to add; MediaVault downloads and extracts it into `<VaultRoot>/.plugins/` automatically.

### From a Local `.zip` Archive
1. Download a `.zip` package from `packages/` or build your own.
2. Open **MediaVault** and go to **Plugins**.
3. Drag and drop the `.zip` file onto the dropzone or select it via the file picker.

---

## Repository Structure

    MediaVault-plugins/
    ├── README.md
    ├── PLUGINS.md
    ├── registry.json
    ├── dev/
    │   ├── imdb-scraper/
    │   ├── list-transfer/
    │   └── vault-stats/
    ├── docs/
    │   ├── TRANSLATIONS.md
    │   ├── NATIVE_API.md
    │   ├── UI_THEMING.md
    │   ├── DATA_SCHEMA.md
    │   └── PACKAGING.md
    └── packages/
        ├── imdb-scraper-1.0.0.zip
        ├── list-transfer-1.0.0.zip
        └── vault-stats-1.0.0.zip

* **`registry.json`**: Catalog manifest consumed on demand by MediaVault's **Explore** view (`[https://raw.githubusercontent.com/Dasgar-Studio/MediaVault-plugins/main/registry.json](https://raw.githubusercontent.com/Dasgar-Studio/MediaVault-plugins/main/registry.json)`).
* **`dev/`**: Source workspaces for maintained plugins (`imdb-scraper`, `list-transfer`, `vault-stats`).
* **`docs/`**: Focused developer guides for translations, native bridge methods, UI/theming, data schema, and `.zip` packaging.
* **`packages/`**: Distributable `.zip` archives ready for local or remote installation.
* **`PLUGINS.md`**: Main lifecycle, manifest, and `pluginApi` reference for plugin authors.

---

## Packaging a Plugin `.zip`

MediaVault installs plugins exclusively from `.zip` archives and loads `main.js` as an ES module via a `Blob URL`, so multi-file sources must be bundled into a single `main.js` file before archiving:

    my-plugin.zip
    ├── plugin.json
    ├── main.js        (bundled entry script)
    └── styles.css     (optional)

* Ensure `plugin.json` sits at the archive root or inside a single top-level folder and defines `id`, `name`, and `version`.
* Avoid relative `./` imports inside `main.js` unless bundled into a single file.
* See **[PLUGINS.md](PLUGINS.md)** and **[docs/PACKAGING.md](docs/PACKAGING.md)** for full details.

---

## Support & Issues

* **Bug Reports & Suggestions:** [Dasgar-Studio/MediaVault-releases/issues](https://github.com/Dasgar-Studio/MediaVault-releases/issues)
* **Direct Support:** [dasgarstudio@gmail.com](mailto:dasgarstudio@gmail.com)

---

*Copyright (c) 2026 Dasgar Studio. All rights reserved.*