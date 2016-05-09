### Background / Summary
In _DBAid, a DBA can toggle a flag to enable/disable monitoring of a SQL Agent job. The first time checkmk.exe runs after a job is created, a record is created for that job in [_dbaid].[dbo].[config_job]. The value (0 or 1) for the flag is populated from [_dbaid].[dbo].[static_parameters]. After an installation of _DBAid this value will be 1, by default. However, there may be servers where a DBA does not want jobs to monitored, by default, when they are created.

### Current State
* Is monitoring enabled or disabled for a particular job?

This query checks if a job named **Run Package** has monitoring enabled or disabled. A value of 0 = disabled. A value of 1 = enabled.

    SELECT is_enabled 
    FROM [_dbaid].[dbo].[config_job] 
    WHERE [job_name] = 'Run Package';

* Will jobs be monitored, by default, when they are created?

This query checks if jobs will be monitored, by default, when they are created. A value of 0 = monitoring of new jobs will be disabled. A value of 1 = monitoring of new jobs will be enabled.

    SELECT [value] 
    FROM [_dbaid].[dbo].[static_parameters] 
    WHERE [name] = 'DEFAULT_JOB_ENABLED';

### Altering the Default Behaviour
* How do I set _DBAid to NOT monitor jobs, by default, when they are created?

This statement sets the default behaviour to "do not monitor":

    USE [_dbaid]
    GO
    
    DISABLE TRIGGER [trg_stop_ddl_modification] ON DATABASE;
    DISABLE TRIGGER [trg_stop_staticparameter_change] ON [dbo].[static_parameters];
    
    UPDATE [_dbaid].[dbo].[static_parameters]
    SET [value] = 0
    WHERE name = 'DEFAULT_JOB_ENABLED';

    ENABLE TRIGGER [trg_stop_staticparameter_change] ON [dbo].[static_parameters];
    ENABLE TRIGGER [trg_stop_ddl_modification] ON DATABASE;

N.B. Take note of additional commands to disable and enable the triggers before and after the UPDATE.

* How do I set _DBAid to monitor jobs, by default, when they are created?

This statement sets the default behaviour to "monitor":

    USE [_dbaid]
    GO
    
    DISABLE TRIGGER [trg_stop_ddl_modification] ON DATABASE;
    DISABLE TRIGGER [trg_stop_staticparameter_change] ON [dbo].[static_parameters];
    
    UPDATE [_dbaid].[dbo].[static_parameters]
    SET [value] = 1 
    WHERE name = 'DEFAULT_JOB_ENABLED';

    ENABLE TRIGGER [trg_stop_staticparameter_change] ON [dbo].[static_parameters];
    ENABLE TRIGGER [trg_stop_ddl_modification] ON DATABASE;

N.B. Take note of additional commands to disable and enable the triggers before and after the UPDATE.