# Shadow Log: Obsidian 1.15.1 → 1.16.2

> What the update actually changed, read from the shipped code of two public releases. Every item cites the file and line (in the js-beautify output) where it was found. Automated heuristics: "possible", not "confirmed".

| | old | new |
|---|---|---|
| version | 1.15.1 | 1.16.2 |
| released | 2026-11-12 | 2026-12-22 |
| artifact | https://github.com/obsidianmd/obsidian-releases/releases/download/v1.15.1/obsidian-1.15.1.asar.gz | https://github.com/obsidianmd/obsidian-releases/releases/download/v1.16.2/obsidian-1.16.2.asar.gz |
| files in bundle | 368 | 366 |

Official notes: https://github.com/obsidianmd/obsidian-releases/releases/tag/v1.16.2 · https://obsidian.md/changelog/

**Release-notes cross-check:** 5 of the 10 top findings checked were not found in the official notes for 1.15.1→1.16.2. The check is a plain-text match and can miss reworded announcements.

Generated 2026-12-22T23:00:18.485Z by shadow-log 0.1.0.

## At a glance

| category | added | removed | changed |
|---|---:|---:|---:|
| Telemetry, analytics & tracking | 0 | 0 |  |
| API endpoints (paths) | 0 | 0 |  |
| Contacted / referenced domains | 0 | 2 |  |
| Electron IPC channels & protocols | 1 | 0 |  |
| Feature-flag / experiment-like identifiers | 0 | 0 |  |
| Settings, config & storage keys | 4 | 1 |  |
| Commands | 17 | 0 |  |
| UI strings (localization) | 193 | 35 | 22 |
| Dependencies & bundled libraries | 0 | 0 |  |
| Full URLs | 3 | 5 |  |
| Files in bundle | 0 | 2 | 65 |

## Top findings

### 1. New UI string group `setting.about` (12 strings)

*Score 83 · 12 new UI strings under one prefix · keywords: license*

Official notes: mentioned (matched "about" in the 1.16.2 (public) notes)

- `setting.about.labelCommercialLicenseCheckFailed` = "Unable to verify license: "
- `setting.about.option24HourTime` = "24-hour time"
- `setting.about.optionDateFormat` = "Date format"
- `setting.about.optionDateFormatDefault` = "Default (based on locale)"
- `setting.about.optionDateFormatDescription` = "Choose how dates are displayed throughout the app."
- `setting.about.optionDigits` = "Digits"
- `setting.about.optionDigitsDefault` = "Default ({{digits}})"
- `setting.about.optionDigitsDescription` = "Choose the digits used in daily note names, templates and other formatted dates."
- `setting.about.optionFirstDayOfWeek` = "First day of week"
- `setting.about.optionFirstDayOfWeekDefault` = "Default ({{day}})"
- …and 2 more (see UI strings section)

Evidence: `i18n.js` in the new build.

### 2. New UI string group `setting.mobileToolbar` (48 strings)

*Score 83 · 48 new UI strings under one prefix · keywords: camera*

Official notes: mentioned (matched "Plain text" in the 1.16.2 (public) notes)

- `setting.mobileToolbar.actionSwitchCamera` = "Switch camera"
- `setting.mobileToolbar.labelCameraDenied` = "Allow camera access in Settings to take a photo."
- `setting.mobileToolbar.labelCameraUnavailable` = "No camera is available."
- `setting.mobileToolbar.optionAttachMenuCamera` = "Camera"
- `setting.mobileToolbar.actionAddPhotos` = "Add {{count}} photo"
- `setting.mobileToolbar.actionAddPhotos_plural` = "Add {{count}} photos"
- `setting.mobileToolbar.actionAllPhotos` = "All photos"
- `setting.mobileToolbar.actionDiscardDrawing` = "Discard"
- `setting.mobileToolbar.actionSaveScanAsImages` = "Save as image"
- `setting.mobileToolbar.actionSaveScanAsImages_plural` = "Save as images"
- …and 38 more (see UI strings section)

Evidence: `i18n.js` in the new build.

### 3. New UI string group `interface` (12 strings)

*Score 73 · 12 new UI strings under one prefix*

Official notes: not found in the notes for 1.15.1→1.16.2 (searched for: "No menu items found", "Switched default view for new tabs to Source", "Search menu", "Collapse left sidebar")

- `interface.find` = "Find"
- `interface.labelCommands` = "Commands"
- `interface.labelMenu` = "Menu"
- `interface.labelNoMenuItems` = "No menu items found."
- `interface.msgSwitchedToSource` = "Switched default view for new tabs to Source."
- `interface.navigation` = "Navigation"
- `interface.promptSearch` = "Search..."
- `interface.promptSearchMenu` = "Search menu..."
- `interface.sidebarCollapseLeft` = "Collapse left sidebar"
- `interface.sidebarCollapseRight` = "Collapse right sidebar"
- …and 2 more (see UI strings section)

