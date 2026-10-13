# Automation Examples

These examples show the kind of workflows EasyAlias automations are designed for. Adjust commands for your platform and project.

## Start a Development Stack

Working directory:

```text
~/Projects/my-app
```

Steps:

1. Command: `docker compose up -d`
2. Wait: `5` seconds
3. Command: `npm run dev`

Set the last command to background behavior if you want the workflow to continue after the dev server starts.

## Build and Test

Working directory:

```text
~/Projects/my-service
```

Steps:

1. Command: `git status --short`
2. Command: `./gradlew test`
3. Command: `./gradlew build`

If tests fail, EasyAlias stops before the build step.

## Morning Routine

Steps:

1. Command: `git pull`
2. Command: `docker compose up -d`
3. Wait: `10` seconds
4. Command: `npm run dev`

Schedule it for weekdays at a fixed time.

## Sunset Backup

Steps:

1. Command: `mkdir -p ~/Backups/project`
2. Command: `rsync -a ~/Projects/my-app/ ~/Backups/project/my-app/`

Schedule it for Sunset in your region.

## Shared Session Example

Because all command steps share one shell session, this works:

1. Command: `cd frontend`
2. Command: `npm install`
3. Command: `npm run build`

The second and third commands run inside `frontend`.

## Windows Example

Windows automations use `cmd.exe` syntax:

1. Command: `cd /d "%USERPROFILE%\Projects\my-app"`
2. Command: `npm install`
3. Command: `npm run build`

Folder-changing aliases are most reliable in `cmd.exe`; PowerShell can launch `.cmd` files, but the child process cannot change the parent PowerShell location.
