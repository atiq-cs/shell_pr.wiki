```powershell
AppPathReg Update Code '\VSCode\Code - Insiders.exe'
AppPathReg Update KeePass '\keepass\KeePass.exe'

AppPathReg Update SSEdge 'SSE\StreetSmart Edge\1.78.26.0\SSEdge.exe' $False

# Also requires removal
# After WinMerge Install/Upgrade, run: first and second elevated, third one in regular terminal
.\AppPathReg Remove WinMerge
.\AppPathReg Remove WinMergeU
AppPathReg Update WinMerge '\winmerge\WinMergeU.exe'
```