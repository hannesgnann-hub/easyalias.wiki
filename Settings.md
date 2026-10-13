# Settings

The Settings view is opened with the gear icon in the desktop app. Settings are stored in:

```text
~/.easyalias/settings.json
```

The TUI has its own terminal display settings in:

```text
~/.easyalias/tui-settings.json
```

## Appearance

Available desktop appearance modes:

- Light
- Dark
- System

System follows the operating system appearance. The setting is mirrored to local storage so the theme can apply before the backend responds.

## Automation Shortcuts

This controls what happens when a global shortcut triggers an automation:

- **Show run window:** bring EasyAlias forward and show live output.
- **Run in background:** run without opening the run window. Failures still surface the window.

## Alias Suggestions

Alias suggestions can be enabled or disabled. When disabled, the suggestions section is hidden.

## Start at Login

The direct desktop editions can start hidden when you sign in:

- macOS registers a launch agent for the app.
- Linux writes an autostart entry.
- Windows registers a run entry.

The app starts with its hidden/autostart flag so the tray or menu-bar process is available without showing the main window.

## Menu Bar and System Tray

Closing the main window hides it instead of quitting. EasyAlias keeps running so global shortcuts and app-side behavior remain available.

Use the tray/menu-bar menu to:

- show EasyAlias
- quit EasyAlias

Timed automations are registered with the operating system scheduler, so they can run even while the EasyAlias window is closed.
