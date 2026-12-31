# Diagnose Git extension discovery on Windows

## Check executable discovery

In PowerShell run `Get-Command git-doctor -All`.

Compare the first resolved shim with the intended npm installation. A stale earlier PATH entry can shadow updates.

## Locate the npm prefix

Run `npm prefix -g` and compare the result with the directory containing git-doctor.

Open a new shell after PATH changes and repeat discovery there.

## Distinguish help routing

Compare `git doctor -h` with `git-doctor -h`.

If only the direct shim works, inspect Git command discovery before reinstalling dependencies.

## Separate local diagnostics from GitHub

Run `git doctor --no-github` in a disposable repository.

Compare local findings with a normal doctor run to isolate authentication or connectivity issues.

## Check shell compatibility

Record `$PSVersionTable.PSVersion` in the shell where a command failed.

Reproduce with the same PowerShell edition and Git version before comparing quoting behavior.
