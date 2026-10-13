# GUI and TUI

EasyAlias has two interfaces:

- **GUI:** the Tauri desktop app for visual alias and automation management.
- **TUI:** a standalone terminal UI for users who want to manage the same data without leaving the shell.

Both interfaces work with the same local data under `~/.easyalias`.

## GUI

The desktop app is the full windowed experience. It supports:

- alias creation, editing, search, filters, suggestions, backups, and Trash
- automation editing and live run output
- global keyboard shortcuts for automations
- timed automations through the native OS scheduler
- settings for appearance, shortcuts, suggestions, and start-at-login
- menu-bar or system-tray behavior after the window closes
- a built-in tutorial

The sandboxed Mac App Store edition includes the alias-management screens but intentionally omits automations, timed automations, global shortcuts, tray/menu-bar controls, and start-at-login.

## TUI

The TUI is available for macOS, Linux, and Windows. It supports the terminal-friendly parts of EasyAlias:

- aliases with favorites, search, filters, suggestions, import, backups, and Trash
- automations with command and wait steps
- group labels, group view, and automation filters
- live automation run output and Stop
- fixed-time, sunrise, and sunset schedules using the platform scheduler
- TUI-only settings for terminal theme and suggestions
- built-in help with `?`

The TUI does not include global hotkeys, tray/menu-bar controls, or autostart. If a global hotkey was set in the desktop app, the TUI preserves it when editing that automation.

## Common Keys

| Area | Keys |
| --- | --- |
| Everywhere | `1` `2` `3` or Tab to switch tabs, `?` for help, `q` to quit |
| Aliases | `n` new, Enter edit, Space favorite, `d` trash, `/` search, `f` filter, `s` suggestions, `i` import, `b`/`B` backup export/import, `t` trash |
| Automations | `n` new, `e` edit, Enter run, `o` last run, Space favorite, `g` group, `c` schedule, `d` trash |
| Automation editor | Ctrl+N add command, Ctrl+P add wait, Ctrl+T toggle wait/background, Ctrl+S save |
| Run view | `s` stop, arrow keys choose step, PgUp/PgDn scroll, `r` run again, Esc hide |

## Shared Data

The GUI and TUI share:

- alias config and generated platform files
- `automations.json`
- `timed-automations.json`
- alias and automation Trash files
- `sun-location.json`

The TUI stores its own terminal display preferences in `tui-settings.json`.
