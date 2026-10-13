# Global Hotkeys

Global hotkeys trigger automations from anywhere while the direct desktop app is running.

They are available in the direct macOS, Windows, and Linux desktop editions. They are not available in the sandboxed Mac App Store edition or the TUI.

## Assign a Hotkey

Use the keyboard icon on an automation card, then press a shortcut such as:

```text
Cmd+Shift+L
Ctrl+Shift+L
```

EasyAlias tries to register the shortcut with the operating system before saving it. If the shortcut is already taken by the OS, another app, or another EasyAlias automation, it is rejected and not stored.

## Behavior

Settings controls what happens when a hotkey fires:

- **Show run window:** bring EasyAlias forward and show live output.
- **Run in background:** run silently unless a failure needs attention.

## Storage and Backups

Hotkeys are stored on the automation record and travel with automation backups.

Marketplace packages do not import global shortcuts, because shortcuts are machine-specific and may conflict with a user's system.

## Important Notes

- The EasyAlias desktop process must be running.
- Closing the window hides EasyAlias to the menu bar or system tray instead of quitting.
- Use the tray/menu-bar Quit action or `Cmd+Q` on macOS when you actually want to exit.