Evidence: `i18n.js` in the new build.

### 4. New UI string group `plugins.noteComposer` (14 strings)

*Score 73 · 14 new UI strings under one prefix*

Official notes: mentioned (matched "noteComposer" in the 1.16.2 (public) notes)

- `plugins.noteComposer.actionMergeNotes` = "Merge {{count}} notes"
- `plugins.noteComposer.buttonIntoNewNote` = "Into new note"
- `plugins.noteComposer.labelMergeContents` = "Add the contents of “{{source}}” to “{{destination}}”?"
- `plugins.noteComposer.labelMergeContents_plural` = "Add the contents of {{count}} notes to “{{destination}}”?"
- `plugins.noteComposer.labelMergeNotes` = "Merge notes"
- `plugins.noteComposer.labelMergePermanentDelete` = "Choosing Merge will permanently delete the source note."
- `plugins.noteComposer.labelMergePermanentDelete_plural` = "Choosing Merge will permanently delete the source notes."
- `plugins.noteComposer.labelMergeSystemTrash` = "Choosing Merge will move the source note to your system trash."
- `plugins.noteComposer.labelMergeSystemTrash_plural` = "Choosing Merge will move the source notes to your system trash."
- `plugins.noteComposer.labelMergeVaultTrash` = "Choosing Merge will move the source note to the “.trash” folder in your vault."
- …and 4 more (see UI strings section)

Evidence: `i18n.js` in the new build.

### 5. New UI string group `plugins.tagPane` (26 strings)

*Score 73 · 26 new UI strings under one prefix*

Official notes: mentioned (matched "Move to" in the 1.16.2 (public) notes)

- `plugins.tagPane.actionMoveTo` = "Move to..."
- `plugins.tagPane.buttonMerge` = "Merge"
- `plugins.tagPane.instructionMoveToNew` = "to move into a new tag"
- `plugins.tagPane.labelAndMore` = "and {{count}} more"
- `plugins.tagPane.labelDragMoveInto` = "Move into {{tag}}"
- `plugins.tagPane.labelDragMoveToTopLevel` = "Move to the top level"
- `plugins.tagPane.labelMergeTags` = "Merge tags"
- `plugins.tagPane.labelNestedTags` = "{{count}} nested tag"
- `plugins.tagPane.labelNestedTags_plural` = "{{count}} nested tags"
- `plugins.tagPane.labelNoTagsToMoveTo` = "No matching tags."
- …and 16 more (see UI strings section)

Evidence: `i18n.js` in the new build.

### 6. New UI string group `setting.policy` (10 strings)

*Score 65 · 10 new UI strings under one prefix*

Official notes: not found in the notes for 1.15.1→1.16.2 (searched for: "policy", "Plugin “” is managed by your organization's policy", "Not permitted by your organization's policy", "Required by your organization's policy")

- `setting.policy.labelBlocked` = "Blocked"
- `setting.policy.labelRequired` = "Required"
- `setting.policy.msgManagedPluginProblem` = "There's a problem with your organization's copy of this plugin. See {{debugInfo}} for details."
- `setting.policy.msgManagedPluginUnavailable` = "Plugin “{{name}}” can't be enabled until your organization's copy is available. See "Show debug info" for details."
- `setting.policy.msgPluginManagedByPolicy` = "Plugin “{{name}}” is managed by your organization's policy."
- `setting.policy.msgPluginNeedsNewerApp` = "Plugin “{{name}}” v{{version}} needs a newer version of Obsidian."
- `setting.policy.msgPluginNotPermitted` = "Plugin “{{name}}” is not permitted by your organization's policy."
- `setting.policy.tooltipNotPermittedByPolicy` = "Not permitted by your organization's policy."
- `setting.policy.tooltipRequiredByPolicy` = "Required by your organization's policy."
- `setting.policy.tooltipTurnedOffByPolicy` = "Turned off by your organization's policy."

Evidence: `i18n.js` in the new build.

### 7. New UI string group `interface.startScreen` (7 strings)

*Score 63 · 7 new UI strings under one prefix · keywords: location*

Official notes: not found in the notes for 1.15.1→1.16.2 (searched for: "startScreen", "start Screen", "A folder with this name already exists in this location", "Create vault")

