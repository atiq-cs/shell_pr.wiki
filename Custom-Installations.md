mostly non-choco

**dotcore-sdk**
[ref](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-install-script)
```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dotnet/install-scripts/master/src/dotnet-install.ps1 -OutFile dotnet-install.ps1
dotnet-install -Channel LTS -InstallDir D:\PFiles_x64\choco\dotnet -NoPath
Remove-Item dotnet-install.ps1
```
