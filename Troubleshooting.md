# Troubleshooting

This page lists common EasyAlias problems and first checks.

## My Alias Does Not Work

Open a new terminal first. Existing terminal sessions may not have loaded the updated shell file or PATH.

On macOS:

```zsh
source ~/.zshrc
```

On Linux:

```bash
source ~/.bashrc
```

or:

```zsh
source ~/.zshrc
```

On Windows, open a new `cmd.exe` window and check:

```cmd
where myalias
```

## Check Generated Files

macOS:

```zsh
cat ~/.easyalias/aliases.zsh
```

Linux:

```bash
cat ~/.easyalias/aliases.sh
```

Windows:

```cmd
dir "%USERPROFILE%\.easyalias\bin"
type "%USERPROFILE%\.easyalias\bin\myalias.cmd"
```

## Shell Integration Is Missing

macOS direct edition connects `~/.easyalias/aliases.zsh` to `.zshrc`, `.bash_profile`, and `.bashrc`.

Linux connects `~/.easyalias/aliases.sh` to the detected startup file (`~/.bashrc` or `~/.zshrc`).

Windows adds `%USERPROFILE%\.easyalias\bin` to the user PATH.

## PowerShell Folder Jump Does Not Stay

Windows aliases are `.cmd` files. They work naturally in `cmd.exe`. You can call them from PowerShell, but a folder-changing command changes the child `cmd.exe` process, not the parent PowerShell location.

Use `cmd.exe` for folder-jump aliases.

## Automation Fails

Check the run output. Common causes:

- command is not installed
- wrong working directory
- missing permissions
- missing environment variables
- platform-specific command syntax
- a foreground step exits with a non-zero status, which stops later steps

Commands in one automation run share one shell session, so `cd` and exported variables carry forward to later steps.

## Global Shortcut Does Not Work

Global shortcuts only work while the desktop app is running.

Check whether the shortcut is already used by:

- the operating system
- another app
- another EasyAlias automation

Try recording another shortcut. EasyAlias attempts OS registration before saving; rejected combinations are not stored.

## Timed Automation Does Not Run

Check that the schedule is enabled and the machine is logged in. Native schedulers have session rules:

- macOS uses `launchd` agents and runs while you are logged in and the Mac is awake.
- Linux uses systemd user timers; enable lingering with `loginctl enable-linger $USER` if you need runs without an active login session.
- Windows uses Task Scheduler.

For sunrise/sunset schedules, verify the selected region and weekday selection.

## Still Having Problems?

Open an issue:

https://github.com/hannesgnann-hub/easyalias/issues

Please include:

- operating system
- EasyAlias version or source folder
- GUI or TUI
- shell or terminal
- expected behavior
- actual behavior
- relevant output or screenshots

Do not include passwords, API keys, tokens, or other secrets.
