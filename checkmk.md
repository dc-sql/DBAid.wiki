## CheckMK monitoring Installation steps:

Confirm that checkmk service is installed.
Default directory "C:\Program Files (x86)\check_mk\"
By default, CheckMK is configured to use localsystem, which is fine to use; but it must match what is used in the database setup. 
```:setvar CheckServiceAccount "NT AUTHORITY\SYSTEM"```

If a service account is used then it needs to be added to the windows group "performance monitor users"

Copy "dbaid.checkmk.exe" and "dbaid.checkmk.exe.config" into "C:\Program Files (x86)\checkmk\local" folder edit the config:
name should be either the "MSSQLSERVER" or the instance name if a name instance, this is appended in the Nagios interface.
```xml
  <connectionStrings>
    <clear />
    <add name="MSSQLSERVER" connectionString="Server=HOSTNAME;Database=_dbaid;Trusted_Connection=True;" /> 
    <add name="INST1" connectionString="Server=HOSTNAME\INST1;Database=_dbaid;Trusted_Connection=True;" />
  </connectionStrings>
```

By default leave these values alone, they toggle checks and chart monitoring off(0) or on(1).
```xml
  <appSettings>
    <add key="is_check_enabled" value="1" />
    <add key="is_chart_enabled" value="1" />
  </appSettings>
```

You can test the connections by manually running the dbaid.checkmk.exe in DOS, should return text output without error messages.

Once connection strings are configured per instance edit the checkMK config file.
```C:\Program Files (x86)\check_mk\check_mk.ini```
Add key word "local" to sections line, this tells checkmk to run any exe in the local folder.
Restart the checkmk service.

```
[global]
    # We need to update this in the production system
    # only_from = 127.0.0.1 192.168.56.0/24
    sections = check_mk winperf local
```

Once updated test checkmk agent
```"C:\Program Files (x86)\check_mk\check_mk_agent.exe" test```

Update the check via the Nagios/configurator.
