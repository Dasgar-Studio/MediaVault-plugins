# MediaVault Translations Reference (`en.json`)

This guide documents every translation key in `en.json` and how custom plugin locales integrate with MediaVault's localization engine.

---

## 1. Localization & Custom Locale Rules

- **Dot-Notation Keys:** Nested keys are resolved by splitting on `.` (for example `sidebar.dashboard` or `detail.deleteConfirm.message`).
- **Fallback Chain:** MediaVault checks active custom plugin languages first, then built-in dictionaries, then `en.json`, and finally returns the key path itself if no string is found.
- **Variable Interpolation:** Dynamic values use `{{variableName}}` placeholders. Keep placeholder names unchanged when translating.
- **Protected & Domain Keys:** Built-in locale codes (`en`, `es`, `fr`, `pt`, `de`, `ja`) cannot be overridden by plugins. Built-in section labels resolve under `sections.<lowercase_type>`, and status column labels resolve under `kanban.columns.<status_id>`.

---

## 2. Interpolation Placeholders Reference

| Key | Placeholders | Expected Meaning |
| :--- | :--- | :--- |
| `search.noResults` | `{{query}}` | Current search text |
| `search.matchesCount` | `{{count}}` | Number of matching results |
| `dashboard.activeCount` | `{{count}}` | Number of active items |
| `dashboard.completedCount` | `{{count}}` | Number of completed items |
| `dashboard.totalCount` | `{{count}}` | Total item count |
| `batch.trashConfirm` | `{{count}}` | Selected items count |
| `batch.deletedSummary` | `{{count}}` | Moved items count |
| `batch.updatedSummary` | `{{count}}` | Updated items count |
| `detail.seasonName` | `{{number}}` | Season index or number |
| `detail.deleteConfirm.message` | `{{title}}` | Item title being deleted |
| `secure.itemsCount` | `{{count}}` | Stored private notes count |
| `secure.ramStored` | `{{id}}` | In-memory secret item ID |
| `plugins.byAuthor` | `{{author}}` | Plugin author name |
| `plugins.uninstallConfirmMessage` | `{{name}}` | Plugin display name |
| `plugins.installSuccess` | `{{name}}`, `{{version}}` | Installed plugin name and version |
| `plugins.localVersion` | `{{version}}` | Locally installed version string |
| `settings.updateAvailable` | `{{version}}` | Available release version |
| `newItemModal.duplicateEncryptedError` | `{{title}}`, `{{section}}`, `{{category}}` | Duplicate encrypted entry details |
| `newItemModal.duplicateItemError` | `{{title}}`, `{{section}}`, `{{category}}` | Duplicate library entry details |
| `newTypeModal.reservedFolderError` | `{{folder}}` | Reserved folder name |
| `newTypeModal.duplicateSectionError` | `{{name}}` | Existing section name |
| `newTypeModal.duplicateFolderError` | `{{folder}}` | Existing folder name |
| `assetPicker.deleteConfirm` | `{{name}}` | Asset file name |
| `assetPicker.inUseWarning` | `{{items}}` | Comma-separated referencing items |
| `error.vault.folderExists` | `{{name}}` | Conflicting folder name |

---

## 3. Complete Keys & Base Values (`en.json`)

### `app`
* `app.title`: `"Media Vault"`
* `app.subtitle`: `"Your local-first media library"`
* `app.mountVault`: `"Open Library"`
* `app.savedSuccess`: `"Saved successfully"`