- `interface.startScreen.msgVaultFolderExists` = "A folder with this name already exists in this location."
- `interface.startScreen.buttonCreateVaultConfirm` = "Create vault"
- `interface.startScreen.labelNewVaultSettingsCopyHint` = "Copies settings, plugins, themes, snippets and hotkeys. Open tabs and bookmarks stay behind."
- `interface.startScreen.labelNewVaultSettingsEmptyHint` = "Starts with default settings, with no plugins or themes."
- `interface.startScreen.msgSettingsCopyFailed` = "Some settings could not be copied from the other vault. This vault opened with the settings that could be copied."
- `interface.startScreen.optionNewVaultSettingsCopy` = "Settings from a vault"
- `interface.startScreen.optionNewVaultSettingsEmpty` = "Default settings"

Evidence: `i18n.js` in the new build.

### 8. New IPC channel `authorize-unc-host` (renderer, sendSync)

*Score 60 · keywords: authorize*

Official notes: not found in the notes for 1.15.1→1.16.2 (searched for: "authorize unc host")

Evidence:
- `main.js:6346` → `}), r.ipcMain.on("authorize-unc-host", async (i, s, p) => {`
- `app.js:56337` → `return electron.ipcRenderer.sendSync("authorize-unc-host", o, t)`

### 9. New UI string group `interface.startScreen.mobile` (4 strings)

*Score 56 · 4 new UI strings under one prefix · 4 not referenced by code yet*

Official notes: not found in the notes for 1.15.1→1.16.2 (searched for: "Discard action", "Pending action", "Pending action for")

- `interface.startScreen.mobile.buttonDiscardAction` = "Discard action" *(no code reference found)*
- `interface.startScreen.mobile.labelPendingAction` = "Pending action" *(no code reference found)*
- `interface.startScreen.mobile.labelPendingActionForVault` = "Pending action for {{vault}}" *(no code reference found)*
- `interface.startScreen.mobile.msgLinkVaultNotFound` = "This link is for a vault named “{{vault}}”, which isn't on this device." *(no code reference found)*

Evidence: `i18n.js` in the new build.

### 10. New UI string group `interface.datePicker` (7 strings)

*Score 53 · 7 new UI strings under one prefix*

Official notes: mentioned (matched "datePicker" in the 1.16.2 (public) notes)

- `interface.datePicker.buttonClear` = "Clear"
- `interface.datePicker.buttonNextMonth` = "Next month"
- `interface.datePicker.buttonNow` = "Now"
- `interface.datePicker.buttonPreviousMonth` = "Previous month"
- `interface.datePicker.buttonToday` = "Today"
- `interface.datePicker.labelCalendar` = "Choose date"
- `interface.datePicker.labelTime` = "Choose time"

Evidence: `i18n.js` in the new build.

## New UI string groups

Strings are grouped by key prefix. Groups whose strings no first-party code references yet are candidates for unreleased features.

| group | new strings | unreferenced | sample |
|---|---:|---:|---|
| `setting.about` | 12 | 0 | "Unable to verify license: " |
| `setting.mobileToolbar` | 48 | 0 | "Switch camera" |
| `interface` | 12 | 0 | "Find" |
| `plugins.noteComposer` | 14 | 0 | "Merge {{count}} notes" |
| `plugins.tagPane` | 26 | 0 | "Move to..." |
| `setting.policy` | 10 | 0 | "Blocked" |
| `interface.startScreen` | 7 | 0 | "A folder with this name already exists in this location." |
| `interface.startScreen.mobile` | 4 | 4 | "Discard action" |
| `interface.datePicker` | 7 | 0 | "Clear" |
| `interface.menu` | 7 | 0 | "Property" |
| `interface.mobile.newMenu` | 5 | 0 | "Base" |
| `plugins.quickSwitcher` | 5 | 0 | "Search current file menu" |
| `setting` | 5 | 0 | "Create folder “{{path}}”" |
| `callout.type` | 4 | 0 | "Danger" |
| `plugins.commandPalette` | 4 | 0 | "Go to hotkeys" |
| `plugins.sync` | 1 | 0 | "Filter" |
| `setting.account` | 1 | 0 | "Logging in..." |
| `setting.appearance` | 3 | 0 | "Native interface" |
| `setting.file` | 3 | 0 | "Template file “{{template}}” not found." |
| `editor.search` | 2 | 0 | "Find or replace" |
| `menuItems` | 2 | 0 | "Backlinks" |
| `setting.hotkeys` | 2 | 0 | "Filter" |
| `table` | 2 | 0 | "Reset column alignment" |
| `commands` | 1 | 0 | "Find in view" |
| `editor.linkSuggestion` | 1 | 0 | "Footnote" |
| `plugins.backlinks` | 1 | 0 | "Changing this setting shows or hides backlinks in all open note tabs and sets th" |
| `plugins.properties` | 1 | 0 | "Reveal in property list" |
| `setting.editor` | 1 | 0 | "Source" |
| `setting.interface` | 1 | 0 | "Controls" |
| `setting.thirdPartyPlugin` | 1 | 0 | "Filter" |

