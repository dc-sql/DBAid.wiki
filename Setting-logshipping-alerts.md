

https://msdn.microsoft.com/en-NZ/library/ms187351.aspx


###log_shipping_primary_database disable alerts
```
USE msdb
GO
EXEC master.dbo.sp_change_log_shipping_primary_database @database=N'database_name', @threshold_alert_enabled = 0;
GO
```

###log_shipping_secondary_database disable alerts
```
USE msdb
GO
EXEC master.dbo.sp_change_log_shipping_secondary_database @secondary_database = N'database_name', @threshold_alert_enabled = 0;
GO
```