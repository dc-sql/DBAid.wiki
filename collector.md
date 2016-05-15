## Collector Installation steps:

•	Download latest recommended release from GitHub
https://github.com/dc-sql/DBAid/releases

•	Extract zip file to local directory, copy “Client” folder to deployment environment.
•	Copy “dbaid.collector.exe” and “dbaid.collector.exe.config” to nominated collection server in its own directory for example “C:\dbaid”
•	Create working folder example “C:\dbaid\workingdir”
•	Update configuration file “dbaid.collector.exe.config” the connection string details are kept between the connectionString tags in yellow, add multiple <add/> tags in blue for multiple hosts, update hostname and instance values highlighted in green using the same format “@” separates hosts with instance names, for more info about connection strings and XML https://msdn.microsoft.com/en-us/library/vstudio/ms254494(v=vs.100).aspx

```xml 
<connectionStrings>
    <clear />
    <add name="HostName@instance" connectionString="Server=Hostname\Instance;Database=_dbaid;Trusted_Connection=True;" />
    <add name=”HostName” connectionString="Server=Hostname;Database=_dbaid;Trusted_Connection=True;" />
 </connectionStrings>
```

Update details between <appSettings> most common scenarios will update highlighted values in green
```xml
<appSettings>
    <add key="WorkingDirectory" value="C:\DBAid\DBAid-Collection" />
```	
Created in the above step paste into config file
```xml
    <add key="ProcessedFileRetentionDays" value="5"/>			
```
in days processed/encrypted files are kept 
```xml    
<add key="EmailSmtp" value="smtp.domain.co.nz" />
```
SMTP relay host name or IP
```xml
    <add key="EmailTo" value="email.address@domain.co.nz" />		
```
email to address, your recipient email address for processing
```xml
    <add key="EmailFrom" value="email.address@domain.co.nz" />	
```
from address can detail the from client domain and host
```xml
    <add key="EmailSubject" value="DBAid SQL Collector XML" />		leave this as default
```
    <add key="EmailAttachmentByteLimit" value="10000000" />		default in bytes, convents to a max email size of 10mb.
```xml
    <add key="EmailAttachmentCountLimit" value="12" />	max files attached per email sent, will split into new email if max is reached.
    <add key="EmailEnableSsl" value="false" />			set to true if your smtp server supports SSL
    <add key="EmailIgnoreSslError" value="false" />			Fall back to plaintext if error occurs.
    <add key="EmailAnonymous" value="false" />			if true sends email as anonymous.
    <add key="logVerbose" value="false"/>				adds stack trace to log output for debugging purposes
  </appSettings>
```