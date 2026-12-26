# GS ARMOURY Desktop App — Windows x64 build

This project wraps the latest approved GS ARMOURY HTML interface in Electron and redirects the existing branch storage calls to a local SQLite database.

## Included
- Latest Cash Memo automatic numbering and Cash Memo → Sales Book synchronization HTML.
- Existing GS ARMOURY Eagle emblem as the Windows application, installer, uninstaller and shortcut icon.
- SQLite database at the current Windows user's Electron application data folder (`%APPDATA%/GS ARMOURY/data/gs-armoury.sqlite`).
- Separate Hyderabad and Karachi records, using the existing branch-specific storage keys.
- NSIS installer configured to preserve application data when uninstalling/upgrading (the uninstaller does not delete the database).

## Build on Windows 10/11 x64
1. Install Node.js 22 LTS (x64) from the official Node.js website.
2. Extract this project folder to a writable location.
3. Open Command Prompt in this folder.
4. Run `npm install`.
5. Run `npm run dist:win`.
6. The installer will be created in `release/GS-ARMOURY-Setup-1.0.0-x64.exe`.

## Run during development
- `npm start`

## Database
The app uses Node's built-in `node:sqlite` API (available in the pinned Electron 35 runtime) and a small key/value table. Existing app data objects remain JSON-serialized per branch, so the existing interface and record schema are retained while storage is moved out of browser localStorage.

## Important release checks
Before client handover, test on a clean Windows 10 x64 machine:
- create/edit/delete records in both branches;
- restart and confirm data persists;
- Cash Memo number generation and Sales Book linking;
- installer, desktop shortcut, Start Menu shortcut, uninstall/reinstall;
- backup/restore and report export/printing.

The current HTML's backup/restore workflow and end-to-end accounting/inventory posting must be reviewed separately before treating those functions as complete. This build does not claim that Cash Memo automatically updates every ledger/module.


## Version 1.1.0 updates
- Keeps the existing SQLite app_storage/app_meta schema and existing per-user database path. No database migration is performed.
- Adds monthly DSP Sales Report and Monthly Stock Statement exports based on the supplied workbook layouts; report values are read from the active branch existing records.
- Adds Electron native print dialog integration through the isolated preload bridge.
- The supplied template workbooks are retained under `templates/` as reference files; sample template rows are not imported.


## Corrected final-testing release — 25 Dec 2026
- Electron's actual startup file is `app/index.html`. This file has now been replaced with the complete approved `GS-ARMOURY-FINAL-TESTING-v1.9.6.html`.
- The standalone HTML copy is included at the project root for browser testing.
- `window.gsStorage` uses the SQLite-backed preload bridge in the installed desktop app. A localStorage fallback is included only for direct browser testing when the Electron bridge is absent.
- `window.gsPrinter` uses the Electron native print bridge in the installed desktop app, with a browser print fallback for direct HTML testing.
- Source package version: `1.3.1`. Expected Windows installer: `release/GS-ARMOURY-Setup-1.3.1-x64.exe`.
- No database reset or schema migration is included. Existing user data location is unchanged.

### Build
Extract this ZIP, open a terminal in the `GS-ARMOURY-Desktop-App` folder, and run:
`npm install`
`npm run dist:win`

Important: build from this newly extracted folder, not from an older extracted source folder. If an old installer is already open or copied elsewhere, remove/rename that old installer before building to avoid selecting it by mistake.


Print correction: packaged Electron `app/index.html` now calls the native `gsPrinter` preload bridge; direct browser testing uses the iframe fallback. This is source package v1.3.1.


## Source v1.4.0 — Form stability and Purchase Book simplification
- Forms have no automatic timeout and remain open until explicit user action.
- Backdrop clicks and Escape no longer close forms.
- Cancel/Close asks confirmation if values changed; Save closes without discard prompt.
- Purchase Book's duplicated top-level Model, Bore and Made fields are hidden; enter these once per item row in Category-wise Items & Weapon Numbers.
- Modal text inputs retain text selection and pointer interaction.
- SQLite storage implementation and existing data are unchanged; no reset or migration.
