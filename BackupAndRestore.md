This routine will take a copy of a database from the source server and restore it onto the specified destination server.  

It will check all requirements before hand so that the operation can be done in one command and any errors will most likely be flagged straight away rather than for example when the target is being restored.

Some of the checks that are done are
* checks space on the target drive
* Checks if the required TDE certificate is installed on the target server
* checks that the target server is not a lower version than the source server, and that the versions are not too far apart to allow a restore
* Checks if the specified database is part of an AlwaysOn group
* Checks that the database does not exist if the CreateDatabase parameter is not set to true

It will then continue to restore the database.  The parameters relevant to this stage are as follows
* -SourceInstance, -SourceDatabase, -TargetInstance and -TargetDatabase provide the details for source and target databases
* -Differential allows 
* -CopyOnly This will mark the backup as copy only, so differentials are not affected.  This is the default
* -WaitForManualRestore  Thjis will allow the user to benefit from the automation of the script, but allow a BAK file location to be supplied
* -DontCheckSpace This skips the space check on the target instance.  It is useful for testing


Some configurations are then applied

* it will set the owner, depending on the value of the -RetainOwnerName parameter
* It will run a DBCC check, unless the -NoDBCC parameter is supplied
* If -CopyUserRoles is specified, it will reinstate any roles that were the target database before it was refreshed from the source
* If -CreateLoginsIfTheyDoNotExist is specified, it will create any required logins for that database from the source instance
* If -ChangeCollation parameter is specified, it will change the collation of any objects that do not match the collation specified
* If -ShrinkLog is specified, it will shrink the log on the target database
* If -UpdateStats is specified, it will run stats update on target
* It will run any script specified in the -ScriptToRunOnTarget parameter
