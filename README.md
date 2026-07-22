# Captains log todo

Captains log todo is a macOS menu bar todo list app built with Tauri 2, React, TypeScript, and Rust.

[![Download for macOS](https://img.shields.io/badge/Download%20for%20macOS-.dmg-blue?style=for-the-badge&logo=apple)](https://github.com/geirfreysson/captains-log/releases/latest)

> The download is an **unsigned** build, so the first time you open it macOS will
> warn you. Right-click the app → **Open** → **Open** to run it anyway.

## Features

- Menu bar / tray popup for quick access
- Separate settings window
- Todo creation, completion, renaming, snoozing, deleting, and search
- Optional due dates and age-based coloring for open tasks
- Local JSON persistence in the app data directory

## Keyboard Shortcuts

- `Cmd+Shift+T` - toggle the main popup window
- `Cmd+F` - toggle search
- `Esc` - close search, or hide the window if search is not open
- `ArrowUp` / `ArrowDown` - move the selection through the visible task list
- `Enter` - edit the selected task
- `Space` - toggle completion for the selected task
- `Enter` in the task editor - save changes
- `Esc` in the task editor - cancel editing

## Development

```bash
npm install
npm run tauri dev
```

Other useful commands:

- `npm run dev` - frontend only
- `npm run build` - typecheck and build the frontend
- `cd src-tauri && cargo check` - Rust backend typecheck

## Releasing the macOS app

A downloadable native macOS app is built automatically by GitHub Actions
(`.github/workflows/release.yml`). To cut a release:

1. Bump the version in `package.json`, `src-tauri/Cargo.toml`, and
   `src-tauri/tauri.conf.json` so they match.
2. On GitHub, go to **Releases → Draft a new release**, create a tag (e.g.
   `v0.2.0`), and click **Publish release**.
3. The workflow builds a universal (Apple Silicon + Intel) `.dmg` and attaches
   it to that release as a downloadable asset.

### Signing & notarization

The build works with no setup, but produces an **unsigned** DMG (users open it
via right-click → Open). To ship a signed + Apple-notarized DMG, add the
following repository secrets (**Settings → Secrets and variables → Actions**).
These are the same Apple Developer credentials used by the `northfox` project —
copy the values across:

| Secret in this repo          | Same value as northfox's | What it is                                   |
| ---------------------------- | ------------------------ | -------------------------------------------- |
| `APPLE_CERTIFICATE`          | `CSC_LINK`               | base64 of the Developer ID Application `.p12` |
| `APPLE_CERTIFICATE_PASSWORD` | `CSC_KEY_PASSWORD`       | password for that `.p12`                     |
| `APPLE_SIGNING_IDENTITY`     | _(new)_                  | `Developer ID Application: NAME (TEAMID)`    |
| `APPLE_API_KEY`              | `APPLE_API_KEY_ID`       | App Store Connect API key id                 |
| `APPLE_API_ISSUER`           | `APPLE_API_ISSUER`       | App Store Connect issuer id                  |
| `APPLE_API_KEY_BASE64`       | `APPLE_API_KEY_BASE64`   | base64 of the `AuthKey_*.p8`                 |

`APPLE_SIGNING_IDENTITY` is the only new value: find it with
`security find-identity -p codesigning -v` on a machine that has the cert
installed (e.g. `Developer ID Application: Your Name (ABCDE12345)`).

## Local API

The app runs a local HTTP server on `http://127.0.0.1:9249` so other apps on the same machine can create and list todos.

### Create a todo

```bash
curl -X POST http://127.0.0.1:9249/todos \
  -H "Content-Type: application/json" \
  -d '{"label": "Review transcript", "description": "From meeting recording"}'
```

| Field         | Required | Description                  |
| ------------- | -------- | ---------------------------- |
| `label`       | yes      | The todo title               |
| `description` | no       | Longer details or notes      |

Returns `201` with the created todo as JSON.

### List todos

```bash
curl http://127.0.0.1:9249/todos
```

Returns `200` with all todos as a JSON array.

## Notes

- Data is stored locally in the OS app data directory.
- The settings panel is available from the tray menu.
- A local `pre-push` hook can enforce pushing only when authenticated to GitHub as `geirfreysson`.
