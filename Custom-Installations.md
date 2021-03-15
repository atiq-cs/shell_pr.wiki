mostly non-choco

**pwsh**
instruction to deploy `powershell-core`
- First, invoke legacy powershell since we are updating the core version

```powershell
Start-Process powershell -ArgumentList '-NoExit', '-NoLogo', '.\Init-App admin' -Verb Runas -ErrorAction 'stop'
```
- Then, we deploy/upgrade,
```powershell
Invoke-WebRequest https://raw.githubusercontent.com/PowerShell/PowerShell/master/tools/install-powershell.ps1 -OutFile Install-Powershell.ps1
.\Install-Powershell -Destination D:\PFiles_x64\choco\pwsh
Remove-Item Install-Powershell.ps1
```

`UseMSI` does not support custom destination,

    .\Install-Powershell -UseMSI -Destination D:\PFiles_x64\choco\pwsh

throws error: `Parameter set cannot be resolved using the specified named parameters`

If we have we can definitely add those package params under `$MSIArguments` so that custom path gets added.

```powershell
} elseif ($UseMSI) {
    if($MSIArguments) {
        Start-Process $packagePath -ArgumentList $MSIArguments -Wait
... ... ...
```

**refs**
- Installing the MSI package, [MS Docs](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows?view=powershell-7.1#installing-the-msi-package)
- Install-Powershell.ps1, [github readme](https://github.com/PowerShell/PowerShell/blob/v7.1.3/tools/install-powershell.ps1-README.md)



**dotcore-sdk**
[ref](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-install-script)
```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dotnet/install-scripts/master/src/dotnet-install.ps1 -OutFile dotnet-install.ps1
dotnet-install -Channel LTS -InstallDir D:\PFiles_x64\choco\dotnet -NoPath
Remove-Item dotnet-install.ps1
```
