## Introduction
This is useful for determining what parts (if any) of a database are being written to.  It works by examining the `sys.dm_db_index_usage_stats` DMV which stores usage stats since the last server restart.

## Usage
`Get-LastUpdatedTablesForDatabase -instance . -Database DBA | ft`

This will look at the DBA database on the local instance and uses the PowerShell Format-Table cmdlet to format the output for us.

Example output follows:
![](https://github.com/MikeyMing/powershell-sql/blob/master/Get-LastUpdatedTablesForDatabase.PNG)
`TableName           user_updates userSeeks UserScans UserLookups LastUpdate          StartupTime        
---------           ------------ --------- --------- ----------- ----------          -----------        
CaptureLogins               3224         0         5           0 06/12/2019 13:36:45 06/12/2019 07:37:25
CaptureLogins               3224         0         0           0 06/12/2019 13:36:45 06/12/2019 07:37:25
Log                           63         0         1           0 06/12/2019 11:21:57 06/12/2019 07:37:25
DatabaseLastUpdates            0         0        13           0                     06/12/2019 07:37:25
Databases                      0         0        13           0                     06/12/2019 07:37:25
SQLInstances                   0         0       230           0                     06/12/2019 07:37:25`

Here we can see that the `CaptureLogins` and `Log` table are being written to, at least since the server was last restarted as these all have non-zero values in the `user_updates` and `LastUpdate` columns.

We need to be careful about drawing any conclusions from the Seeks and Updates columns, as these may be coming from housekeeping jobs, although a very high number is usually indicative of user access.

