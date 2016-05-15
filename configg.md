## Configg Installation steps:

Copy "dbaid.configg.exe" to the location set from your database script, enable and run the SQL Agent job called "_dbaid_config_genie", confirm markdown file is created and job succeeds.

```:setvar ServiceLoadExe "C:\Datacom\dbaid.configg.exe"``` location for config-genie dbaid.configg.exe, this path is added to a SQL job "_dbaid_config_genie" which can be modified later if required.

#### program flags

```
	-server = "SQL Instance Name"
	-db = "_dbaid"
	-disablewmi = "false"
	-disablemd = "false"
	-logverbose = "false"
	-emailsmtp = "smtp server"
	-emailto= "recipient address"
	-emailfrom = "from address"
	-emailsubject = "subject details"
	-emailbytelimit = 10000000
	-emailattlimit = 15
	-emailssl = "false"
	-emailignoresslerror = "false"
	-emailanonymous = "true"
```

##### Standard configuration
```
"C:\Datacom\dbaid.configg.exe" -server "SQLInstance" -db "_dbaid"
```

##### Email configuration
```
"C:\Datacom\dbaid.configg.exe" -server "SQLInstance" -db "_dbaid" -EmailSmtp "xxx.xxx.xxx.xxx" -EmailTo "config@smtp.com" -EmailFrom "youremail@datacom.co.nz" -EmailSubject "SQL DBAid Config-Genie"
```

##### SQL job configuration
_dbaid_config_genie
```
"C:\Datacom\dbaid.configg.exe" -server "$(ESCAPE_SQUOTE(SRVR))" -db "_dbaid" -EmailSmtp "xxx.xxx.xxx.xxx" -EmailTo "config@smtp.com" -EmailFrom "youremail@datacom.co.nz" -EmailSubject "SQL DBAid Config-Genie"
```

