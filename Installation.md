# Installation

EasyAlias supports **macOS, Windows, and Linux**. The desktop app is built with Tauri. The optional TUI is a standalone Rust terminal program that uses the same `~/.easyalias` data as the desktop app.

## macOS

### Mac App Store

Install the sandboxed edition from the Mac App Store:

https://apps.apple.com/de/app/easyalias/id6794944241?mt=12

This edition is sandboxed. It manages aliases after you explicitly select your Home folder, but it does not include automations, schedules, global shortcuts, menu-bar startup behavior, or start-at-login.

### Homebrew Cask

Install the direct desktop edition with Homebrew:

```zsh
brew tap hannesgnann-hub/tap
brew trust hannesgnann-hub/tap
brew install --cask easyalias
```

The direct macOS edition includes aliases, automations, global shortcuts, timed automations through `launchd`, menu-bar behavior, and start-at-login.

## Linux

The current Homebrew formula supports ARM64 Linux systems:

```bash
brew tap hannesgnann-hub/tap
brew trust hannesgnann-hub/tap
brew install easyalias
```

Then start EasyAlias with:

```bash
easyalias
```

Linux builds can also produce `.deb`, `.rpm`, and `.AppImage` packages from `linux_src`.

## Windows

Windows builds are produced from `windows_src` as an NSIS installer. The same installer can be hosted and submitted through the Microsoft Partner Center EXE/MSI app workflow. Use `/S` when a silent NSIS install argument is required.

## TUI

Each platform has a TUI source folder:

```text
mac_tui/
linux_tui/
windows_tui/
```

Install from the matching folder with Rust:

```bash
cargo install --path .
easyalias-tui
```

The TUI shares aliases, automations, schedules, backups, and Trash with the desktop app. It does not provide global hotkeys, tray/menu-bar controls, or autostart.

## Development Builds

For a desktop app build, install Node.js, npm, Rust, and the platform-specific Tauri prerequisites. Then run the matching source project:

```bash
cd mac_src
npm install
npm run tauri dev
```

Use `linux_src` on Linux and `windows_src` on Windows. `npm run dev` starts only the browser preview; `npm run tauri dev` starts the real desktop app and writes real files under `~/.easyalias`.
