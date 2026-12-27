# Checking dependency structure with tangleguard

Read this when `tangleguard` is installed and you are closing a review or
applying a refactoring fix.

## Commands

```bash
tangleguard changes --base '<ref>'
tangleguard validate --ci --since '<ref>'
```

The flags differ: `changes` takes `--base`, `validate` takes `--since`.

Run both from the repository root, which also covers nested and mixed-language
workspaces. To narrow the scan to one, put `-p <dir>` before the subcommand.

## Reading the results

`validate` decides the verdict. It reports only the dependency cycles and
architectural rule violations that are new since the ref:

| Exit | Meaning |
| --- | --- |
| 0, no output | Nothing new. |
| 1, with a `New architecture issues` report | New issues. |
| 2 | It could not analyze the workspace (for example, no supported language). Report the check as not verified. |

`changes` supplies the before and after counts. Its exit code never signals
findings, and it can print `No structural changes` above a `worse` verdict.

Renaming or moving a module that was already in a cycle reports that cycle as
new, and `changes` counts it as one fixed and one new. Compare the modules in
the cycle with their old names before attributing it to the change.

Both commands read the working tree, untracked files included, so an issue made
up only of unrelated dirty files does not belong to the change.

## The ref at close

- **PR or branch**: the pinned base.
- **Working tree**: the starting `HEAD` recorded in the review TODO.
- **Explicit range ending at `HEAD`**: its start commit, or the merge-base for a
  three-dot range.
- **Explicit range ending elsewhere**: the working tree does not hold the
  reviewed code, so skip the check and say so.
