# Getting Started

This page walks through the first EasyAlias workflow.

## 1. Install and Open EasyAlias

Install EasyAlias for your platform, then open the desktop app or run the TUI:

```bash
easyalias-tui
```

The real desktop app and the TUI write data under `~/.easyalias`. The browser preview (`npm run dev`) stores test data only and cannot edit real shell files or run commands.

## 2. Connect Shell Integration

On first native startup, EasyAlias creates its own managed files and connects them to your terminal:

| Platform | Generated file | Integration |
| --- | --- | --- |
| macOS direct | `~/.easyalias/aliases.zsh` | sourced from `.zshrc`, `.bash_profile`, and `.bashrc` |
| macOS App Store | managed blocks in selected Home folder files | requires explicit Home folder access |
| Linux | `~/.easyalias/aliases.sh` | sourced from detected `.bashrc` or `.zshrc` |
| Windows | `~\.easyalias\bin\*.cmd` | `~\.easyalias\bin` added to user PATH |

Open a new terminal after first setup so your shell or PATH sees the changes.

## 3. Import Existing Aliases

On first start, EasyAlias may offer to import existing aliases or command files.

EasyAlias scans conservatively and does not execute shell files. Selected entries are backed up before source lines or files are changed.

You can skip the first prompt and use the import button later.

## 4. Create an Alias

Create a new alias by entering:

- a short name
- a path or custom command
- an action

Supported actions:

- Go to Folder
- Open
- Run
- Gradle Build
- Maven Build
- Custom Command

EasyAlias previews the generated command before saving.

## 5. Use the Alias

Open a new terminal, then run the alias name.

On macOS or Linux, reload an already open shell with:

```bash
source ~/.bashrc
```

or:

```zsh
source ~/.zshrc
```

On Windows, open a new `cmd.exe` and verify an alias with:

```cmd
where myalias
```

## 6. Try Suggestions

Open the Suggestions section to browse ready-made Git, Docker, build-tool, networking, and filesystem shortcuts. Suggestions whose names already exist are hidden.

## 7. Create an Automation

Use the play icon to open Automations. Create a workflow with command steps and wait steps, then run it. The direct desktop editions can also assign a global shortcut or schedule the automation.
