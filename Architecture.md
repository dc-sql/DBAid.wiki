[Home](./Home)

# Components

## Database
The `_dbaid` DBAid management database contains:

* Stored procedures used by other DBAid components.
* Stored procedures used by maintenance jobs (e.g. backups, integrity checks).
* Utility procedures (e.g. sp_whoisactive).
* Tables containing configuration and override data (e.g. monitoring warning/critical thresholds).

## Checkmk Plugin
This is a PowerShell script or executable designed to work as a plugin to tribe29's [Checkmk.](https://checkmk.com/)

On each monitored machine, a Checkmk agent is installed. Every minute (default, can be customised) a Nagios monitoring server or Nagios proxy server connects to the Checkmk agent on TCP 6556 (default) and runs the default Checkmk checks plus any plugins found.

[[/images/checkmk-with-nagios.png|Checkmk On Site]]

[[/images/checkmk-with-nagios-proxy.png|Checkmk External Site]]

For further information regarding configuration of [Nagios](https://www.nagios.org/) or [Checkmk](https://checkmk.com/), see their respective documentation.

The Checkmk PowerShell script `dbaid-checkmk.ps1` connects to the local DBAid management database and returns check information by executing stored procedures in the `checkmk` schema.

Alternatively, you can use the `dbaid.checkmk.exe` file with its configuration file `dbaid.checkmk.exe.config` to achieve the same purpose. **NB - some antivirus software may detect this executable as a virus. Future releases of DBAid will no longer contain this executable, so it should be considered deprecated.**

Testing has covered 1-n instances on a Windows host or cluster. It may be possible to run the Checkmk plugin within a container; that will require a custom image with all required components added (PowerShell, SqlServer PowerShell module, Checkmk agent).

### Parameters for Monitoring
The Checkmk plugin gets its monitoring parameters from tables in the local DBAid management database. Default values are populated from the `[dbo].[static_parameters]` table.

These tables are checked by the related stored procedures called by the DBAid Checkmk plugin in order to determine alert states to output to Checkmk.

#### Default Parameters
The default parameters for monitoring are in the `[dbo].[static_parameters]` in the `_dbaid` database. Certain columns in the configuration tables are populated when the Checkmk agent is polled, via stored procedure `[maintenance].[check_config]`. For new items added (e.g., a new database is detected), default monitoring values are retreived from `[dbo].[static_parameters]`. 

If you wish new all new jobs and databases to inherit custom default settings, you can change the following items:

| name | value | description |
| :---- | -----: | :----------- |
| DEFAULT_CAP_WARN_PERCENT | 20 | Default capacity warning percentage threshold. This is used when a new database has been setup.|
| DEFAULT_CAP_CRIT_PERCENT | 10 | Default capacity critical percentage threshold. This is used when a new database has been setup.|
| DEFAULT_JOB_MAX_MIN | 120 | Default job execution warning time threshold. This is used when a new job has been setup.|
| DEFAULT_JOB_STATE | WARNING | Default monitoring job state change alert|
| DEFAULT_JOB_ENABLED | 1 | Default monitoring job alert enabled|
| DEFAULT_DB_STATE | CRITICAL | Default monitoring database state change alert|
| DEFAULT_ALWAYSON_STATE | CRITICAL | Default alwayson availablility group state change alert|
| DEFAULT_ALWAYSON_ROLE | CRITICAL | Default alwayson availablility group role change alert|
| DEFAULT_BACKUP_FREQ | 26 | Default backup frequency in hours.|
| DEFAULT_CHECKDB_FREQ | 170 | Default checkdb frequency in hours.|
| DEFAULT_CHECKDB_STATE | WARNING | Default monitoring checkdb state change alert|
| DEFAULT_BACKUP_STATE | WARNING | Default monitoring backup state change alert|

In order to change these items, database triggers will need to be disabled first. Once changes are made, the triggers should be enabled again.

```
USE [_dbaid];
GO

DISABLE TRIGGER [trg_stop_ddl_modification] ON DATABASE;
DISABLE TRIGGER [trg_stop_staticparameter_change] ON [dbo].[static_parameters];

UPDATE [_dbaid].[dbo].[static_parameters]
SET [value] = 0
WHERE name = 'DEFAULT_JOB_ENABLED';

ENABLE TRIGGER [trg_stop_staticparameter_change] ON [dbo].[static_parameters];
ENABLE TRIGGER [trg_stop_ddl_modification] ON DATABASE;
``` 

#### `[dbo].[config_alwayson]`
There is an entry in this table for each Always On availability group on the server. This monitors the state of the group and any change in role (e.g. when failover occurs & primary becomes secondary and vice versa). 

| column_name | user-configurable | comment |
| :---- | :----: | :---- |
| ag_id | N | Automatically populated from `[sys].[availability_groups]` when Checkmk agent runs, (via call to stored procedure `[maintenance].[check_config]`). |
| ag_name | N | Automatically populated from `[sys].[availability_groups]` when Checkmk agent runs, (via call to stored procedure `[maintenance].[check_config]`). |
| ag_state_alert | Y | The alert criticality for the health/state of the availability group. |
| ag_state_is_enabled | Y | Turns health/state monitoring on or off for the availability group. |
| ag_role | Y | Expected role (PRIMARY or SECONDARY) for the availability group. Will need to be manually updated if a failover occurs. |
| ag_role_alert | Y | The alert criticality should expected and actual availability role values not match. |
| ag_role_is_enabled | Y | Turns role monitoring on or off for the availability group. |
| ag_role_change_datetime | N | Automatically populated via trigger when `[ag_role]` is updated. |

The monitoring of availability group roles was done in order to bring attention to an AlwaysOn failover event occurring (to prompt further investigation; in an HA/automatic failover configuration, this may not be a desirable monitor to have enabled; then again, how often are failovers occurring?).

#### `[dbo].[config_database]`
This table is used to monitor database capacity, mirroring role, backups, and integrity checks. The list of databases is automatically refreshed when the Checkmk agent runs, (via call to stored procedure `[maintenance].[check_config]`), with default values being pulled from the `[dbo].[static_parameters]` table.

| column_name | user-configurable | comment |
| :---- | :----: | :---- |
| database_id | N | Automatically populated from `sys.databases` when Checkmk agent runs, (via call to stored procedure `[maintenance].[check_config]`). |
| db_name | N | Automatically populated from `sys.databases` when Checkmk agent runs, (via call to stored procedure `[maintenance].[check_config]`). |
| capacity_warning_percent_free | Y | If percent database space free space falls below this value, an alert is raised (WARNING by default). Set to 101 to disable this check. |
| capacity_critical_percent_free | Y | If percent database space free space falls below this value, an alert is raised (CRITICAL by default). Set to 101 to disable this check. |
| mirroring_role | Y | The expected mirroring role for this partner (PRINCIPAL or MIRROR). An alert is raised if this value does not match what is in `[sys].[database_mirroring]`. |
| backup_frequency_hours | Y | If the number of hours since the last full or differential backup exceeds this value, an alert is raised. Set to 0 to disable this check. |
| backup_state_alert | Y | The alert criticality for missed backup(s). |
| checkdb_frequency_hours| Y | If the number of hours since the last DBCC CHECKDB exceeds this value, an alert is raised. Set to 0 to disable this check. |
| checkdb_state_alert | Y | The alert criticality for missed integrity checks. |
| change_state_alert | Y | The alert criticality for the state of a database not being ONLINE, RECOVERING, or RESTORING. |

#### `[dbo].[config_job]`
There is an entry in this table for each enabled SQL Server Agent job. The list of jobs is automatically refreshed when the Checkmk agent runs, (via call to stored procedure `[maintenance].[check_config]`), with default values being pulled from the `[dbo].[static_parameters]` table.

| column_name | user-configurable | comment |
| :---- | :----: | :---- |
| job_id | N | Automatically populated from `[msdb].[dbo].[sysjobs]` when Checkmk agent runs, (via call to stored procedure `[maintenance].[check_config]`). |
| job_name | N | Automatically populated from `[msdb].[dbo].[sysjobs]` when Checkmk agent runs, (via call to stored procedure `[maintenance].[check_config]`). |
| max_exec_time_min | Y | If a job duration is longer than this value in minutes, an alert is raised. Set to 0 to disable this check. |
| change_state_alert | Y | The alert criticality for a failed job. |
| is_enabled | Y | Turns monitoring off for a job. |

#### `[dbo].[config_login_failures]`
This table holds configuration information for monitoring login failures. There is a default value ('_dbaid_default') to cover total number of login failures in a given timeframe (minutes), being 60 failed logins in the previous 60 minutes. Individual logins can be added if you want to closely monitor login failures for one or more logins. If an individual login threshold is tripped it takes precedence over the total number of login failures (even if that is also tripped).

| column_name | user-configurable | comment |
| :---- | :----: | :---- |
| name | Y | Login name to monitor for login failures. The value '_dbaid_default' covers total number of login failures for the instance. |
| failed_login_threshold | Y | The number of login failures within the specified monitoring period before an alert is generated. Default value is 10. |
| monitoring_period_minutes | Y | The last xxxx minutes in which to check for login failures. Default value is 15. |
| login_failure_alert | Y | The alert criticality for a tripped login failure threshold. Default is WARNING. |

#### `[dbo].[config_perfcounter]`
This table determines which performance monitor counters exposed by the `sys.dm_os_performance_counters` dynamic management view are monitored and have values passed to Nagios under the mssql_perfcounter_[SQL instance] monitor.

Some common counters are populated at time of DBAid deployment. You can add/remove any and all data in this table. When adding data, ensure all names are valid.

| column_name | user-configurable | comment |
| :---- | :----: | :---- |
| object_name | Y | Performance monitor counter object name. Use leading % wildcard to capture data for all instances. |
| counter_name | Y | Performance monitor counter counter name for given object_name. |
| instance_name | Y | Performance monitor counter instance name for given counter_name. |
| warning_threshold | Y | Value at which to generate a WARNING alert. If this is set, `critical_threshold` must also be set. |
| critical_threshold | Y | Value at which to generate a CRITICAL alert. If this is set, `warning_threshold` must also be set. |

[[/images/checkmk-perfcounters-01.png|Checkmk Performance Counter List]]

Charts are available for each counter:

[[/images/checkmk-perfcounters-02.png|Checkmk Performance Counter Chart]]


## Collector
The DBAid collector gathers information to be [optionally] sent to a central server (e.g. failed job information, information from SQL Server ERROROLOG, instance configuration, capacity data). The executable connects to the DBAid management database for one or more SQL Server instances [as specified in the related .config file] to generate/retrieve data, compress and encrypt the data returned, then [optionally as of 6.1] email the files to a designated address.

This component is not required if you are only intending to monitor with Checkmk/Nagios.

### Deployment Options
The DBAid collector is deployed to client environments in one of two ways (or a combination of both, depending on environment/networking):

#### Distributed
In this configuration, each SQL Server runs a copy of the DBAid collector application. Each instance of the collector will need to be able to connect to a [secure] mail relay server (assuming option to email is enabled). The configuration file for DBAid collector will have the connection strings for one or more SQL Server instances running on the local machine.

[[/images/collector-distributed.png|Distributed Collector Diagram]]

#### Centralised
In this configuration, you run the DBAid collector application from a single machine that has access to all the SQL Server machines to be monitored (via whatever port SQL Server is listening on) and will need to be able to connect to a [secure] mail relay server (assuming option to email is enabled). The configuration file for DBAid collector will have the connection strings for all the SQL Server instances running on remote machines.

[[/images/collector-centralised.png|Centralised Collector Diagram]]

## Config Genie
The DBAid Config Genie application queries localhost wmi information and loads the data into the DBAid management database `[dbo].[service]` table. It also outputs a markdown config file into the directory Config Genie is called from. The executable takes command line arguments. e.g. `dbaid.configg.exe -server "localhost" -db "_dbaid"`. The list of valid switches is:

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
-connectionTimeout = 60
-commandTimeout = 30
```

To generate files only:
```
"C:\Datacom\dbaid.configg.exe" -server "MonitoredSQLInstance" -db "_dbaid"
```

To generate files and email them:
```
"C:\Datacom\dbaid.configg.exe" -server "MonitoredSQLInstance" -db "_dbaid" -EmailSmtp "mailhost.yourdomain.co.nz" -EmailTo "config@yourdomain.co.nz" -EmailFrom "monitoredserver@yourdomain.co.nz" -EmailSubject "SQL DBAid Config-Genie"
```

As a SQL Agent job step:
```
"C:\Datacom\dbaid.configg.exe" -server "$(ESCAPE_SQUOTE(SRVR))" -db "_dbaid" -EmailSmtp "mailhost.yourdomain.co.nz" -EmailTo "config@yourdomain.co.nz" -EmailFrom "monitoredserver@yourdomain.co.nz" -EmailSubject "SQL DBAid Config-Genie"
```

## Extractor
This is a [centralised] utility that decrypts the encrypted files created by the DBAid collector. It relies on having a SQL Server database containing private keys to the public keys used to encrypt the files. 

Three files are required for the extractor utility:
- dbaid.extractor.exe
- dbaid.extractor.exe.config
- move.config

They can be found in the `Server` subfolder of the release files. They can be placed in a folder of your choice but must be kept together.

### Detach Emails
The following PowerShell script is an example of scanning a Microsoft Exchange mailbox for unread items and saving the attachments for decrypting and processing. It can be run as a scheduled task in Windows Task Scheduler. See the related INI file below it. 

These are provided as-is with no support.

```
#########################################v1.1  
#ProcessSQLDBAEmails_v1.1.ps1
#
#Purpose      : Processing of SQL Daily and Monthly checks
#               *   Opens INI file at same location as this script, uses values from the INI file to determine:
#               *   i)   Subject pattern for searching the INBOX
#               *   ii)  The directory to save attachments to
#               *   iii) The sub-folder in the directory to save attachments to where the attachment name matches  - this is in format SubDir=[email_subject]#[SubfolderName] 
#               *   Once the INI file is processed:
#               *   i)   The inbox for xxxxxx mailbox is opened, for each email that is unread and the subject of the email matches the subject pattern retrived from the INI file
#               *        the attachments are retrieved from the email, and the attachment name is used to determine which sub-folder to save the attachment to
#               *   ii)  a log file is generated and saved to file
#########################################SET ERROR ACTION
$ErrorActionPreference="continue"
#########################################OPEN INI FILE
$curpath=Split-Path -Path $MyInvocation.MyCommand.Path -Parent
$file = [system.io.file]::OpenText($curpath + "\ProcessSQLDBADailyEmails.ini")
$HashContents=""
#########################################LOOP THROUGH CONTENTS OF INI FILE DEFINING VARIABLES
While (!($file.EndOfStream)) { 
  #########################################READ CURRENT LINE AND ASSIGN TO VAR $CurrentLine
  $CurrentLine=$file.ReadLine() 
  #write-host "CurrentLine = $CurrentLine"
  #########################################PROFILENAME
  if ($CurrentLine.contains("Profile="))
  {$ProfileName=$CurrentLine.tostring()}
  #########################################SEARCHSTRING
  if ($CurrentLine.contains("SearchString="))
  {$SearchString=$CurrentLine.tostring()}
  #########################################SAVEDIR
  if ($CurrentLine.contains("SaveDir="))
  {$SaveDir=$CurrentLine.tostring()}
  #########################################SUBDIR - ANY NUMBER OF THESE - LOAD INTO ARRAY - ARRAY IN FORMAT OF "ATTACHMENT NAME PATTERN,SUB DIRECTORY"
  #$CurrentLine now looks like "SubDir=version#version" - need to strip out "SubDir=" leaving the two elements separated by a hash, then separate the two elements at the hash and store into a hash table
  if ($CurrentLine.contains("SubDir="))
  {$Temp=$CurrentLine.tostring()
  $Temp=$Temp -replace "SubDir=",""
  $Temp=$Temp -replace "#"," = " 
  $HashContents=$HashContents + " `n" + $Temp
  #write-host "HashContents = $HashContents"
  }
}
#########################################CLOSE THE FILE
$file.close
#strip SaveDir =  from $SaveDir
$SaveDir = $SaveDir -replace "SaveDir=",""
$SearchString=$SearchString -replace "SearchString=",""
#write-host "profile = $ProfileName, SearchString = $SearchString, SaveDir = $SaveDir"
#########################################CREATE HASH TABLE CONTAINING SUBDIR CONTENTS FORM INI FILE IN FORMAT KEY = EMAIL SUBJECT, VALUE=SUB DIRECTORY, NAME=EMAIL SUBJECT
$SubDirs=convertfrom-stringdata -stringdata $HashContents
#########################################END INI FILE PROCESSING

#########################################DECLARE MAILBOX, SUBJECT AND DOWNLOAD DIRECTORY VARIABLES
$MailboxName = "mymailbox@mydomain.co.nz"
#$MailboxSubjectFilter = "SQL Daily Checks for"
$MailboxSubjectFilter =$SearchString
#$downloadDirectory = "C:\Dailycheck\"
$downloadDirectory =$SaveDir
#########################################DECLARE AND LOAD EWS DLL
$dllpath = "C:\Program Files\Microsoft\Exchange\Web Services\2.2\Microsoft.Exchange.WebServices.dll"
[void][Reflection.Assembly]::LoadFile($dllpath)
#########################################INITIALISE THE SERVICE
$service = New-Object Microsoft.Exchange.WebServices.Data.ExchangeService([Microsoft.Exchange.WebServices.Data.ExchangeVersion]::Exchange2010_SP2)
$Service.UseDefaultCredentials = $true;
#work around the auto discover not working

$service.AutodiscoverUrl($MailBoxName, { Test-RedirectionUrlCallback })

#$proxy = new-object System.Net.WebProxy('http://myproxy:80')
#$proxy.UseDefaultCredentials = $true
#$service.url = "https://exchangeserver/EWS/Exchange.asmx"
#$service.WebProxy = $proxy
#[System.Net.ServicePointManager]::ServerCertificateValidationCallback = { $true };
#$service.AutodiscoverUrl($MailboxName, {$true});
#########################################OPEN THE INBOX FOR THE MAILBOX $MailboxName
$folderid = new-object  Microsoft.Exchange.WebServices.Data.FolderId([Microsoft.Exchange.WebServices.Data.WellKnownFolderName]::Inbox,$MailboxName)
$InboxFolder = [Microsoft.Exchange.WebServices.Data.Folder]::Bind($service,$folderid)

#########################################DECLARE FILTERS - RETRIEVE ONLY EMAILS THAT ARE UNREAD, WITH THE SUBJECT LIKE $Subject AND ADD TO THE COLLECTION $sfCollection
$Sfir = new-object Microsoft.Exchange.WebServices.Data.SearchFilter+IsEqualTo([Microsoft.Exchange.WebServices.Data.EmailMessageSchema]::IsRead, $false)
$Sflt = new-object Microsoft.Exchange.WebServices.Data.SearchFilter+ContainsSubstring ([Microsoft.Exchange.WebServices.Data.ItemSchema]::Subject, $MailboxSubjectFilter)
$sfCollection = new-object Microsoft.Exchange.WebServices.Data.SearchFilter+SearchFilterCollection([Microsoft.Exchange.WebServices.Data.LogicalOperator]::And);
$sfCollection.add($Sfir)
$sfCollection.add($Sflt)

#########################################SET MAX NUMBER OF ITEMS TO BE RETURNED IN THE FILTER AND STORE IN VARIABLE $view
$view = new-object Microsoft.Exchange.WebServices.Data.ItemView(20000)
#########################################FIND THE FIRST $view MATCHES IN THE $InboxFolder ACCORDING THE THE COLLECTION $sfCollection AND STORE INTO INTO VARIABLE $frFolderResult AND ENUMERATE

#########################################INITIALISE OUTPUT LOG FILE COLUMN HEADERS - PIPE DELIMITED
$ColHeaders="DateTimeStamp | MailFrom | EmailSubject | NumberAttachmentsInEmail | NumberAttachmentsSavedToFilesystem | Comments"
$curpath
$LogFilePath=$curpath+ "\ProcessSQLDBADailyEmails.log"
$ColHeaders | out-file -filepath $LogFilePath -force

$frFolderResult = $InboxFolder.FindItems($sfCollection,$view)
[int]$iAttachmentCounter=0
[string]$sFrom=""
[string]$sSubject=""
[int]$iAttcahmentSavedSuccessful=0
[int]$iAttachmentNotSavedSuccessful=0


foreach ($miMailItems in $frFolderResult.Items){
    
	$miMailItems.Load()
    $sSubject=$miMailItems.Subject.tostring()
    $sFrom=$miMailItems.from.address 
    $iAttcahmentSavedSuccessful=0
    $iAttachmentCounter=0
    $SaveErrorFileCollection=""
	foreach($attach in $miMailItems.Attachments){
	$attach.Load()
        $AttachName=$attach.Name
        #write-host "AttachName = $AttachName"
        #search $SubDirs hash table where hash table KEY is in the attachment name, return the hash table VALUE ; this is the sub-folder
        foreach ($i in $SubDirs.keys)
            {
                if ($AttachName -like "*" + $i + "*")
                {
                #$i
                $SubFolder=$SubDirs[$i]
                }
            }
        #write-host "AttachName = $AttachName, SubFolder = $SubFolder"
        #write-host "$downloadDirectory + $SubFolder + ""\"" + $attach.Name.ToString())"
        #########################################SAVE THE ATTACHMENT TO THE DESTINATION FOLDER\SUBFOLDER LOCATION - NAME THE FILE SAME AS ATTACHMENT NAME
        $SavePathAndFileName=$downloadDirectory + $SubFolder + "\" + $attach.Name.ToString()
        try
        {
		$fiFile = new-object System.IO.FileStream(($SavePathAndFileName), [System.IO.FileMode]::Create)
		$fiFile.Write($attach.Content, 0, $attach.Content.Length)
		$fiFile.Close()
		write-host "Downloaded Attachment : " + ($SavePathAndFileName)
        }
        catch
        {
            $SaveErrorFileCollection=$SaveErrorFileCollection + ", " + $SavePathAndFileName
            $SaveError="Error saving $SaveErrorFileCollection, check that the path exists on the filesystem and there is a matching 'SubDir=[email_subject]#[SubfolderName]' for the attachment in the INI file"
            write-error "error"
        }
        #########################################TEST THAT FILE HAS BEEN SAVED SUCCESSFULLY - IF SO INCREMENT $iAttcahmentSavedSuccessful OTHERWISE INCREMENT $iAttachmentNotSavedSuccessful
        if (test-path -path $SavePathAndFileName){$iAttcahmentSavedSuccessful=$iAttcahmentSavedSuccessful+1}
        $iAttachmentCounter=$iAttachmentCounter+1
	}
    #########################################SET EMAIL ITEM AS READ
	$miMailItems.isread = $true
	$miMailItems.Update([Microsoft.Exchange.WebServices.Data.ConflictResolutionMode]::AlwaysOverwrite)
    #########################################WRITE TO OUT LOG
    $sComment=""
    if ($iAttcahmentSavedSuccessful -ne $iAttachmentCounter){$sComment="Attachment(s) not saved. " + $SaveError}
    $DT=get-date -format yyyyMMddhhmmss
    "$DT|$sFrom|$sSubject|$iAttachmentCounter|$iAttcahmentSavedSuccessful|$sComment" | out-file -filepath $LogFilePath -Append
}
```

Required INI file:
```
Profile=sqldba
SearchString=Checks for
[Subdir format String # subdirrectory]
SaveDir=E:\DBAid\Staging\DailyCheck\
SubDir=backup#Backup
SubDir=errorlog#Errorlog
SubDir=events#Events
SubDir=file_stats#Filestats
SubDir=job_history#Job
SubDir=maintplan#Maintenanceplan
SubDir=version#version
SubDir=_db_#databases
SubDir=drive#drives
SubDir=perf#perfdata
```

### Decrypt Attachments
Once the attachments have been pulled from the emails, they can be decrypted. This can be done by running the DBAid extractor utility as a Windows scheduled task. 

Adjust the configuration file parameters as required. 

## Deprecated Components
The `deprecated` schema in the DBAid database contains objects for an older monitoring system, some components of which are called by the DBAid collector. Thresholds & exclusions are managed via the `deprecated.tbparameters` table. These can be ignored or excluded by editing values in the `[dbo].[procedure]` in the `_dbaid` database.

[Home](./Home)