### `common`
* `common.save`: `"Save"`
* `common.saving`: `"Saving..."`
* `common.cancel`: `"Cancel"`
* `common.confirm`: `"Confirm"`
* `common.clear`: `"Clear"`
* `common.copied`: `"Copied"`
* `common.delete`: `"Delete"`
* `common.edit`: `"Edit"`
* `common.category`: `"Category"`
* `common.section`: `"Section"`
* `common.close`: `"Close"`
* `common.later`: `"Later"`
* `common.search`: `"Search..."`
* `common.status`: `"Status"`
* `common.rating`: `"Rating"`
* `common.coverImage`: `"Cover Image"`
* `common.upload`: `"Upload"`
* `common.gallery`: `"Gallery"`
* `common.untitled`: `"Untitled"`
* `common.viewAll`: `"View All"`
* `common.all`: `"All"`
* `common.loading`: `"Loading..."`
* `common.tags`: `"Tags"`
* `common.reset`: `"Reset"`

### `window`
* `window.minimize`: `"Minimize"`
* `window.maximize`: `"Maximize"`
* `window.close`: `"Close"`
* `window.newVault`: `"New Library"`
* `window.switchVault`: `"Switch Library"`
* `window.closeVault`: `"Close Library"`
* `window.forward`: `"Forward"`

### `titlebar`
* `titlebar.menu.file`: `"File"`
* `titlebar.menu.vault`: `"Library"`
* `titlebar.menu.view`: `"View"`

### `sidebar`
* `sidebar.dashboard`: `"Home"`
* `sidebar.favorites`: `"Favorites"`
* `sidebar.privateVault`: `"Private Vault"`
* `sidebar.trash`: `"Recycle Bin"`
* `sidebar.settings`: `"Settings"`
* `sidebar.addType`: `"New Section"`
* `sidebar.editSection`: `"Edit Section"`
* `sidebar.editCategory`: `"Edit Category"`
* `sidebar.deleteSection`: `"Delete Section"`
* `sidebar.deleteCategory`: `"Delete Category"`
* `sidebar.cannotDeleteSystemSection`: `"Default sections cannot be deleted"`
* `sidebar.lockAndExit`: `"Lock and Close"`
* `sidebar.unsavedConfirm.title`: `"Unsaved Changes"`
* `sidebar.unsavedConfirm.message`: `"If you leave now, your changes will be lost."`
* `sidebar.unsavedConfirm.confirm`: `"Discard and Leave"`
* `sidebar.unsavedConfirm.cancel`: `"Keep Editing"`

### `topbar`
* `topbar.searchPlaceholder`: `"Search by title, tag, or category..."`
* `topbar.newItem`: `"Add Media"`
* `topbar.gridView`: `"Grid View"`
* `topbar.kanbanView`: `"Board View"`
* `topbar.ctrlK`: `"Ctrl+K"`
* `topbar.sort.newest`: `"Recently modified"`
* `topbar.sort.alphabetical`: `"Alphabetical (A → Z)"`
* `topbar.sort.rating`: `"Top rated"`
* `topbar.sort.createdNewest`: `"Recently created"`
* `topbar.sort.createdOldest`: `"Oldest first"`
* `topbar.sort.progressRatio`: `"Progress (%)"`
* `topbar.sort.progressCurrent`: `"Progress (High to low)"`
* `topbar.sort.progressLeast`: `"Progress (Low to high)"`
* `topbar.sort.alphabeticalDesc`: `"Alphabetical (Z → A)"`
* `topbar.sort.custom`: `"Custom order"`
* `topbar.filters`: `"Filters & Sort"`
* `topbar.multiEdit`: `"Multi-Edit"`

### `sort`
* `sort.ascending`: `"Ascending"`
* `sort.descending`: `"Descending"`
* `sort.order`: `"Order"`
* `sort.updatedAt`: `"Last updated"`
* `sort.createdAt`: `"Date added"`
* `sort.title`: `"Name"`
* `sort.rating`: `"Rating"`
* `sort.progressCurrent`: `"Progress"`
* `sort.custom`: `"Custom"`
* `sort.endToStart`: `"Last to first"`
* `sort.startToEnd`: `"First to last"`

### `search`
* `search.noResults`: `"No results found for \"{{query}}\""`
* `search.navigate`: `"Navigate"`
* `search.select`: `"Select"`
* `search.matchesCount`: `"{{count}} matches"`

