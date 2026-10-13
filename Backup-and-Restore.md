# Backup and Restore

EasyAlias has portable JSON backups for aliases and automations. Backups are selective: you choose which items to export and which items to restore.

## Alias Backups

Use the alias export button to create a versioned JSON backup such as:

```text
EasyAlias-backup-YYYY-MM-DD.json
```

The export dialog starts with all aliases selected, but you can choose any subset.

## Automation Backups

Automations use their own backup dialog and file format:

```text
EasyAlias-automations-backup-YYYY-MM-DD.json
```

Automation backups keep paths, steps, wait/background behavior, favorite state, group labels, and hotkeys.

## Restoring

Use the matching import button, choose or drop the JSON file, review every entry, and select what to restore.

- Matching names replace the current EasyAlias item.
- Unselected items stay unchanged.
- Unsupported formats, malformed entries, duplicate ids or names, and files larger than 5 MB are rejected.
- Alias backups and automation backups are separate.

## Legacy Import Is Different

The first-start/manual import flow migrates aliases already present in shell files or user-owned command folders. Portable backup import restores EasyAlias JSON files created by the export dialogs.

## Trash

Deleting an alias or automation moves it to a 30-day Trash instead of deleting it immediately.

Trash supports:

- restore one item
- permanently delete one item
- empty all deleted items

Expired Trash entries are purged when Trash is loaded.

## Marketplace Packages

The same import buttons can inspect compatible Marketplace packages (`*.easyaliaspack.json`). Alias import pulls aliases from the package; automation import pulls automations. If a package also contains the other type, EasyAlias shows a note after import.

Marketplace packages are treated as untrusted input. EasyAlias rebuilds alias command previews from the package action and path/custom command, rejects packages for unsupported platforms, never imports global shortcuts from packages, and uses the home folder when an imported automation has no path.
