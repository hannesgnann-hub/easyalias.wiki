# Frequently Asked Questions

## What is EasyAlias?

EasyAlias is a local desktop app and TUI for managing terminal aliases and repeatable terminal workflows.

It stores structured data under `~/.easyalias` and generates the platform-specific files your terminal needs.

## Which platforms are supported?

EasyAlias supports macOS, Windows, and Linux.

- macOS direct edition: aliases, automations, global shortcuts, timed automations, menu bar, start-at-login.
- Mac App Store edition: sandboxed alias management only.
- Windows: aliases as `.cmd` files, automations, global shortcuts, timed automations through Task Scheduler, system tray.
- Linux: bash/zsh aliases, automations, global shortcuts, timed automations through systemd user timers, system tray.

## Why not just edit `.zshrc`, `.bashrc`, or PATH manually?

You can. EasyAlias is for people who want a cleaner UI, safer import, generated platform files, backups, Trash, and repeatable automation workflows without hand-editing startup files every time.

## Does EasyAlias upload my aliases?

No. EasyAlias is focused on local files and local workflows. Backups are normal JSON files you choose to export.

## What files does EasyAlias manage?

Common files include:

```text
~/.easyalias/config.json
~/.easyalias/trash.json
~/.easyalias/automations.json
~/.easyalias/automations-trash.json
~/.easyalias/timed-automations.json
~/.easyalias/settings.json
~/.easyalias/sun-location.json
```

macOS generates `~/.easyalias/aliases.zsh`, Linux generates `~/.easyalias/aliases.sh`, and Windows generates `.cmd` files under `~\.easyalias\bin`.

## Can EasyAlias import my existing aliases?

Yes. The direct editions scan conservatively and never execute shell files during detection.

- macOS scans safe single-line aliases in `.zshrc`, `.bash_profile`, and `.bashrc`.
- Linux scans safe single-line aliases in the detected `.bashrc` or `.zshrc`.
- Windows scans simple `.cmd` and `.bat` files in user-owned PATH folders.

Complex, multiline, repeated, malformed, or location-dependent definitions are skipped instead of guessed.

## Does EasyAlias work when the window is closed?

The direct desktop editions hide to the menu bar or system tray when the window is closed. This keeps the app process available for global shortcuts.

Timed automations are registered with the operating system scheduler and can run while EasyAlias itself is closed, subject to the operating system's login/session rules.

## Can I share aliases and automations?

Yes. You can export selected aliases or automations as JSON backups. Compatible Marketplace packages can also contain aliases and automations.

Marketplace: https://market.easyalias.org

## Can I use the TUI without the desktop app?

Yes. The TUI is standalone. It uses the same `~/.easyalias` data files, so you can use it by itself or alongside the desktop app.

## Is EasyAlias open source?

Yes.

GitHub: https://github.com/hannesgnann-hub/easyalias