## Details by category

### Contacted / referenced domains

<details><summary>Removed (2)</summary>

| score | removed | evidence |
|---:|---|---|
| 8 | `code.google.com` _(vendor)_ | `lib/readability.js:19` → `* available at: http://code.google.com/p/arc90labs-readability` |
| 8 | `minify-js.com` _(vendor)_ | `lib/readability.js:25` → `* 2. Run source through https://minify-js.com with default settings` |

</details>

### Electron IPC channels & protocols

<details open><summary>Added (1)</summary>

| score | added | evidence |
|---:|---|---|
| 60 | `authorize-unc-host` | `main.js:6346` → `}), r.ipcMain.on("authorize-unc-host", async (i, s, p) => {` |

</details>

### Settings, config & storage keys

<details open><summary>Added (4)</summary>

| score | added | evidence |
|---:|---|---|
| 30 | `mobileNativeInterface` | `app.js:162177` → `Q.useNativeMenu = Bv.isOffered() && this.vault.getConfig("mobileNativeInterface");` |
| 30 | `mobileNavbarCommands` | `app.js:86119` → `Qhe() ? r = this.app.vault.getConfig("mobileNavbarCommands") : i = 1 / 0;` |
| 30 | `mobileToolbarButtons` | `app.js:87539` → `let n = this.barEl ? [...new Set(t.vault.getConfig("mobileToolbarButtons"))].filter(s => Object.hasOwn(qS, s) \|\| !!i.findCommand(s)) : null,` |
| 30 | `newFileTemplate` | `app.js:161538` → `let k = e.getConfig("newFileTemplate"),` |

</details>

<details><summary>Removed (1)</summary>

| score | removed | evidence |
|---:|---|---|
| 21 | `tag-pane-fold` | `app.js:138376` → `…Tags(), a = Object.keys(n), s = this.tagDoms = {}, l = this.app.loadLocalStorage("tag-pane-fold"), c = new Set(l \|\| null);` |

</details>

### Commands

<details open><summary>Added (17)</summary>

| score | added | evidence |
|---:|---|---|
| 50 | `keychain:add` | `app.js:77094` → `id: "keychain:add",` |
| 50 | `sync-log:filter` | `app.js:154629` → `id: "sync-log:filter",` |
| 35 | `find:mode` | `app.js:97243` → `id: "find:mode",` |
| 35 | `find:next` | `app.js:97252` → `id: "find:next",` |
| 35 | `find:previous` | `app.js:97248` → `id: "find:previous",` |
| 35 | `find:replace` | `app.js:97256` → `id: "find:replace",` |
| 35 | `find:replace-all` | `app.js:97261` → `id: "find:replace-all",` |
| 35 | `hotkeys:filter` | `app.js:122207` → `id: "hotkeys:filter",` |
| 35 | `hotkeys:hotkey` | `app.js:122203` → `id: "hotkeys:hotkey",` |
| 35 | `sheet:back` | `app.js:85801` → `id: "sheet:back",` |
| 35 | `sheet:close` | `app.js:85795` → `id: "sheet:close",` |
| 35 | `switcher:search-file-menu` | `app.js:152880` → `id: "switcher:search-file-menu",` |
| 35 | `tab-row:navigation` | `app.js:86324` → `id: "tab-row:navigation",` |
| 35 | `tab-switcher:done` | `app.js:86401` → `id: "tab-switcher:done",` |
| 35 | `tab-switcher:new` | `app.js:86381` → `id: "tab-switcher:new",` |
| 35 | `tab-switcher:tabs` | `app.js:86387` → `id: "tab-switcher:tabs",` |
| 35 | `toolbar:keyboard` | `app.js:87156` → `id: "toolbar:keyboard",` |

</details>

### UI strings (localization)

<details open><summary>Added (193)</summary>