### `sections`
* `sections.series`: `"Series"`
* `sections.movies`: `"Movies"`
* `sections.books`: `"Books"`
* `sections.games`: `"Games"`
* `sections.articles`: `"Articles"`
* `sections.misc`: `"Misc"`

### `modes`
* `modes.episodes`: `"Episodes"`
* `modes.pages`: `"Pages"`
* `modes.hours`: `"Hours"`
* `modes.binary`: `"Done or Pending"`

### `dashboard`
* `dashboard.continue`: `"Continue"`
* `dashboard.noInProgress`: `"Nothing currently in progress"`
* `dashboard.recentlyAdded`: `"Recently Added"`
* `dashboard.resume`: `"Open"`
* `dashboard.emptyState`: `"Your library is empty. Add your first items to begin."`
* `dashboard.activeCount`: `"{{count}} active"`
* `dashboard.completedCount`: `"{{count}} completed"`
* `dashboard.totalCount`: `"{{count}} total"`
* `dashboard.featured`: `"Featured"`
* `dashboard.previous`: `"Previous"`
* `dashboard.next`: `"Next"`

### `grid`
* `grid.emptyState`: `"No items match your current view or filter"`
* `grid.noIcons`: `"No icons found"`
* `grid.hiddenBadge`: `"Hidden"`
* `grid.hideItem`: `"Hide item"`
* `grid.multiEditHint`: `"Click items to select them"`
* `grid.selectAll`: `"Select all"`
* `grid.showingHiddenNotice`: `"Showing hidden items"`
* `grid.unhideItem`: `"Unhide item"`

### `kanban`
* `kanban.columns.backlog`: `"To Start"`
* `kanban.columns.in_progress`: `"In Progress"`
* `kanban.columns.paused`: `"On Hold"`
* `kanban.columns.caught_up`: `"Caught Up"`
* `kanban.columns.completed`: `"Completed"`
* `kanban.emptyColumn`: `"No items here"`
* `kanban.hiddenColumns`: `"Hidden columns"`
* `kanban.showAllColumns`: `"Show all"`
* `kanban.pinColumn`: `"Pin column"`
* `kanban.unpinColumn`: `"Unpin column"`
* `kanban.hideColumn`: `"Hide column"`

### `mediaCard`
* `mediaCard.storedInPrivateVault`: `"Private Vault"`
* `mediaCard.decrement`: `"Step back"`
* `mediaCard.increment`: `"Step forward"`
* `mediaCard.editDetails`: `"Edit"`
* `mediaCard.delete`: `"Delete"`

### `batch`
* `batch.selected`: `"selected"`
* `batch.markCompleted`: `"Complete"`
* `batch.markCompletedTitle`: `"Mark as Completed"`
* `batch.addTag`: `"Tag"`
* `batch.addTagTitle`: `"Add tag"`
* `batch.trash`: `"Recycle Bin"`
* `batch.trashTitle`: `"Move to Recycle Bin"`
* `batch.clearTitle`: `"Clear selection"`
* `batch.tagPrompt`: `"Tag to add:"`
* `batch.trashConfirm`: `"Move {{count}} items to recycle bin?"`
* `batch.categoryPrompt`: `"Category name:"`
* `batch.deletedSummary`: `"{{count}} items moved to trash"`
* `batch.setCategory`: `"Category"`
* `batch.setCategoryTitle`: `"Change Category"`
* `batch.toggleFavoriteTitle`: `"Toggle Favorite"`
* `batch.toggleHiddenTitle`: `"Toggle Visibility"`
* `batch.updatedSummary`: `"{{count}} items updated"`

