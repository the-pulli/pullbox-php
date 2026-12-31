# Changelog

All notable changes to `pullbox` will be documented in this file

## v3.0.1 - 2026-12-31

### Security

- Values that go into AppleScript as keywords, not as quoted text, are checked: property keys of `createRecordWith()` and `make()`, `$comparison` of `search()`, `$toType` of `convert()`, `$style` of the summarize methods, `$trigger` of `performSmartRule()`, `$type` of `make()`. Anything but letters, digits and single spaces throws `InvalidArgumentException`; such a value could add statements to the script.
- The icon of a dialog is one of `stop`, `note`, `caution`, `0`, `1`, `2`.

## v3.0.0 - 2026-04-16

### DEVONthink 4 compatibility

- **Fix `ocr()`**: DT4 rejects `ocr theRecord` — now resolves the record's path and calls `ocr file "…"` internally. External signature unchanged, but the source record is no longer OCR'd in place; a new OCR'd record is created alongside it.
- **BREAKING — `export()` and `exportWebsite()` return `?string` instead of `bool`**: DT4 (and DT3) return the exported POSIX path as text, not a boolean. The previous `bool` return was always `false` due to the broken `parseBool` check, so no working call sites should be affected.

## v2.2.0 - 2026-03-31

### What's New

- `DEVONthink::rename()` — rename a record by UUID
- `DEVONthink::setUnread()` — set unread state on a record
- `DEVONthink::markAsRead()` — convenience method to mark a record as read

## v2.1.0 - 2026-03-17

Add Laravel 13 support for `illuminate/collections`

## v2.0.2 - 2026-02-26

### Fix `createPdfDocumentFrom` creating bookmarks instead of PDFs

- Add `pagination` and `width` parameters to `createPdfDocumentFrom()`
- Defaults: `pagination false`, `width 1280`
- Without these params DEVONthink creates bookmarks instead of actual PDF documents

## v2.0.1 - 2026-01-24

### What's Changed

- Fix `playSystemSound` test to be marked as mac-only (requires macOS filesystem)
- Add PHP 8.5 to CI test matrix
- Add credits section to README

**Full Changelog**: https://github.com/the-pulli/pullbox-php/compare/v2.0.0...v2.0.1

## v2.0.0 - 2026-01-24

### What's Changed

#### New Features

- **DEVONthink class** — Complete rewrite with all 119 AppleScript commands organized into 17 categories: Record CRUD, Record Access, Record Content, Custom Meta Data, Search & Lookup, Import & Export, Web Capture & Download, Conversion, Text Content, OCR, Database Operations, Thumbnails, Versions, AI & Chat, Feeds, Sheets, UI Dialogs, Windows & Tabs, Progress Indicator, Workspaces, Smart Rules, Imprinting, and Misc Operations
- **AI & Chat methods** (DEVONthink 4) — `getChatCapabilitiesForEngine`, `getChatModelsForEngine`, `getChatResponseForMessage`, `downloadImageForPrompt`, `summarizeText`, `summarizeAnnotationsOf`, `summarizeContentsOf`, `summarizeMentionsOf`, `transcribe`
- **New enums** — `RecordType` (17 cases), `UpdateMode` (3 cases), `SummaryType` (4 cases)
- **Testing helpers** — `AppleScript::fake()`/`unfake()`/`lastScript()`/`lastCommand()` and `DEVONthink::fake()`/`unfake()`/`lastScript()` for unit testing without executing scripts

#### Bug Fixes

- **Heredoc brace interpolation** — Fixed PHP `{$var}` in heredocs consuming curly braces needed by AppleScript record literals in `createRecordWith`, `merge`, `summarizeAnnotationsOf`, `summarizeContentsOf`, `summarizeMentionsOf`

#### Internal

- Extracted `captureList()` helper to eliminate repeated AppleScript list-iteration boilerplate across 15+ methods
- Extracted shared `run()` method in `AppleScript` class (from v1.0.0 refactor)

#### Tests

- Added 162 new tests covering all DEVONthink commands, Dialog, Notification, Music, and System facades (206 total, 295 assertions)
- All facade tests use the `fake()` pattern — no macOS or DEVONthink required

#### Documentation

- Comprehensive DEVONthink section in README with usage examples and method tables
- AI & Chat section explicitly marked as DEVONthink 4 only
- New enums documented (RecordType, UpdateMode, SummaryType)
- UPGRADE.md updated with migration guide

## v1.0.0 - 2026-01-24

### v1.0.0 — Stable Release

First stable release of Pullbox. The API is now considered stable and follows semantic versioning.

#### Security: Shell Injection Fix

All facade classes (`Dialog`, `Notification`, `Music`, `System`, `DEVONthink`) now use `proc_open` with array-based commands instead of `system()` / backtick operators. Scripts are piped to `osascript` via stdin, completely eliminating shell injection risks.

#### New Features

- **`AppleScript::execute()`** — Safe fire-and-forget script execution via stdin
- **`AppleScript::executeAndCapture()`** — Safe script execution with output capture
- **`Notification::display()`** — Added `$subtitle` and `$soundName` parameters, completing the full `display notification` spec
- **`AppleScript::displayNotification()`** — Added `$subtitle` and `$soundName` parameters

#### Documentation

- Added `UPGRADE.md` with migration guides for v0.1.x → v0.2.0 and v0.2.0 → v1.0.0

#### Breaking Changes from v0.2.0

- Facade classes no longer use shell execution — if you relied on shell-level behavior (env var expansion in paths), pass fully resolved values instead
- `Notification::display()` and `AppleScript::displayNotification()` have new optional parameters (existing calls are compatible)

See [UPGRADE.md](UPGRADE.md) for the full migration guide.

## v0.2.0 - 2026-01-24

### What's Changed

#### Breaking Changes

- **`displayDialog`** — `default button` and `cancel button` are no longer automatically forced. The return value is now `button returned` (without text input) or `text returned` (with text input) for any non-cancel button press.

#### New Features

- **`displayDialog` options** — Full AppleScript `display dialog` support: `defaultButton`, `cancelButton` (by name or position), `answer` (pre-filled text), `hiddenAnswer` (password input), `icon` (stop/caution/note), `givingUpAfter` (auto-dismiss)
- **`AppleScript::escapeString()`** — Escapes backslashes and double quotes for safe AppleScript string interpolation, applied to all user-provided strings

#### Bug Fixes

- **`System::moveApp()`** — Fixed inverted `str_ends_with()` arguments that prevented `.app` extension detection from working correctly

#### CI & Tooling

- Replaced `ci.yml` with `run-tests.yml` (uses actions/checkout@v4, shivammathur/setup-php@v2)
- Added `fix-php-code-style.yml` — auto-fix with Pint on push
- Added `dependabot-auto-merge.yml` — auto-merge minor/patch PRs
- Added `update-changelog.yml` — auto-update CHANGELOG.md on release
- Added `dependabot.yml` — weekly checks for github-actions and composer

#### Tests

- Added tests for `AppleScript::applicationsFolder()`, `AppleScript::moveApp()`, `AppleScript::escapeString()`
- Added `PlaylistExportFormatTest` covering all inputs and enum values
- Added mac-group integration tests for `System` and `Notification`
- Expanded dialog tests covering all new options (41 tests, 65 assertions)

#### Documentation

- Comprehensive README rewrite with full API reference, usage examples, and method signatures for all classes and enums

## 0.1.0 - 2024-02-22

- Initial release
