# Diagnose Git extension discovery on Windows

## Check executable discovery

In PowerShell run `Get-Command git-doctor -All`.

Compare the first resolved shim with the intended npm installation. A stale earlier PATH entry can shadow updates.
