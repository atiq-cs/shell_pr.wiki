**Bypass Execution Policy**
Might be useful to bypass

    # Variable test for sinc site, only consider virtual sinc site
    elseif (Test-path X:\bin\sinc_site_true.conf) {
        Set-ExecutionPolicy Bypass -Scope Process
        $HOST_TYPE = "VSINC_SERVER_2008"
    }
