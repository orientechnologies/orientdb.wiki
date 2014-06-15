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

## Backup with no pauses
To avoid pauses on backups, you could use Copy On Write (COS) feature some File Systems support.

1. ```cd $ORIENT_DB/bin```
1. ```./console.sh "connect plocal:../databases/demo admin admin;freeze;"```
1. ```lvcreate -L592M -s -n dbbackup /dev/ops/databases```
1. ```mkdir /mnt/ops/dbbackup```
1. ```mount /dev/ops/dbbackup /mnt/ops/dbbackup```
1. ```tar -cf /dev/rmt0 /mnt/ops/dbbackup ```
1. ```umount /mnt/ops/dbbackup```
1. ```lvremove /dev/ops/dbbackup```
1. ```./console.sh "connect plocal:../databases/demo admin admin;release;"```
1. ```tar czvf demo.tar.gz /mnt/demo```

For more information look at: http://www.tldp.org/HOWTO/LVM-HOWTO/snapshots_backup.html

## See also
- [Restore Database](Console-command-Restore)
- [Export Database](Console-command-Export)
- [Import Database](Console-command-Import)
- [[Console-Commands|Console-Commands]]
