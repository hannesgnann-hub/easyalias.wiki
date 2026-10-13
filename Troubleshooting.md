# Troubleshooting

This page contains solutions to common EasyAlias problems.

## My Alias Does Not Work

Check that:

1. The alias was saved correctly.
2. EasyAlias shell integration is installed.
3. You are using a supported shell.
4. Your terminal session has loaded the latest configuration.

Try opening a new terminal session.

---

## My Automation Fails

Check the output of the failing step.

Try running the command manually in your terminal.

Common causes include:

- Command not installed
- Incorrect working directory
- Missing permissions
- Missing environment variables
- Operating-system differences

---

## Global Shortcut Does Not Work

Check whether the shortcut is already used by:

- macOS / Windows / Linux
- Another application
- Another EasyAlias automation

Try assigning another shortcut.

---

## Scheduled Automation Does Not Run

Verify:

- The schedule is enabled
- The configured time is correct
- The required commands are available
- EasyAlias has the necessary permissions
- The native scheduler entry exists

EasyAlias uses native operating system scheduling mechanisms.

---

## Still Having Problems?

Open an issue:

https://github.com/hannesgnann-hub/easyalias/issues

Please include:

- Operating system
- EasyAlias version
- Shell
- Expected behavior
- Actual behavior
- Relevant error output

Do not include passwords, API keys, tokens or other secrets.