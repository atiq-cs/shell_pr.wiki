_Valuable trips and tricks should be moved to blog post._

**Bypass Execution Policy**

It might be useful to bypass

    # Variable test for sinc site, only consider virtual sinc site
    elseif (Test-path X:\bin\sinc_site_true.conf) {
        Set-ExecutionPolicy Bypass -Scope Process
        $HOST_TYPE = "VSINC_SERVER_2008"
    }

In our previous our previous logic,

1. We define `$HOST_TYPE` to gerenalize based on machine types,
```
# Global definition script path
$HOST_TYPE = "PC_NOTEBOOK"

if (Test-path 'D:\Code\office_marker.txt') {
  # Set-ExecutionPolicy -Scope CurrentUser Unrestricted
  # In some workplaces this might be required
  # Set-ExecutionPolicy Bypass -Scope Process
  $HOST_TYPE = "OFFICE_WS"
}
```
2. We define `$SC_DIR` based on `$HOST_TYPE`,

```
# Set sourcecode drive, usually in my systems I use a separate drive for source
# Will be over-riden by office net check as long as single PC is used
$PS_SC_DRIVE="D:"
if ($HOST_TYPE.Equals("PC_NOTEBOOK")) {
  $SC_DIR = "git_ws\fftsys_ws\PowerShell"
}
elseif ($HOST_TYPE.Equals("OFFICE_WS")) {
  $SC_DIR = "Code\fftsys_ws\PowerShell"
}
elseif ($HOST_TYPE.Equals("VSINC_SERVER_2008")) {
  $PS_SC_DRIVE="X:"
  $SC_DIR = "git_ws\fftsys_ws\PowerShell"
}
```

Finally based on `$SC_DIR` we define our frequently used var: `$Env:PS_SC_DIR`,

    $Env:PS_SC_DIR = $PS_SC_DRIVE + '\' + $SC_DIR

## Deprecation in Init Script
Most of the old methods have been deprecated. Re-examine and post the ones necessary.