### `detail`
* `detail.back`: `"Back"`
* `detail.save`: `"Save Changes"`
* `detail.edit`: `"Edit Details"`
* `detail.saving`: `"Saving..."`
* `detail.status`: `"Status"`
* `detail.rating`: `"Rating"`
* `detail.releaseYear`: `"Year"`
* `detail.creator`: `"Creator"`
* `detail.studio`: `"Studio"`
* `detail.genres`: `"Genres and Tags"`
* `detail.customFields`: `"Custom Fields"`
* `detail.fieldName`: `"Name (e.g. Platform, Volume)"`
* `detail.fieldValue`: `"Value"`
* `detail.synopsis`: `"Overview"`
* `detail.notes`: `"Notes"`
* `detail.coverTitle`: `"Cover Image"`
* `detail.uploadNewImage`: `"Upload"`
* `detail.selectFromGallery`: `"From Gallery"`
* `detail.removeImage`: `"Remove Image"`
* `detail.progressTitle`: `"Progress"`
* `detail.currentProgress`: `"Current"`
* `detail.totalProgress`: `"Total"`
* `detail.progressUnit`: `"Unit"`
* `detail.titleLabel`: `"Title"`
* `detail.pickDate`: `"Pick Date"`
* `detail.seasonBreakdown`: `"Seasons"`
* `detail.addSeason`: `"Add Season"`
* `detail.seasonName`: `"Season {{number}}"`
* `detail.favorite`: `"Favorite"`
* `detail.markCompleted`: `"Mark as Completed"`
* `detail.markUncompleted`: `"Mark as Pending"`
* `detail.externalLinkWarning`: `"External Link"`
* `detail.externalLinkDesc`: `"You are opening this link in your default web browser:"`
* `detail.alwaysTrust`: `"Always trust links in this library"`
* `detail.openLink`: `"Open Link"`
* `detail.deleteConfirm.title`: `"Delete Item"`
* `detail.deleteConfirm.message`: `"Do you want to delete \"{{title}}\"? This action cannot be undone."`
* `detail.deleteConfirm.confirm`: `"Delete"`
* `detail.unsavedConfirm.title`: `"Unsaved Changes"`
* `detail.unsavedConfirm.message`: `"If you leave now, your changes will be lost."`
* `detail.unsavedConfirm.confirm`: `"Discard and Leave"`
* `detail.unsavedConfirm.cancel`: `"Keep Editing"`
* `detail.publicationStatus`: `"Release Status"`
* `detail.pubStatusNone`: `"Not set"`
* `detail.pubStatusOngoing`: `"Ongoing"`
* `detail.pubStatusFinished`: `"Finished"`
* `detail.pubStatusHiatus`: `"On Hiatus"`
* `detail.pubStatusCancelled`: `"Cancelled"`
* `detail.startDate`: `"Start Date"`
* `detail.endDate`: `"End Date"`
* `detail.externalLinks`: `"External Links"`
* `detail.linkLabel`: `"Label (e.g. Wiki, Store)"`
* `detail.relations`: `"Related Entries"`
* `detail.relationTargetPlaceholder`: `"Search entry title..."`
* `detail.relation.sequel`: `"Sequel"`
* `detail.relation.prequel`: `"Prequel"`
* `detail.relation.adaptation`: `"Adaptation"`
* `detail.relation.spin_off`: `"Spin-off"`
* `detail.relation.related`: `"Related"`
* `detail.collapsibleBlock`: `"Collapsible"`

