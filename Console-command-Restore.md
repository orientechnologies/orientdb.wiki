Executes a restore of current opened database. The backup file is created using the [Backup Database command](Console-Command-Backup).

Look also to [Export Database](Console-Command-Export) and [Import Database](Console-Command-Import) commands.

## Syntax

```
    restore database <backup-file>
```

Where:
- *backup-file* is the backup input file path to restore

## Example ##

```
orientdb> restore database /backups/mydb.zip


Restore executed in 6,33 seconds
```


This is a command of the Orient console. To know all the commands go to [[Console-Commands|Console-Commands]].