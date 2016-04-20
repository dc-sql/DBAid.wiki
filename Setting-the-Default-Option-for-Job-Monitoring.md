Background / Summary### 
In _DBAid a DBA can toggle a flag to enable/disable monitoring of a SQL Agent job. The first time checkmk.exe runs a job is created a record is created for that job in _DBAid.dbo.config_job. The value (0 or 1) for the flag is populated from _DBAid.dbo.static_parameters. By default, after an installation of _DBAid this value will be 1. However, there may be servers where a DBA does not want jobs to monitored, by default, when they are created.

Current State###