| score | added | evidence |
|---:|---|---|
| 40 | `interface.startScreen.mobile.buttonDiscardAction` | "Discard action" **(unreferenced)** |
| 40 | `interface.startScreen.mobile.labelPendingAction` | "Pending action" **(unreferenced)** |
| 40 | `interface.startScreen.mobile.labelPendingActionForVault` | "Pending action for {{vault}}" **(unreferenced)** |
| 40 | `interface.startScreen.mobile.msgLinkVaultNotFound` | "This link is for a vault named “{{vault}}”, which isn't on this device." **(unreferenced)** |
| 30 | `interface.startScreen.msgVaultFolderExists` | "A folder with this name already exists in this location." |
| 30 | `plugins.sync.labelFilter` | "Filter" |
| 30 | `setting.about.labelCommercialLicenseCheckFailed` | "Unable to verify license: " |
| 30 | `setting.account.messageLoggingIn` | "Logging in..." |
| 30 | `setting.mobileToolbar.actionSwitchCamera` | "Switch camera" |
| 30 | `setting.mobileToolbar.labelCameraDenied` | "Allow camera access in Settings to take a photo." |
| 30 | `setting.mobileToolbar.labelCameraUnavailable` | "No camera is available." |
| 30 | `setting.mobileToolbar.optionAttachMenuCamera` | "Camera" |
| 15 | `callout.type.danger` | "Danger" |
| 15 | `callout.type.failure` | "Failure" |
| 15 | `callout.type.note` | "Note" |
| 15 | `callout.type.summary` | "Summary" |
| 15 | `commands.findInView` | "Find in view" |
| 15 | `editor.linkSuggestion.placeholderFootnote` | "Footnote" |
| 15 | `editor.search.labelFindMode` | "Find or replace" |
| 15 | `editor.search.labelModeReplace` | "Find and replace" |
| 15 | `interface.datePicker.buttonClear` | "Clear" |
| 15 | `interface.datePicker.buttonNextMonth` | "Next month" |
| 15 | `interface.datePicker.buttonNow` | "Now" |
| 15 | `interface.datePicker.buttonPreviousMonth` | "Previous month" |
| 15 | `interface.datePicker.buttonToday` | "Today" |
| 15 | `interface.datePicker.labelCalendar` | "Choose date" |
| 15 | `interface.datePicker.labelTime` | "Choose time" |
| 15 | `interface.find` | "Find" |
| 15 | `interface.labelCommands` | "Commands" |
| 15 | `interface.labelMenu` | "Menu" |
| 15 | `interface.labelNoMenuItems` | "No menu items found." |
| 15 | `interface.menu.addPropertyShort` | "Property" |
| 15 | `interface.menu.copyAsMarkdown` | "Copy as Markdown" |
| 15 | `interface.menu.copyLink` | "Copy link" |
| 15 | `interface.menu.duplicate` | "Duplicate" |
| 15 | `interface.menu.findInNote` | "Find in note" |
| 15 | `interface.menu.makeCopy` | "Make a copy" |
| 15 | `interface.menu.move` | "Move" |
| 15 | `interface.mobile.newMenu.base` | "Base" |
| 15 | `interface.mobile.newMenu.canvas` | "Canvas" |
| 15 | `interface.mobile.newMenu.capture` | "Capture" |
| 15 | `interface.mobile.newMenu.note` | "Note" |
| 15 | `interface.mobile.newMenu.title` | "New" |
| 15 | `interface.msgSwitchedToSource` | "Switched default view for new tabs to Source." |
| 15 | `interface.navigation` | "Navigation" |
| 15 | `interface.promptSearch` | "Search..." |
| 15 | `interface.promptSearchMenu` | "Search menu..." |
| 15 | `interface.sidebarCollapseLeft` | "Collapse left sidebar" |
| 15 | `interface.sidebarCollapseRight` | "Collapse right sidebar" |
| 15 | `interface.sidebarExpandLeft` | "Expand left sidebar" |
| 15 | `interface.sidebarExpandRight` | "Expand right sidebar" |
| 15 | `interface.startScreen.buttonCreateVaultConfirm` | "Create vault" |
| 15 | `interface.startScreen.labelNewVaultSettingsCopyHint` | "Copies settings, plugins, themes, snippets and hotkeys. Open tabs and bookmarks stay behin" |
| 15 | `interface.startScreen.labelNewVaultSettingsEmptyHint` | "Starts with default settings, with no plugins or themes." |
| 15 | `interface.startScreen.msgSettingsCopyFailed` | "Some settings could not be copied from the other vault. This vault opened with the setting" |
| 15 | `interface.startScreen.optionNewVaultSettingsCopy` | "Settings from a vault" |
| 15 | `interface.startScreen.optionNewVaultSettingsEmpty` | "Default settings" |
| 15 | `menuItems.backlinks` | "Backlinks" |
| 15 | `menuItems.properties` | "Properties" |
| 15 | `plugins.backlinks.optionBacklinkInDocumentAllTabsDesc` | "Changing this setting shows or hides backlinks in all open note tabs and sets the default " |

_…133 more in the JSON report._

</details>

<details><summary>Removed (35)</summary>

