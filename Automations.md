# Automations

Automations are repeatable, multi-step terminal workflows. They are available in the direct macOS, Windows, and Linux editions, and in the TUI. The sandboxed Mac App Store edition does not include automations.

## Automation Structure

An automation has:

- a name
- a working directory
- optional favorite state
- optional group label
- ordered steps

Step types:

- **Command:** runs a shell command.
- **Wait:** pauses for 1 second to 24 hours.

Command steps can wait for completion or start in the background before the next step begins.

## Shared Shell Session

All command steps in one run share one shell session. This means a `cd` or exported variable in one step is still active in later steps.

If the working directory field points to a file, EasyAlias runs the automation from that file's containing folder.

## Running an Automation

Running an automation opens a progress view with:

- each step's status
- captured output
- failure state
- Stop button

If a foreground command exits with a non-zero status, the run stops and later steps are skipped. Background processes that already started may keep running on their own.

## Organization

Automations support:

- favorites
- free-text groups
- group autocomplete
- search by name, path, command text, or group
- filters for Favorites, Background, Git, Docker, Build, and groups
- Group view

## Storage

Automations are stored separately from aliases:

```text
~/.easyalias/automations.json
~/.easyalias/automations-trash.json
```

They support the same 30-day Trash pattern and selective JSON backup workflow as aliases.

## Limits

Current limits:

- up to 200 automations
- up to 100 steps per automation
- command text up to 16 KB
- captured output truncated at 20,000 characters
- wait steps from 1 second to 24 hours
