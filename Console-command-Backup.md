Executes a complete backup against the currently opened database. The backup file is compressed using the ZIP algorithm. To restore the database use the [Restore Database command](Console-Command-Restore). Backup is much faster than [Export Database](Console-Command-Export). Look also to [Export Database](Console-Command-Export) and [Import Database](Console-Command-Import) commands. Backup can be done automatically by enabling the [[Automatic-Backup]] Server plugin.

## Syntax

```
backup database <output-file> [-compressionLevel=<compressionLevel>] [-bufferSize=<bufferSize>]
```

Where:
- **output-file** is the output file path
- **compressionLevel** the compression level between 0 and 9. Default is 9. Since v1.7.
- **bufferSize** the compression buffer size. Default is 1MB. Since v1.7.

## Backup API
Backup command can be used in Java and any language on top of the JVM by using the class [ODatabaseExport](https://github.com/orientechnologies/orientdb/blob/master/core/src/main/java/com/orientechnologies/orient/core/db/tool/ODatabaseExport.java). Example:

```java
ODatabaseDocumentTx db = new ODatabaseDocumentTx("plocal:/temp/mydb");
db.open("admin", "admin");
try{
  OCommandOutputListener listener = new OCommandOutputListener() {
    @Override
    public void onMessage(String iText) {
      System.out.print(iText);
    }
  };

  ODatabaseExport export = new ODatabaseExport(db, "/temp/export", listener);
  export.exportDatabase
  export.close();
} finally {
   db.close();
}
```

## See also
- [Restore Database](Console-command-Restore)
- [Export Database](Console-command-Export)
- [Import Database](Console-command-Import)
- [[Console-Commands|Console-Commands]]
- [ODatabaseExport Java class](https://github.com/orientechnologies/orientdb/blob/master/core/src/main/java/com/orientechnologies/orient/core/db/tool/ODatabaseExport.java)

## Example ##

```sql
orientdb> backup database /backups/mydb.zip

Backuping current database to: database mydb.zip...

Backup executed in 0,52 seconds
```
