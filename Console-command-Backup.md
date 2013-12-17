Executes a complete backup against the currently opened database. The backup file is compressed using the ZIP algorithm. To restore the database use the [Restore Database command](Console-Command-RestoreDatabase). Backup is much faster than (Export Database)[Console-Command-Export].

Look also to [Export Database](Console-Command-Export) and [Import Database](Console-Command-Import) commands.

## Syntax

```
    backup database <output-file>
```

Where:
- *output-file* is the output file path

## Example ##

```
orientdb> export database /backups/mydb.zip

Backuping current database to: database mydb.zip...

Backup executed in 0,52 seconds
```


This is a command of the Orient console. To know all the commands go to [[Console-Commands|Console-Commands]].