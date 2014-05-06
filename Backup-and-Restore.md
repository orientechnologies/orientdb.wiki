OrientDB supports backup and restore operations like any RDBMS. 

Backup executes a complete backup against the currently opened database. The backup file is compressed using the ZIP algorithm. To restore the database use the [Restore Database command](Console-Command-Restore). Backup is much faster than [Export Database](Console-Command-Export). Look also to [Export Database](Console-Command-Export) and [Import Database](Console-Command-Import) commands. Backup can be done automatically by enabling the [[Automatic-Backup]] Server plugin.

## When to use backup and when export?
Backup does a consistent copy of database, all further write operations are locked waiting to finish it. The database is in read-only mode during backup operation. If you need an read/write database during backup setup a distributed cluster of nodes.

Export, instead, doesn't lock the database and allow concurrent writes during the export process. This means the exported database could have changes executed during the export.

## Backup Example

```sql
orientdb> backup database /backups/mydb.zip

Backuping current database to: database mydb.zip...

Backup executed in 0,52 seconds
```

## Restore Example

```
orientdb> restore database /backups/mydb.zip

Restore executed in 6,33 seconds
```

## See also
- [Restore Database](Console-command-Restore)
- [Export Database](Console-command-Export)
- [Import Database](Console-command-Import)
- [[Console-Commands|Console-Commands]]