### `secure`
* `secure.createPin`: `"Create Security PIN"`
* `secure.confirmPin`: `"Confirm Security PIN"`
* `secure.enterPin`: `"Enter your PIN"`
* `secure.setupSubtitle`: `"Choose a 4 to 6 digit code to protect your private notes."`
* `secure.unlockSubtitle`: `"Unlock your private items"`
* `secure.pinMinLength`: `"PIN must have at least 4 digits"`
* `secure.pinMismatch`: `"PIN codes do not match"`
* `secure.invalidPin`: `"Incorrect code"`
* `secure.setupFailed`: `"Setup failed"`
* `secure.forgotPin`: `"Forgot PIN? Use your recovery key"`
* `secure.keyCreatedTitle`: `"Recovery Key"`
* `secure.keyCreatedDesc`: `"Keep this key in a safe offline place. It is the only way to recover access if you forget your PIN."`
* `secure.copyKey`: `"Copy"`
* `secure.downloadKeyTxt`: `"Download .txt"`
* `secure.savedKeyConfirm`: `"I stored this key safely"`
* `secure.viewSubtitle`: `"Private notes stay safe in memory and clear when locked."`
* `secure.newSecret`: `"New Note"`
* `secure.lockNow`: `"Lock"`
* `secure.itemsCount`: `"Private Notes ({{count}})"`
* `secure.emptyItems`: `"No private notes yet"`
* `secure.createTitle`: `"New Note"`
* `secure.titlePlaceholder`: `"Title (e.g. Accounts, drafts, confidential notes)"`
* `secure.contentPlaceholder`: `"Type your private notes here..."`
* `secure.encryptAndSave`: `"Save Note"`
* `secure.ramStored`: `"Stored safely in memory • ID: {{id}}"`
* `secure.emptySecret`: `"(Empty note)"`
* `secure.emptySelection`: `"Select a note from the list or create one."`
* `secure.resetTitle`: `"Reset PIN"`
* `secure.resetDesc`: `"Restore access"`
* `secure.resetSuccess`: `"PIN reset. Unlocking private vault..."`
* `secure.enterKeyPrompt`: `"Enter your recovery key"`
* `secure.pinLengthError`: `"New PIN must be 4 to 6 digits"`
* `secure.recoveryKeyLabel`: `"Recovery Key (VAULT-XXXX-...)"`
* `secure.newPinLabel`: `"New PIN (4 to 6 digits)"`
* `secure.confirmNewPinLabel`: `"Confirm New PIN"`
* `secure.restoreAction`: `"Restore Access"`
* `secure.storePrivateVault`: `"Private Vault"`
* `secure.storePrivateVaultDesc`: `"Store with encryption inside your local folder."`
* `secure.encryptedBadge`: `"Private"`

### `trash`
* `trash.title`: `"Recycle Bin"`
* `trash.subtitle`: `"Deleted items stay here before being permanently removed."`
* `trash.emptyState`: `"The recycle bin is empty"`
* `trash.restore`: `"Restore"`
* `trash.deletePermanent`: `"Delete permanently"`
* `trash.emptyTrash`: `"Empty Bin"`
* `trash.confirmEmpty`: `"Permanently delete everything in the bin?"`
* `trash.confirmSingleDelete`: `"Permanently remove this item?"`
* `trash.deletedAt`: `"Deleted on"`
* `trash.loading`: `"Loading trash items..."`

