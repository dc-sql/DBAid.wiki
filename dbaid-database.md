### DBAid Database Config

#### Prerequisites:
* Compatible and tested with SQL 2005 SP4+, 2008 SP2+, 2008 R2, 2012, 2014.
* Uses SQL default paths for database location, if they don’t exist then the database script will fail.
* Uses model database for size and collation, review model database settings before deployment.
* Two windows service accounts, one for “CollectorServiceAccount” the other for “CheckServiceAccount”
* Ability to deploy and generate Public/Private keys using “generate_rsa_key()” Project “server.dbaid.keygen” 
* Assess deployment configuration below show two valid designs, open required firewall rules (SQL, SMTP, CheckMK if using).


### Database Installation steps:

•	Download latest recommended release from GitHub https://github.com/dc-sql/DBAid/releases
•	Extract zip file to local directory, copy "Client" folder to deployment environment.
•	On nominated SQL server for monitoring open script file "dbaid_release_Create.sql"

#### Update SQLCMD variables:
```:setvar ClientDomain "@datacom.co.nz"```	Legacy value, from old system

```:setvar CollectorServiceAccount "NT AUTHORITY\SYSTEM"``` NT account for collection, recommended to be a domain account.

```:setvar CheckServiceAccount "NT AUTHORITY\SYSTEM"```	NT account for checkMK     recommended to be a domain account.

```:setvar PublicKey "Generate public key using CLR project dbaid.keygen"```

```:setvar ServiceLoadExe "C:\Datacom\dbaid.configg.exe"``` location for config-genie    dbaid.configg.exe, this path is added to a SQL job “_dbaid_config_genie” which can be modified later if required.

```:setvar Version "X.X.X"``` Build version from CodePlex, this variable should not be updated, it logged to the database extended properties and the version table.

```:setvar DatabaseName "_dbaid"``` update if database name required to be changed, not thoroughly tested under a different name.


* Change script to SQLCMD mode https://msdn.microsoft.com/en-US/library/ms174187.aspx
* Execute script and review print messages on messages tab, script should complete successfully
* Run checkDB on _dbaid
* If the script has completed successfully there will be new jobs created and disabled
* SQL Maintenance jobs (Ola hallengren solution) https://ola.hallengren.com/ review documentation of site for configuration and parameters.
..* _dbaid_backup_system_full
- _dbaid_backup_user_full
- _dbaid_backup_user_tran
* _dbaid_index_optimise_system
* _dbaid_index_optimise_user
* _dbaid_integrity_check_system
* _dbaid_integrity_check_user
* _dbaid_maintenance_history (removes maintenance msdb and log history)
Config-Genie (as-built document) creates a markdown formatted file on local file system
* _dbaid_config_genie
Process login job is disabled by default, if the user wants to enable login auditing this job need to be enabled to process the notification service queue
* _dbaid_process_login
