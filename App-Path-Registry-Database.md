```powershell
.\AppPathReg Update Code ( $PFilesX64Dir + '\VSCode\Code - Insiders.exe' )
.\AppPathReg Update KeePass ( $PFilesX64Dir + '\keepass\KeePass.exe' )

# Also requires removal
.\AppPathReg Remove WinMerge
.\AppPathReg Remove WinMergeU
.\AppPathReg Update WinMerge( $PFilesX64Dir + '\winmerge\WinMergeU.exe' )
```