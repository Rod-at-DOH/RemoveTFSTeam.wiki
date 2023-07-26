Welcome to the RemoveTFSTeam wiki!

## List all .sln recursively, using PowerShell

`ls . *.sln -Recurse | % { if ($_.PsIsContainer) { $_.FullName + "\" } else { $_.FullName } }`