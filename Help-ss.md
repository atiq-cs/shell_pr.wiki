Currently we focus more on tech info regarding the shell.

    SAOS Enterprise users only. Privileged and no 2fac.
    Operating System Kernel Build
    Net Core Build
    PW Shell Version

Previous version of `ShowHelp`,

    Syntax for app path progs invocation,
       start program arg1, arg2
    Following command line options are available:
       cd           Go to home dir
       ep           Edit profile
       eh           Edit system hosts file
       applist      List available applications from app path
       powershell   Run powershell with administrator privilege
       progname     (deprecated) use app_path and start command instead
       sgdm         diffmerge (SourceGear) use VS Diff instead
       winmerge     Start alternative file comparison utility
       help         Show this help

Code,

    function ShowHelp {
      Write-Host "`r`nSS`: Cmd Assistant"
      Write-Host "==========================================================="
      Write-Host "Syntax for app path progs invocation,"
      Write-Host "   start program arg1, arg2"
      Write-Host "Following command line options are available:"
      Write-Host "   cd`t`tGo to home dir"
      Write-Host "   ep`t`tEdit profile"
      Write-Host "   eh`t`tEdit system hosts file"
      # Write-Host "   git-cmd`tCreate env for git"
      # Write-Host "   ise`t`tPowershell_ise editor"
      Write-Host "   applist`tList available applications from app path"
      Write-Host "   powershell`tRun powershell with administrator privilege"
      Write-Host "   progname`t(deprecated) use app_path and start command instead"
      # Write-Host "   python`tCreate env for python"
      Write-Host "   sgdm`t`tdiffmerge (SourceGear) use VS Diff instead"
      Write-Host "   winmerge`tStart alternative file comparison utility"
      # Write-Host "   res--con`tResize console window dimension (Resize-Console)"
      Write-Host "   help`t`tShow this help`n"
    }
