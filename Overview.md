## Overview

### Client Deployment Files

* [_dbaid_release_Create.sql](#_dbaid_release_createsql)
* [dbaid.collector.exe](#dbaidcollectorexe)
* [dbaid.configg.exe](#dbaidconfiggexe)
* [dbaid.checkmk.exe](#dbaidcheckmkexe)

#### _dbaid_release_Create.sql

This script creates the DBAid management database which contains all the management procedures, monitoring logic and configuration. If you are running this script from SQL Server Management Studio, SQLCMD mode must be enabled.

#### dbaid.collector.exe

The DBAid Data Collector gathers information to be sent to a central server. The executable connects to the DBAid management database [as specified in the related .config file] to generate/retrieve data, compresses and encrypts the data returned, then [optionally as of 6.1] emails the files to a designated address.

#### dbaid.configg.exe

The Config Genie plug-in queries localhost wmi information and loads the data into the DBAid management database [dbo].[service] table. It also outputs a markdown config file into the directory Config Genie is called from. The executable takes command line arguments. e.g. `dbaid.configg.exe -server "localhost" -db "_dbaid"`. For more information about arguments, execute: `dbaid.configg.exe /?`

#### dbaid.checkmk.exe

This is a plugin designed to work with Check_MK: https://mathias-kettner.com/

The Check_MK plug-in connects to the DBAid management database and returns check information from stored procedures in the check and chart schemas. You can disable check or chart procedures in the dbo.procedure table. 

