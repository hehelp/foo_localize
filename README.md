**English** · [中文](README_zh.md)

# Dynamic Multilingual Engine (foo_localize)

It employs a non-destructive localization approach, requiring no modifications to the original official executables or DLL files. By loading external plain-text JSON language packs, it dynamically intercepts and replaces interface text at runtime. Simplified Chinese is built in; for any other language, download a shared language pack or write your own JSON dictionary.

It offers deep compatibility with standard Win32 controls, JScript-based panels, and modern WebView2-based front-end UIs.

Chinese display name **动态多语引擎**.

Component version: `1.8.0`.

This repository hosts **release notes** and open language-pack JSON. The component source is not published. Get the installer from the repo **[Releases](https://github.com/hehelp/foo_localize/releases)** page.

## Updates

### 1.8.0 (2026-12-28)

- The language pack manager is now a multi-column tree (source, place, translation) that shows the total and untranslated counts. Harvested strings have their own window.
- Place translations: the same source text can have different translations in menus, buttons, labels, window titles and so on, and can be limited to one component. The Place column shows where each text has appeared.
- Number placeholders: write `{d}` for a whole number and `{f}` for a decimal, and one entry translates a whole family of texts, such as `Back by {d} seconds`. The context menu converts existing entries.
- Regex entries (advanced): regular expressions for texts that placeholders cannot describe.
- Only Simplified Chinese and the English template are built in now. Packs you already have are kept, but upgrades no longer add entries to the other languages.
- Create, rename and save copies of language packs, or merge entries from another pack without changing existing translations.
- **Contribute a translation** is now **Share a language pack**: choose any JSON file and give it a name and a description.
- The download window lists all languages by default. Select a pack to preview and search it. Ratings and reviews were removed.
- The plugin's own UI languages are now JSON files in `foo-lang/ui/`, so you can add your own. Translation packs moved to `foo-lang/translate/`; existing files are moved automatically on startup.
- Harvesting skips playback status lines, default control names and plain numbers. Old records can be cleaned up with one click.
- Windows: fixed text in edit boxes at the top of a dialog being translated as menu text.
- Windows: fixed double-clicking a source or place always editing the translation in the first row.

### 1.7.1 (2026-10-07)

- On startup, the component checks for updates and anonymously reports the plugin UI language and the current translation target language.
- Fixed a crash when enabling **Zero Bus Service** if the Zero Bus server is not installed or not running.

### 1.7.0 (2026-10-01)

- Windows / macOS: **View → Dynamic Multilingual Engine** adds **Download language packs** and **Contribute a translation**.
- The download window lists community packs for the selected language (contributor, upload time, entry count, size, and score) and shows reviews. Download a pack, or download it and switch to it immediately.
- One language can have many packs. Editing a downloaded cloud pack saves a local modified copy and leaves the original file unchanged.
- Review packs you have downloaded. After a reinstall, an email verification code can recover your upload history.
- Column widths in the download, upload, and review windows are remembered. The download window has a Refresh button.
- Cloud service: https://foo-lang.klyrics.cn

### 1.6.1 (2026-09-27)

- Windows: Preferences tree nodes of other components (such as foo_zero_bus's "Zero Bus") no longer show a whole translated window title (such as "偏好页：Zero Bus") instead of their own name. Translations that use a full-width colon are handled too.
- macOS: The **Dynamic Multilingual Engine** preferences page now fits its content instead of filling the whole screen.
- Simplified Chinese: Unified the Zero Bus / JSplitter preferences window titles.

### 1.6 (2026-09-17)

- Windows / macOS: Online translation progress dialog now remembers and restores its window position, with compact UI layout and spacing (dialog width reduced to 3/4) and updated prompt text.
- Windows / macOS: Language pack management context menu clarified to "Online translate all sources..." and "Online translate all untranslated sources...".
- Windows / macOS: Preferences advanced rule editing dialog now dynamically measures label lengths to adaptively adjust control bounds, eliminating truncation for localized strings (e.g. Class, Control ID, Menu ID, Translation).
- Windows: Fixed an issue where third-party context submenus (e.g., image-right plugin) failed to appear when dynamic translation was enabled due to Win32 menu handle and state handling.
- Windows: Added ARM64EC CMake configuration and build support for broader architecture coverage.
- Updated and synchronized language pack dictionaries.

### 1.5.4 (2026-09-15)

- Windows / macOS: Translation service provided via Zero Bus; service name: plugin.localize (requires [foo_zero_bus](https://github.com/hehelp/foo_zero_bus)). New **Zero Bus** preferences page.
- Windows: lyric overlay windows (desktop / floating / taskbar) are no longer translated, so menu text such as Preferences is not drawn into lyrics.



### 1.5.3 (2026-09-13)

- Fixed a false positive in the word lookup function: "Klyrics" no longer incorrectly matches "Klyrics\nProduct version ..."



### 1.5.2 (2026-09-13)

- Windows: COM `Enable`/`Disable` only control hook replacement (optional `hwnd`). They no longer change the user's **Enable Multi-Lang Engine** checkbox.
- Windows: `EnableTranslation`/`DisableTranslation` only control `Translate()` lookup. The dictionary works even when the plugin switch is off.
- Windows: `IsPluginEnabled()` reads the user checkbox. `Skip()` no longer blocks `Translate()`.



### 1.5.1 (2026-09-13)

- Windows: JSplitter / Spider Monkey Panel can create `FooLocalize.Engine` (type information is provided; `GetTypeInfo` no longer fails).
- Windows: The JS sample works on both JScript Panel 3 and JSplitter. Call COM members as methods, e.g. `engine.IsEnabled()`, `engine.Translate("Play")`.
- Windows: A JS panel’s `SetPanelType` no longer leaks onto other windows, which caused ghosted radio-button labels on already-localized dialogs such as JSplitter Configuration.



### 1.5.0 (2026-09-13)

- Language packs now support more precise matching: matching conditions can be attached, allowing the same source text to be linked to different translations depending on the context.
- Windows: Supports translating text within WebView2 pages (exact match; disabled by default), including `placeholder`, `title`, `alt`, and button `value` attributes.
- Upon upgrading, new entries from the built-in language packs are merged into existing `foo-lang` files without overwriting user-modified translations.



### 1.4.1 (2026-09-06)

- Language-pack window: right-click to copy the source or the translation separately
- About 99 new Simplified Chinese entries (column headers, Klyrics, visualizations, Cover Art Archive, and more), synced to Traditional Chinese / Japanese / Russian / Spanish / German / French



### 1.4.0 (2026-09-06)

- Online translation: in the language-pack window, use an online engine to translate source strings automatically
- Windows / macOS: choose an online translation engine (Google / Baidu) and enter AppID / secret in Preferences
- macOS: language-pack window now matches Windows (preview, merge, edit, online translate)



### 1.3.0 (2026-09-05)

- Standalone language-pack window: preview a pack, merge into a target language, and edit translations in the list
- Windows: new **Translate DUI main menu** switch (on by default; also requires **Translate menus**); paint uses bar titles and the BeginPaint window so Preferences no longer stacks English under Chinese
- Windows: playlist translation applies only to the main window, so plugin dialogs such as YouTube **Find in page** no longer ghost
- Simplified Chinese pack: Playing / Artist/album / Title / track artist / Track no
- Pack manager, DUI switch, and content-scope rules are Windows-only; macOS matches 1.2.2



### 1.2.2 (2026-09-04)

- Windows x64: fix 1.2.1 rejecting nearly all UI text pointers, which left runtime strings and the Default UI menu bar untranslated



### 1.2.1 (2026-09-04)

- Windows: fix a crash when other components open the system file dialog (`SetWindowTextW` received `(LPWSTR)-1`)



### 1.2.0 (2026-09-04)

- Windows: optional static-resource translation (string tables and dialog templates)
- Windows: JScript Panel / Spider Monkey Panel can call `new ActiveXObject("FooLocalize.Engine")` for owner-drawn text
- Windows: Default UI menu bar is translated on startup, without a window jump
- Static resources and COM are Windows-only; macOS matches 1.1.0



### 1.1.0 (2026-09-03)

- Separate toggles for menus, dialogs, and playlist / library text
- Playlist and library column headers translate; lookups strip zero-width format characters and accept `%year%` / `%length%` wrappers
- Windows: menu items measure translated width; dialogs no longer paint English under Chinese; SysLink captions translate
- macOS: the Language list lives under **View → Dynamic Multilingual Engine**, matching Windows



### 1.0.0 (2026-09-02)

- First release: Windows 32 / 64-bit and macOS
- Main menus, context menus, Preferences, dialogs, and window titles follow the language pack
- **View → Dynamic Multilingual Engine → Language** switches packs live; Developer Mode writes missing strings to `harvest.txt`
- Built-in Simplified / Traditional Chinese, Japanese, Russian, Spanish, German, French, and an English template; first launch writes them to `foo-lang` (existing files are never overwritten)



## Screenshots



### Windows

![Components](screenshot/win/install.png)

![View menu](screenshot/win/menu-item.png)

![Preferences](screenshot/win/setting.png)

![Language pack manager](screenshot/win/manage.png)

![Download Language pack](screenshot/win/download_packs.png)

![Share a language pack](screenshot/win/upload_packs.png)

### macOS

![Components](screenshot/macOS/install.png)

![View menu](screenshot/macOS/view-item.png)

![Preferences](screenshot/macOS/setting.png)

![Language pack manager](screenshot/macOS/manage.png)

## Supported players


| Item          | Requirement                                                               |
| ------------- | ------------------------------------------------------------------------- |
| OS            | Windows 10 / 11; macOS 11+                                                |
| Player        | **foobar2000 2.0+** (32-bit or 64-bit)                                    |
| Not supported | foobar2000 1.x; Windows components cannot be loaded on Mac and vice versa |


32-bit and 64-bit are two different DLLs. Do not mix them.


| Player                    | Component file           | Install folder                                              |
| ------------------------- | ------------------------ | ----------------------------------------------------------- |
| foobar2000 2.x **32-bit** | `foo_localize.dll`       | `%APPDATA%\foobar2000-v2\user-components\foo_localize\`     |
| foobar2000 2.x **64-bit** | `foo_localize.dll`       | `%APPDATA%\foobar2000-v2\user-components-x64\foo_localize\` |
| foobar2000 **Mac**        | `foo_localize.component` | `~/Library/foobar2000-v2/user-components/`                  |


Language packs stay in the user profile, not the program folder:


| OS      | Language-pack folder                |
| ------- | ----------------------------------- |
| Windows | `%APPDATA%\foobar2000-v2\foo-lang\` |
| macOS   | `~/Library/foobar2000-v2/foo-lang/` |


It has two subfolders:

- `translate/`: translation packs, used for the foobar2000 UI
- `ui/`: the plugin's own UI languages. Simplified Chinese is built in; other languages such as `en-US.json` live here

Up to 1.7.1 packs were stored directly in `foo-lang`. They are moved to `translate/` on the first start after the upgrade.




## Install

1. Open **[Releases](https://github.com/hehelp/foo_localize/releases)** and download `foo_localize-1.8.0.fb2k-component` (official foobar package: one zip with 32-bit, 64-bit, and macOS; Install picks the matching binary).
2. In foobar: **File → Preferences → Components → Install**, then pick that file.
3. Or copy the matching DLL / `.component` into the folder above and **fully quit, then reopen** foobar2000.

On first launch the built-in packs are written to `foo-lang/translate/`. After an upgrade, new built-in entries are added to the existing files. **Entries you already have are not changed**, so your edits are kept.

A typical 64-bit Windows path:

```
C:\Users\<name>\AppData\Roaming\foobar2000-v2\user-components-x64\foo_localize\foo_localize.dll
C:\Users\<name>\AppData\Roaming\foobar2000-v2\foo-lang\translate\
```

foobar cannot overwrite the DLL while it is running. Quit first.

## Usage

- **Master switch**: Off after a fresh install. Enable it under **View → Dynamic Multilingual Engine → Enable**, or in Preferences.
- **Scopes**: separately enable menus, **Translate DUI main menu**, dialogs, and playlist / library text. Windows also has **Enable static resource translation** (gated by the master switch, on by default) and **Translate WebView page text** (off by default).
- **Switch language**: **View → Dynamic Multilingual Engine → Language**, or **File → Preferences → Display → Dynamic Multilingual Engine** and pick **Target language**. The pack chosen in the pack manager is only for editing and does not change the target language.
- **Developer Mode**: same **View → Dynamic Multilingual Engine** submenu.
- Developer Mode appends unmatched UI English to `foo-lang/harvest.txt`. In the pack manager, the **Harvest** window lets you translate these strings and add them to a pack.
- **Manage language packs**: edit translations, set place translations, replace numbers with placeholders, edit regex entries, translate online, create, rename or save copies of packs, and merge entries from another pack.
- **Download / Share a language pack**: in the same **View** submenu. You can preview every entry before downloading. Sharing asks for a nickname, a pack name and an optional description. The email address is optional, never shown, and only used to recover your uploads.

`en-US-template.json` has empty values, so selecting it shows the original English. Use it as a blank for a new pack.

Menus and dialogs refresh immediately after a switch. A few owner-drawn controls may need the window reopened.

## Language-pack rules

The English UI string is the key; the translation is the JSON value. An empty value leaves the original text on screen. Do not use an empty string to mean “hide”.


| Rule              | Meaning                                                                                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Exact match       | Look up the on-screen source text; ASCII case can fold, and a leading `•` / surrounding spaces / zero-width format characters are stripped first         |
| `@name`           | Pack name shown in the language menu, the pack manager and the share window; not substituted into the UI |
| Place translation | `scenes` gives the same source different translations by place or component |
| Numbers           | `{d}` is a whole number, `{f}` a whole or decimal number: `"Back by {d} seconds": "后退 {d} 秒"`; entries without placeholders win |
| Regex entry       | Advanced: `@regex` translates texts that placeholders cannot describe; all other entries win |
| Menu accelerators | Text after `\t` is the shortcut; translate only the visible part before `\t`                                                                             |
| Empty value       | Do not translate                                                                                                                                         |
| Do not translate  | Track titles, file names, playlist names, paths, URLs, `foobar2000`, `foo_*`, `ReFacets`, `UPnP`, `FFmpeg`, font names, Title Formatting, config scripts |
| First-run seed    | The full built-in pack is written if that file is absent from `foo-lang/translate/` |
| Upgrades          | Only missing entries are added, existing ones are kept; to restore a shipped pack, back it up, delete that file, and restart |
| Harvest           | Developer Mode → Manage language packs → Harvest → add to the pack |


`[dict/](dict/)` in this repo matches the built-in seeds. Writing guide: [Language pack guide](docs/lang-pack.en.md).

Shipped files:


| File                  | Display name       |
| --------------------- | ------------------ |
| `zh-CN.json`          | 简体中文               |
| `en-US-template.json` | English (template) |


The Windows **Columns UI** status-bar volume cell currently draws `-3.00 dB`, not the word `volume`. That path is deferred.

## Preferences

**File → Preferences → Display → Dynamic Multilingual Engine** (Chinese UI: **动态多语引擎**)

Enable the engine, the translation scopes (including the DUI main menu), Developer Mode, **Plugin language**, **Target language**, and the online engine / AppID / secret. **Manage packs** opens a window to edit entries. The View menu group follows the plugin language: **动态多语引擎** in Chinese, **Dynamic Multilingual Engine** in English.

## API for other components

C++ components: the header and a buildable sample live in `[sdk/](sdk/README.md)`. Copy `[sdk/foo_localize_api.h](sdk/foo_localize_api.h)` into your project and call `localize_api::tryGet`. Implement `localize_notify` and register it with `FB2K_SERVICE_FACTORY` to hear language changes. Full sample component: `[sdk/sample/](sdk/sample/README.md)`.

JScript Panel 3 (Windows only): paste `[sdk/foo_localize.js](sdk/foo_localize.js)` into a panel. Use `new ActiveXObject("FooLocalize.Engine")` and `gr.WriteText` (same as Klyrics). If the component is not installed, catch the error and keep English.

With [Zero Bus](https://github.com/hehelp/foo_zero_bus) installed, the component also registers `plugin.localize` (Windows and macOS). See [Zero Bus](docs/zero-bus.en.md).

See [Component API](docs/api.en.md). 中文：[docs/api.md](docs/api.md).