### `plugins`
* `plugins.title`: `"Plugins"`
* `plugins.libraryTitle`: `"Plugin Library"`
* `plugins.librarySubtitle`: `"Manage local extensions installed in the .plugins folder of your library."`
* `plugins.exploreOfficialBtn`: `"Official Catalog"`
* `plugins.installFromZip`: `"Install from ZIP"`
* `plugins.installing`: `"Installing..."`
* `plugins.updating`: `"Updating..."`
* `plugins.openFolder`: `"Open folder"`
* `plugins.openFolderTooltip`: `"Open .plugins folder in file explorer"`
* `plugins.reloadTooltip`: `"Reload plugins"`
* `plugins.dropzoneHint`: `"Drag & drop a plugin .zip package here to install offline, or click to browse."`
* `plugins.searchPlaceholder`: `"Search installed plugins..."`
* `plugins.emptyTitle`: `"No plugins installed"`
* `plugins.emptyDesc`: `"Install a local .zip package or explore the official repository to add metadata scrapers and custom tools."`
* `plugins.byAuthor`: `"by {{author}}"`
* `plugins.noDescription`: `"No description provided"`
* `plugins.statusActive`: `"Active"`
* `plugins.statusInactive`: `"Inactive"`
* `plugins.openTool`: `"Open tool"`
* `plugins.activateTooltip`: `"Activate plugin"`
* `plugins.deactivateTooltip`: `"Deactivate plugin"`
* `plugins.uninstallTooltip`: `"Uninstall plugin"`
* `plugins.uninstallConfirmTitle`: `"Uninstall Plugin"`
* `plugins.uninstallConfirmMessage`: `"Are you sure you want to remove \"{{name}}\" from your library?"`
* `plugins.installSuccess`: `"Installed {{name}} v{{version}}"`
* `plugins.installError`: `"Failed to install plugin package"`
* `plugins.invalidZipDrop`: `"Please drop a valid .zip plugin archive."`
* `plugins.exploreTitle`: `"Official Plugin Catalog"`
* `plugins.exploreSubtitle`: `"On-demand community and official extensions verified for MediaVault."`
* `plugins.exploreNoticeTitle`: `"Local Sandbox (.plugins/)"`
* `plugins.exploreNoticeDesc`: `"Official extensions are downloaded into your library .plugins/ folder and run locally inside your workspace without modifying application binaries."`
* `plugins.registryUpdated`: `"Updated"`
* `plugins.backToLibrary`: `"Installed Plugins"`
* `plugins.refreshRegistry`: `"Refresh"`
* `plugins.searchCatalogPlaceholder`: `"Search catalog..."`
* `plugins.offlineTitle`: `"Unable to reach official plugin registry"`
* `plugins.offlineDesc`: `"Check your internet connection and try again. Local plugins continue working completely offline."`
* `plugins.retryBtn`: `"Retry"`
* `plugins.loadingCatalog`: `"Loading official catalog..."`
* `plugins.noCatalogResults`: `"No plugins matched your search criteria"`
* `plugins.installBtn`: `"Install"`
* `plugins.updateBtn`: `"Update"`
* `plugins.installedBadge`: `"Installed"`
* `plugins.localVersion`: `"Local: v{{version}}"`
* `plugins.notFound`: `"Plugin not found or unavailable in this library"`
* `plugins.mountError`: `"Error mounting plugin"`
* `plugins.noViewInterface`: `"The plugin does not provide a registered view interface"`

