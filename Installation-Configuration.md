# Client Installation

Request an AD service account with permission to send SMTP emails. This may require a mailbox attached to the service account, or you may be able to relay emails as anonymous...
On the server hosting the SQL Instance(s) you would like to manage/monitor, create the following folder: "C:\Datacom\"
Copy the following files into the "C:\Datacom\":
dbaid.collector.exe
dbaid.collector.exe.config
dbaid.configg.exe
Modify the "dbaid.collector.exe.config" file. See the configuration section for more detail.
Deploy the DBAid database on all SQL Instances _dbaid_release_#_Create.sql. NOTE: This script requires SQLCMD mode.

# check_mk Plugin Installation 
Information to be added soon.

# Client Configuration

## DBAid Database Config

SQLCMD variables
ClientDomain, deprecated, specific to Datacom system.
PublicKey, RSA public key in XML format. You can generate one inside SQL Server using the dbaid.keygen CLR
CollectorServiceAccount, the Local or AD service account that will execute the dbaid.collector.exe application.
CheckServiceAccount, the Local or AD service account that will execute the monitoring checks, e.g. Checkmk agent service account (Checkmk default "NT AUTHORITY\SYSTEM").
ServiceLoadExe, the location for config-genie binary "dbaid.configg.exe". This path is added to a SQL job “dbaidconfig_genie” which can be modified later if required (Default path, "C:\Datacom\dbaid.configg.exe").
Collector Config

Update Email* appSettings:
EmailSmtp, if SSL is enabled then the address will need to match the certificate host name, or you can Ignore SSL failures.
EmailTo, is the address of the mailbox that will be used for relaying encrypted data.
EmailFrom, if spoofing address is disallowed this will need to be the service accounts mailbox address.