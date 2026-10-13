# Alias Management

Aliases are the core EasyAlias shortcut type. They turn a short name into a platform-specific terminal command.

## Alias Actions

| Action | macOS | Windows | Linux |
| --- | --- | --- | --- |
| Go to Folder | `cd "<path>"` | `cd /d "<path>"` | `cd "<path>"` |
| Open | `open "<path>"` | `start "" "<path>"` | `xdg-open "<path>"` |
| Run | `"<path>"` | `call "<path>" %*` | `"<path>"` |
| Gradle Build | `cd "<path>" && ./gradlew build` | `cd /d "<path>" && call gradlew.bat build` | `cd "<path>" && ./gradlew build` |
| Maven Build | `cd "<path>" && mvn clean package` | `cd /d "<path>" && call mvn clean package` | `cd "<path>" && mvn clean package` |
| Custom Command | free-form shell command | free-form cmd command | free-form shell command |

## Search and Filters

The alias list supports:

- search by alias name
- search by generated command
- favorites filter
- Git filter
- Docker filter
- Navigation filter
- Build filter

Search and filters combine, so you can narrow large alias lists quickly.

## Favorites

Use the star to mark aliases as favorites. Favorites are shown before regular aliases, and both groups are sorted alphabetically.

## Suggestions

The built-in suggestion catalog includes common shell, Git, Docker, Gradle Wrapper, Maven Wrapper, networking, and folder commands. Suggestions are paginated and can be saved with one click.

Examples include:

```text
gs
gaa
gcm
dcu
dcd
gw
mvnw
ll
ports
downloads
```

## Import Existing Aliases

EasyAlias can import existing safe aliases or command files:

- macOS direct: safe single-line aliases from `.zshrc`, `.bash_profile`, and `.bashrc`
- Mac App Store: safe single-line aliases from supported files in the selected Home folder
- Linux: safe single-line aliases from the detected shell startup file
- Windows: simple `.cmd` and `.bat` command files from user-owned PATH folders

Complex, repeated, multiline, malformed, or location-dependent definitions are skipped instead of guessed.

## Generated Files

EasyAlias owns its generated files:

- macOS: `~/.easyalias/aliases.zsh`
- Linux: `~/.easyalias/aliases.sh`
- Windows: `~\.easyalias\bin\*.cmd`

This keeps your shell startup files or PATH setup small and predictable.

## Trash

Deleting an alias moves it to Trash for 30 days. You can restore it, delete it forever, or empty Trash.
