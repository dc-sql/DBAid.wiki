### DBAid Database Config

#### Prerequisites:
* Compatible and tested with SQL 2005 SP4+, 2008 SP2+, 2008 R2, 2012, 2014.
* Uses SQL default paths for database location, if they don’t exist then the database script will fail.
* Uses model database for size and collation, review model database settings before deployment.
* Two windows service accounts, one for “CollectorServiceAccount” the other for “CheckServiceAccount”
* Ability to deploy and generate Public/Private keys using “generate_rsa_key()” Project “server.dbaid.keygen” 
* Assess deployment configuration below show two valid designs, open required firewall rules (SQL, SMTP, CheckMK if using).


SQLCMD variables ClientDomain, deprecated, specific to Datacom system. PublicKey, RSA public key in XML format. You can generate one inside SQL Server using the dbaid.keygen CLR CollectorServiceAccount, the Local or AD service account that will execute the dbaid.collector.exe application. CheckServiceAccount, the Local or AD service account that will execute the monitoring checks, e.g. Checkmk agent service account (Checkmk default "NT AUTHORITY\SYSTEM"). ServiceLoadExe, the location for config-genie binary "dbaid.configg.exe". This path is added to a SQL job “dbaidconfig_genie” which can be modified later if required (Default path, "C:\Datacom\dbaid.configg.exe"). Collector Config

Update Email* appSettings: EmailSmtp, if SSL is enabled then the address will need to match the certificate host name, or you can Ignore SSL failures. EmailTo, is the address of the mailbox that will be used for relaying encrypted data. EmailFrom, if spoofing address is disallowed this will need to be the service accounts mailbox address.