| score | removed | evidence |
|---:|---|---|
| 21 | `interface.startScreen.labelNewVaultLocationPreview` | "Your new vault will be placed in: " |
| 21 | `interface.startScreen.optionNewVaultLocationDescription` | "Pick a place to put your new vault." |
| 21 | `plugins.publish.labelNavigationModalTitle` | "Navigation" |
| 21 | `setting.about.labelLicenseKey` | "License key" |
| 11 | `callout.type.important` | "Important" |
| 11 | `commands.searchCurrentFile` | "Search current file" |
| 11 | `interface.menu.replace` | "Replace..." |
| 11 | `menuItems.find` | "Find" |
| 11 | `plugins.backlinks.menuOptBacklinksInDocument` | "Backlinks in document" |
| 11 | `plugins.backlinks.optionBacklinkInDocumentDesc` | "Make backlinks visible in new tabs by default." |
| 11 | `plugins.bookmarks.actionCollapseAll` | "Collapse all" |
| 11 | `plugins.canvas.actionDuplicate` | "Duplicate" |
| 11 | `plugins.fileExplorer.menuOptMakeCopy` | "Make a copy" |
| 11 | `plugins.fileExplorer.menuOptMakeCopyMac` | "Duplicate" |
| 11 | `plugins.noteComposer.labelConfirmFileMerge` | "Are you sure you want to merge “{{file}}” into “{{destination}}”? “{{file}}” will be delet" |
| 11 | `plugins.noteComposer.labelMergeFile` | "Merge file" |
| 11 | `plugins.noteComposer.optionConfirmFileMerge` | "Confirm file merge" |
| 11 | `plugins.noteComposer.optionConfirmFileMergeDescription` | "Prompt before merge two files." |
| 11 | `plugins.search.promptStartSearch` | "Search..." |
| 11 | `plugins.tagPane.actionCollapseAll` | "Collapse all" |
| 11 | `plugins.tagPane.actionExpandAll` | "Expand all" |
| 11 | `setting.corePlugin.tooltipRequiredByPolicy` | "Required by your organization's policy." |
| 11 | `setting.corePlugin.tooltipTurnedOffByPolicy` | "Turned off by your organization's policy." |
| 11 | `setting.editor.optionDefaultEditingMode` | "Default editing mode" |
| 11 | `setting.editor.optionDefaultEditingModeDescription` | "The default editing mode a new tab will start with." |
| 11 | `setting.editor.optionDefaultEditingModeLivePreview` | "Live Preview" |
| 11 | `setting.editor.optionDefaultEditingModeSource` | "Source mode" |
| 11 | `setting.interface.optionMobile` | "Mobile" |
| 11 | `setting.mobileToolbar.name` | "Toolbar" |
| 11 | `setting.mobileToolbar.optionAttachFile` | "Choose file" |
| 11 | `setting.mobileToolbar.optionMoreToolbarOptions` | "More toolbar options" |
| 11 | `setting.mobileToolbar.placeholderSelectQuickAction` | "Select Quick Action..." |
| 11 | `setting.thirdPartyPlugin.msgPluginNotPermitted` | "Plugin “{{name}}” is not permitted by your organization's policy." |
| 11 | `setting.thirdPartyPlugin.placeholderCommunityPlugins` | "Search community plugins..." |
| 11 | `setting.thirdPartyPlugin.tooltipNotPermittedByPolicy` | "Not permitted by your organization's policy." |

</details>

<details><summary>Changed (22)</summary>

| key | before | after |
|---|---|---|
| `plugins.sync.labelIcloudDriveWarning` | "If you are using iCloud Drive, your Documents and Desktop folders might be synce" | "iCloud Drive may sync your Documents and Desktop folders, which can conflict wit" |
| `plugins.sync.labelThirdPartySyncWarningDesc` | "Warning: Your vault seems to be using {{service}} as a third party sync service." | "This folder seems to be synced by {{service}}. Using Obsidian Sync with it too c" |
| `commands.searchReplaceCurrentFile` | "Search & replace in current file" | "Find and replace in note" |
| `commands.toggleSourceMode` | "Toggle Live Preview/Source mode" | "Toggle source mode" |
| `interface.menu.toggleReadingView` | "Reading view" | "Read" |
| `interface.menu.toggleSourceMode` | "Source mode" | "Source" |
| `interface.msgSwitchedToEdit` | "Switched default view mode to editing view." | "Switched default view for new tabs to Edit." |
| `interface.msgSwitchedToRead` | "Switched default view mode to reading view." | "Switched default view for new tabs to Read." |
| `interface.startScreen.msgEmptyVaultName` | "Vault name cannot be empty." | "Enter a name for the vault." |
| `interface.startScreen.msgInvalidFolder` | "Please pick a valid folder." | "Choose a folder for the vault." |
| `menuItems.readingView` | "Reading View" | "Read" |
| `menuItems.sourceMode` | "Source Mode" | "Source" |
| `plugins.editorStatus.editLivePreview` | "Live Preview" | "Edit" |
| `plugins.editorStatus.editSource` | "Source mode" | "Source" |
| `plugins.editorStatus.read` | "Reading" | "Read" |
| `plugins.fileExplorer.actionChangeSort` | "Change sort order" | "Sort" |
| `plugins.fileRecovery.labelNoHistoryFound` | "Snapshots found." | "No snapshots found." |
| `plugins.noteComposer.actionMergeFile` | "Merge entire file with..." | "Merge file with..." |
| `plugins.pagePreview.labelSourceEditor` | "Editing view" | "Edit and Source" |
| `plugins.pagePreview.labelSourcePreview` | "Reading view" | "Read" |
| `setting.editor.optionDefaultNewTabViewEditing` | "Editing view" | "Edit" |
| `setting.editor.optionDefaultNewTabViewReading` | "Reading view" | "Read" |

