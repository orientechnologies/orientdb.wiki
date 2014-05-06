Executes a complete backup against the currently opened database. The backup file is compressed using the ZIP algorithm. To restore the database use the [Restore Database command](Console-Command-Restore). Backup is much faster than [Export Database](Console-Command-Export). Look also to [Export Database](Console-Command-Export) and [Import Database](Console-Command-Import) commands. Backup can be done automatically by enabling the [[Automatic-Backup]] Server plugin.

## Syntax

```
backup database <output-file> [-compressionLevel=<compressionLevel>] [-bufferSize=<bufferSize>]
```

Where:
- **output-file** is the output file path
- **compressionLevel** the compression level between 0 and 9. Default is 9. Since v1.7.
- **bufferSize** the compression buffer size. Default is 1MB. Since v1.7.

## Example ##

```
orientdb> backup database /backups/mydb.zip

Backuping current database to: database mydb.zip...

Backup executed in 0,52 seconds
```


This is a command of the Orient console. To know all the commands go to [[Console-Commands|Console-Commands]].