### `settings`
* `settings.title`: `"Settings"`
* `settings.subtitle`: `"Customize layout, sections, language, and updates."`
* `settings.tabGeneral`: `"General"`
* `settings.tabAppearance`: `"Appearance"`
* `settings.tabSchemas`: `"Sections"`
* `settings.tabAbout`: `"About"`
* `settings.languageSelector`: `"Language"`
* `settings.languageSelectorDesc`: `"Choose your interface language."`
* `settings.pluginBadge`: `"Plugin"`
* `settings.backupDesc`: `"Export your complete library, covers, plugins, and private vault into a single ZIP archive."`
* `settings.exportBackupBtn`: `"Export (.zip)"`
* `settings.exportingBackup`: `"Exporting ZIP..."`
* `settings.backupExportSuccess`: `"Backup exported successfully"`
* `settings.backupExportError`: `"Failed to export backup"`
* `settings.gridColumnsTitle`: `"Grid Columns"`
* `settings.gridColumnsDesc`: `"How many items appear in each row."`
* `settings.columnsShort`: `"cols"`
* `settings.sectionsTitle`: `"Library Sections"`
* `settings.sectionsSubtitle`: `"Organize your content categories, folders, and progress units."`
* `settings.addSection`: `"Add Section"`
* `settings.dragToReorder`: `"Drag to reorder"`
* `settings.moveUp`: `"Move Up"`
* `settings.moveDown`: `"Move Down"`
* `settings.label`: `"Name"`
* `settings.folder`: `"Folder"`
* `settings.progressMode`: `"Track by"`
* `settings.defaultUnit`: `"Unit"`
* `settings.deleteSection`: `"Delete Section"`
* `settings.defaultSectionLabel`: `"New Section"`
* `settings.defaultSectionFolder`: `"NewSection"`
* `settings.kanbanTitle`: `"Board Columns"`
* `settings.kanbanSubtitle`: `"Customize titles or reorder your progress columns."`
* `settings.addStatus`: `"Add Status"`
* `settings.removeStatus`: `"Remove Status"`
* `settings.defaultStatusLabel`: `"New Status"`
* `settings.modes.episodes`: `"Episodes"`
* `settings.modes.volumes`: `"Volumes"`
* `settings.modes.hours`: `"Hours"`
* `settings.modes.binary`: `"Done or Pending"`
* `settings.aboutAppSubtitle`: `"Local-first media tracker for personal collections"`
* `settings.privacyGuarantee`: `"MediaVault collects zero telemetry. Your catalog, covers, and AES-256-GCM encrypted notes stay 100% under your physical control."`
* `settings.checkForUpdates`: `"Check for Updates"`
* `settings.checkingUpdates`: `"Checking..."`
* `settings.upToDate`: `"MediaVault is up to date"`
* `settings.updateAvailable`: `"New version available: v{{version}}"`
* `settings.downloadingBackground`: `"Downloading update in the background..."`
* `settings.downloadingUpdate`: `"Downloading update..."`
* `settings.updateReady`: `"Update downloaded. Restart to apply."`
* `settings.installUpdate`: `"Restart and Update"`
* `settings.updateError`: `"Could not check for updates"`
* `settings.versionsTitle`: `"Versions"`
* `settings.systemInfo`: `"System Info"`
* `settings.creditsAndLinks`: `"Links & Resources"`
* `settings.githubRepo`: `"Releases & Documentation"`
* `settings.pluginsRepo`: `"Official Plugin Catalog"`
* `settings.reportIssue`: `"Report an Issue"`
* `settings.microsoftStore`: `"Microsoft Store"`
* `settings.supportTitle`: `"Support Development"`
* `settings.supportPaypal`: `"PayPal"`
* `settings.supportKofi`: `"Ko-fi"`
* `settings.supportGithub`: `"GitHub Sponsors"`
* `settings.savedSuccess`: `"Settings saved successfully"`
* `settings.saveError`: `"Could not save settings"`
* `settings.discard`: `"Discard"`
* `settings.changesDiscarded`: `"Changes discarded"`
* `settings.drops.releaseNotes`: `"Release Notes"`
* `settings.communityAndContact`: `"Community"`
* `settings.systemPlatform`: `"Platform"`
* `settings.offlineBadge`: `"OFFLINE-FIRST"`
* `settings.darkThemes`: `"Dark Themes"`
* `settings.lightThemes`: `"Light Themes"`

### `theme`
* `theme.title`: `"Themes and Colors"`
* `theme.reset`: `"Reset"`
* `theme.bgMain`: `"Main Background"`
* `theme.bgSurface`: `"Sidebar and Panels"`
* `theme.bgCard`: `"Card Background"`
* `theme.bgCardHover`: `"Card Hover"`
* `theme.textMain`: `"Main Text"`
* `theme.textMuted`: `"Secondary Text"`
* `theme.accentPrimary`: `"Primary Color"`
* `theme.accentSecondary`: `"Secondary Color"`
* `theme.accentDanger`: `"Warning Color"`
* `theme.accentSuccess`: `"Success Color"`
* `theme.borderSubtle`: `"Borders"`
* `theme.borderFocus`: `"Highlight Border"`
* `theme.customThemes`: `"Your Themes"`
* `theme.fineTune`: `"Color Fine-Tuning"`
* `theme.savePreset`: `"Save Theme"`
* `theme.deleteTheme`: `"Delete Theme"`
* `theme.themeNamePlaceholder`: `"Theme name..."`
* `theme.bgChrome`: `"Bars & Dock"`
* `theme.bgChromeGradient`: `"Bars Gradient"`
* `theme.bgElevated`: `"Elevated Surfaces"`
* `theme.shelfWood`: `"Shelf Tone"`
* `theme.accentGlow`: `"Accent Glow"`
* `theme.visualEffects`: `"Visual Effects"`
* `theme.livePreview`: `"Preview"`
* `theme.ambientGlow`: `"Ambient Glow"`
* `theme.accentGradient`: `"Accent Gradients"`
* `theme.surfaceDepth`: `"Surface Depth"`
* `theme.presetUpdated`: `"Theme updated!"`
* `theme.updateAction`: `"Update"`
* `theme.updatePreset`: `"Update Theme"`

