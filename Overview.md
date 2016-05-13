## Overview

### Client Deployment Files

* _dbaid_release_Create.sql
* dbaid.collector.exe
* dbaid.configg.exe
* dbaid.checkmk.exe
* DBAid Management Database

#### _dbaid_release_Create.sql

The DBAid management database contains all the procedure logic. The script requires SQLCMD mode.
DBAid Data Collector

#### dbaid.collector.exe

The DBAid Data Collector sends the log information back to the central server. The process connects to the DBAid management database where it compresses and encrypts the data returned by the procedures in the log schema, and then emails the files. 
Config Genie Plug-In

#### dbaid.configg.exe

The Config Genie plug-in queries localhost wmi information and loads the data into the DBAid management database [dbo].[service] also outputs a markdown config file to executing directory. The executable takes command line arguments, e.g. dbaid.configg.exe -server "localhost" -db "_dbaid". For more information about arguments, execute: dbaid.configg.exe /?

#### dbaid.checkmk.exe

http://mathias-kettner.com/check_mk.html

The Check-MK plug-in connects to the DBAid management database and returns check information from stored procedures in the check and chart schemas. You can disable check or chart procedures in the dbo.procedure table. 
Collector Deployment Scenarios
