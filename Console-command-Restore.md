Executes a restore of current opened database. The backup file is created using the [Backup Database command](Console-Command-Backup). Look also to [Export Database](Console-Command-Export) and [Import Database](Console-Command-Import) commands.

## Syntax

```sql
restore database <backup-file>
```

Where:
- *backup-file* is the backup input file path to restore

## See also
- [Backup Database](Console-command-Backup)
- [Export Database](Console-command-Export)
- [Import Database](Console-command-Import)
- [[Console-Commands|Console-Commands]]

## Example ##

```
orientdb> restore database /backups/mydb.zip


Restore executed in 6,33 seconds
```