### `newItemModal`
* `newItemModal.title`: `"Add Media"`
* `newItemModal.titleLabel`: `"Title"`
* `newItemModal.titlePlaceholder`: `"Type the title..."`
* `newItemModal.creating`: `"Saving..."`
* `newItemModal.createAction`: `"Create Item"`
* `newItemModal.searchingData`: `"Searching details..."`
* `newItemModal.autoFillPlugin`: `"Autofill via Plugin"`
* `newItemModal.duplicateEncryptedError`: `"An encrypted item named \"{{title}}\" already exists in {{section}} / {{category}}"`
* `newItemModal.duplicateItemError`: `"An item named \"{{title}}\" already exists in {{section}} / {{category}}"`

### `newTypeModal`
* `newTypeModal.title`: `"New Section"`
* `newTypeModal.nameLabel`: `"Section Name"`
* `newTypeModal.namePlaceholder`: `"E.g. Manga, Anime, Shows, Books"`
* `newTypeModal.modeLabel`: `"Progress Tracking"`
* `newTypeModal.unitLabel`: `"Unit Name"`
* `newTypeModal.unitPlaceholder`: `"E.g. chapter, episode, volume"`
* `newTypeModal.iconLabel`: `"Icon"`
* `newTypeModal.reservedFolderError`: `"{{folder}} is a reserved system folder name"`
* `newTypeModal.duplicateSectionError`: `"A section named \"{{name}}\" already exists"`
* `newTypeModal.duplicateFolderError`: `"A folder named \"{{folder}}\" already exists in this library"`

### `assetPicker`
* `assetPicker.title`: `"Choose from Gallery"`
* `assetPicker.loading`: `"Finding images..."`
* `assetPicker.empty`: `"No images found in your library"`
* `assetPicker.deleteTitle`: `"Delete Image"`
* `assetPicker.deleteConfirm`: `"Delete \"{{name}}\" permanently? This cannot be undone."`
* `assetPicker.inUseWarning`: `"This image is used in: {{items}}. Deleting it will remove their cover. Continue?"`

### `orphanResolver`
* `orphanResolver.title`: `"Attached Files"`
* `orphanResolver.description`: `"This item contains attached files. Decide where to send them before deleting."`
* `orphanResolver.moveToTrash`: `"Move to Recycle Bin"`
* `orphanResolver.moveToMisc`: `"Move to Misc"`
* `orphanResolver.applyAndContinue`: `"Confirm & Delete"`

### `confirmDialog`
* `confirmDialog.defaultTitle`: `"Confirm"`
* `confirmDialog.defaultMessage`: `"Do you want to proceed?"`

### `updater`
* `updater.status.devMode`: `"Updates are disabled in development mode"`

### `error`
* `error.secure.invalidRecoveryKey`: `"Invalid recovery key"`
* `error.vault.invalidDirectory`: `"The selected folder is not a valid MediaVault library"`
* `error.vault.folderExists`: `"A folder named \"{{name}}\" already exists in the selected directory."`

### `filter`
* `filter.progressRange`: `"Progress"`
* `filter.totalRange`: `"Total"`
* `filter.showHidden`: `"Show hidden"`
* `filter.hideHidden`: `"Hide hidden"`