# Taking an ad hoc backup
By default, the directory and file name is not set. If you want an alternative location for your backup, then add and set the @Directory parameter.

Also, for ad hoc backups, consider:
  # using the @CopyOnly parameter (set to N'Y').
  # how much space is left on the backup directory.
# Will ad hoc backups be purged by the backup job or stored procedure?
The job/procedure will only purge backups that are in the directory set in the @Directory parameter (and older than the threshold set in @CleanupTime). 

If the @Directory parameter was not set, then the procedure will use default backup directory for the SQL Server instance. Backups in the default directory (that are older than the threshold set in @CleanupTime) would, in that case, be purged.

# Related Documention
For more details on scheduled backups and the [maintenance].[database_backup], check [this page](https://github.com/dc-sql/DBAid/wiki/Scheduled-Backups).