</details>

### Full URLs

<details open><summary>Added (3)</summary>

| score | added | evidence |
|---:|---|---|
| 20 | `https://community.obsidian.md` | `app.js:58076` → `coe = "https://community.obsidian.md",` |
| 20 | `https://obsidian.md/` | `app.js:129125` → `…s.useragent = navigator.userAgent), $3e.test(o) && (s.httpreferrer = "https://obsidian.md/"), oq(o) && (s.addEventListener("dom-ready", async () => {` |
| 5 | `https://unpkg.com/defuddle@0.19.13/dist/index.full.js` _(vendor)_ | `lib/defuddle.full.js:1` → `// Source: https://unpkg.com/defuddle@0.19.13/dist/index.full.js` |

</details>

<details><summary>Removed (5)</summary>

| score | removed | evidence |
|---:|---|---|
| 14 | `https://releases.obsidian.md/youtube?v=` | `quicklook.js:12713` → `…= "https:" && /obsidian/i.test(navigator.userAgent) ? (r = "https://releases.obsidian.md/youtube?v=" + e[1], e[2] && (r += "&start=" + e[2])) : (r = "https://ww…` |
| 4 | `http://code.google.com/p/arc90labs-readability` _(vendor)_ | `lib/readability.js:19` → `* available at: http://code.google.com/p/arc90labs-readability` |
| 4 | `https://minify-js.com` _(vendor)_ | `lib/readability.js:25` → `* 2. Run source through https://minify-js.com with default settings` |
| 4 | `https://unpkg.com/browse/@mozilla/readability@0.4.4/` _(vendor)_ | `lib/readability.js:24` → `* 1. Retrieve source from https://unpkg.com/browse/@mozilla/readability@0.4.4/` |
| 4 | `https://unpkg.com/defuddle@0.19.2/dist/index.full.js` _(vendor)_ | `lib/defuddle.full.js:1` → `// Source: https://unpkg.com/defuddle@0.19.2/dist/index.full.js` |

</details>

## File changes

**Removed:** `lib/readability.d.ts` (1.6 KB), `lib/readability.js` (31.8 KB)

<details><summary>Changed (65)</summary>

