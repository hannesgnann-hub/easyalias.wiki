# Marketplace

The EasyAlias Marketplace is linked from the app and lives at:

https://market.easyalias.org

Marketplace packages are normal JSON files with the extension:

```text
*.easyaliaspack.json
```

## What Packages Can Contain

A package can include:

- aliases
- automations
- platform compatibility metadata

The current package format is:

```text
easyalias-marketplace-package
```

version:

```text
1
```

## Importing Packages

Use the same import buttons as portable backups:

- alias import reads package aliases
- automation import reads package automations

If a package contains both, EasyAlias imports the selected part and tells you the file also contains the other part.

## Safety Rules

Marketplace packages are treated as untrusted input.

EasyAlias:

- rejects packages with unsupported format or future version
- rejects packages whose platform list excludes your platform
- rebuilds alias commands from `action` and `path` or `customCommand`
- ignores the package's `commandPreview`
- never imports global hotkeys from packages
- uses the home folder when an imported automation has no path

Review every alias or automation before importing it.
