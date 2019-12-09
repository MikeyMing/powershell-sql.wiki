This routine will take a copy of a database from the source server and restore it onto the specified destination server.  This is a very common requirement for a DBA and is a manualy intensive process that ought to include a lot of checks and configurations to the restored database.  A common source of frustration is when performing a backup and restore the process fails due to  

It will check all requirements before hand so that the operation can be done in one command and any errors will most likely be flagged straight away rather than for example when the target is being restored.

Some of the checks that are done are
* checks space on the target drive
* Checks if the required TDE certificate is installed on the target server
* checks that the target server is not a lower version than the source server, and that the versions are not too far apart to allow a restore
* Checks if the specified database is part of an AlwaysOn group
* Checks that the database does not exist if the CreateDatabase parameter is not set to true

It will then continue to restore the database.  The parameters relevant to this stage are as follows
* -SourceInstance, -SourceDatabase, -TargetInstance and -TargetDatabase provide the details for source and target databases (required)
* -BackupLocation  This is an area on the network which is accessible to both source and target instances where the backup files are created and restored from. (required)
* -CompatabilityLevel  One of ('SetLatest','Retain','100','110','120','130','140') where 'SetLatest' will set to the latest available on the target server, and 'Retain' will preserve the value from the source server.  (required)
* -RecoveryModel One of ('SIMPLE','FULL','Retain') where 'Retain' will copy the value from the source database (required)
* -BatchMode  This allows the script to continue silently without any prompts.
* -Differential allows a backup to be applied with the NORECOVERY option so that a differential backup can then be applied to update any changes.  This is useful when migrating large databases and minimising the downtime on the source server.
* -CopyOnly This will mark the backup as copy only, so differentials are not affected.  This is the default
* -WaitForManualRestore  This will allow the user to benefit from the automation of the script, but allow a BAK file location to be supplied
* -DontCheckSpace This skips the space check on the target instance.  It is useful for testing
* -IntermediateInstance If specified, the database will be copied to the instance specified before being subsequently backed up again and restored onto the target instance.  This is useful when migrating from a source version that is too far behind the target instance version and a direct upgrade path is not supported
-DontBackupTargetInstance By default the script will take a backup of the target database concurrently with the source database.
* -MarkAsRetain Will label the backup filename to include the word 'retain'  This would be useful when doing a migration so that a final archive from the source system is not removed (a check for the word 'retain' could be made in the removal script)

Some configurations are then applied

* It will set the owner, depending on the value of the -RetainOwnerName parameter
* It will rename the files according to the target database name.  It will do this by finding the common part of the name, e.g. if source database is call dbProd with datafile dbprod.mdf then target database with name dbDev will have a datafile called dbDev.mdf.  The location of the files is based on the default paths on the instance.
* It will run a DBCC check, unless the -NoDBCC parameter is supplied
* If -CopyUserRoles is specified, it will reinstate any roles that were the target database before it was refreshed from the source
* If -CreateLoginsIfTheyDoNotExist is specified, it will create any required logins for that database from the source instance
* If -ChangeCollation parameter is specified, it will change the collation of any objects that do not match the collation specified
* If -ShrinkLog is specified, it will shrink the log on the target database
* If -UpdateStats is specified, it will run stats update on target
* It will run any script specified in the -ScriptToRunOnTarget parameter
* It will apply the value of the Trutworthy bit from the source instance