| file | before | after | Δ bytes |
|---|---:|---:|---:|
| `app.js` | 3.2 MB | 3.6 MB | +439815 |
| `app.css` | 586.1 KB | 668.7 KB | +84545 |
| `lib/defuddle.full.js` | 732.6 KB | 763.4 KB | +31508 |
| `starter.js` | 444.2 KB | 461.5 KB | +17630 |
| `i18n/ta.txt` | 215.7 KB | 231.0 KB | +15757 |
| `i18n/th.txt` | 181.4 KB | 195.2 KB | +14213 |
| `i18n/sa.txt` | 215.9 KB | 229.4 KB | +13857 |
| `i18n/ka.txt` | 206.0 KB | 218.8 KB | +13171 |
| `i18n/km.txt` | 204.4 KB | 217.0 KB | +12875 |
| `main.js` | 215.0 KB | 226.9 KB | +12153 |
| `i18n/ne.txt` | 209.3 KB | 220.8 KB | +11837 |
| `i18n/bn.txt` | 192.5 KB | 203.7 KB | +11499 |
| `i18n/el.txt` | 161.0 KB | 171.5 KB | +10791 |
| `i18n/si.txt` | 200.0 KB | 210.4 KB | +10568 |
| `i18n/ru.txt` | 150.4 KB | 159.1 KB | +8989 |
| `i18n/uk.txt` | 144.0 KB | 152.8 KB | +8983 |
| `i18n/bg.txt` | 157.0 KB | 165.6 KB | +8853 |
| `i18n/be.txt` | 145.3 KB | 153.9 KB | +8736 |
| `i18n/sr.txt` | 140.6 KB | 149.1 KB | +8647 |
| `i18n/fa.txt` | 132.4 KB | 140.0 KB | +7758 |
| `i18n/am.txt` | 127.8 KB | 135.3 KB | +7747 |
| `i18n/ar.txt` | 118.8 KB | 125.9 KB | +7335 |
| `i18n.js` | 132.8 KB | 140.0 KB | +7322 |
| `i18n/he.txt` | 105.4 KB | 111.8 KB | +6563 |
| `i18n/ja.txt` | 113.3 KB | 119.4 KB | +6220 |
| `i18n/mapping.txt` | 97.5 KB | 103.5 KB | +6203 |
| `i18n/cs.txt` | 87.0 KB | 92.9 KB | +6119 |
| `i18n/de.txt` | 90.8 KB | 96.5 KB | +5817 |
| `i18n/fr.txt` | 95.2 KB | 100.9 KB | +5781 |
| `help.js` | 392.0 KB | 397.6 KB | +5724 |
| `i18n/ga.txt` | 89.8 KB | 95.3 KB | +5636 |
| `i18n/hu.txt` | 96.4 KB | 101.9 KB | +5606 |
| `i18n/sk.txt` | 89.5 KB | 95.0 KB | +5591 |
| `i18n/uz.txt` | 88.6 KB | 94.0 KB | +5501 |
| `i18n/ko.txt` | 96.3 KB | 101.7 KB | +5492 |
| `i18n/ro.txt` | 93.1 KB | 98.5 KB | +5492 |
| `i18n/vi.txt` | 103.4 KB | 108.7 KB | +5425 |
| `i18n/it.txt` | 85.2 KB | 90.5 KB | +5352 |
| `i18n/fi.txt` | 82.7 KB | 87.9 KB | +5328 |
| `i18n/es.txt` | 88.6 KB | 93.7 KB | +5309 |
| `i18n/ca.txt` | 90.2 KB | 95.4 KB | +5292 |
| `i18n/lv.txt` | 86.8 KB | 92.0 KB | +5275 |
| `i18n/sq.txt` | 91.8 KB | 97.0 KB | +5244 |
| `i18n/pt.txt` | 86.2 KB | 91.3 KB | +5237 |
| `i18n/kab.txt` | 85.2 KB | 90.1 KB | +5093 |
| `i18n/nl.txt` | 84.0 KB | 89.0 KB | +5087 |
| `i18n/sv.txt` | 80.3 KB | 85.2 KB | +5087 |
| `quicklook.css` | 103.3 KB | 108.2 KB | +5035 |
| `i18n/pt-BR.txt` | 85.7 KB | 90.6 KB | +5031 |
| `quicklook.js` | 620.1 KB | 624.9 KB | +4996 |
| `i18n/gl.txt` | 87.3 KB | 92.1 KB | +4924 |
| `i18n/tr.txt` | 86.4 KB | 91.2 KB | +4894 |
| `i18n/id.txt` | 78.9 KB | 83.5 KB | +4675 |
| `i18n/no.txt` | 76.7 KB | 81.3 KB | +4649 |
| `i18n/ms.txt` | 80.6 KB | 85.1 KB | +4597 |
| `i18n/da.txt` | 76.7 KB | 81.1 KB | +4535 |
| `i18n/zh-TW.txt` | 70.2 KB | 74.5 KB | +4377 |
| `i18n/zh.txt` | 71.1 KB | 75.3 KB | +4227 |
| `worker.js` | 193.2 KB | 195.4 KB | +2219 |
| `i18n/pl.txt` | 86.1 KB | 87.1 KB | +1009 |
| `enhance.js` | 12.4 KB | 12.6 KB | +190 |
| `i18n/en-GB.txt` | 7.4 KB | 7.6 KB | +147 |
| `lib/codemirror/markdown.js` | 44.3 KB | 44.4 KB | +131 |
| `sim.js` | 17.4 KB | 17.4 KB | -7 |
| `package.json` | 0.3 KB | 0.3 KB | +0 |

</details>

## Method & caveats

- Inputs are the vendor's own public release artifacts, downloaded unmodified. No DRM, encryption, licensing or anti-tamper mechanism is touched.
- JavaScript is beautified with js-beautify; line numbers refer to that output so anyone can reproduce them (`shadow-log fetch` + open `.cache/<app>/<ver>/pretty/<file>`).
- Findings come from static string/pattern extraction. A new string proves the code shipped, not that the feature is turned on, reachable, or will launch.
- "Unreferenced" UI strings: no first-party code token matches the key name. Keys built dynamically can show up as false positives.
- Third-party library code is marked _(vendor)_ and down-weighted.
- "Official notes" lines compare each finding against the vendor's published release notes with a plain-text search. "Not found" means the search terms did not appear, not that the vendor hid anything.
- Snippets are short excerpts for verification (commentary/reporting), not redistributions of the code.
