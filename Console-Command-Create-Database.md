## Syntax

```sql
create database <database-url> <user> <password> <storage-type> [<db-type>]
```

Where:

- *database-url*   The url of the database to create in the format '<code>&lt;mode&gt;:&lt;path&gt;</code>'
- *user*           with local database is the database's user name ('admin' by default), in remote database is the Server's administrator name
- *password*       with local database is the server's password, ('admin' by default) in remote database is the Server's administrator password
- *storage-type*   The type of the storage between 'plocal' or 'local' for disk-based database and 'memory' for in memory only database. Look at [Storage types](Concepts#storage).
- *db-type*        Optional, is the database type between "graph" (the default) and "document"

## See also
- [[Console Command Drop Database]]
- [[SQL Alter Database]]

## Example: create a local database

```
> create database plocal:/usr/local/orient/databases/demo/demo admin admin plocal

Creating database [plocal:/usr/local/orient/databases/demo/demo]...
Connecting to database [plocal:/usr/local/orient/databases/demo/demo]...OK
Database created successfully.

Current database is: plocal:/usr/local/orient/databases/demo/demo
```


## Example: create a remote database

```sql
> create database remote:localhost/trick root E30DD873203AAA245952278B4306D94E423CF91D569881B7CAD7D0B6D1A20CE9 plocal

Creating database [remote:localhost/trick ]...
Connecting to database [remote:localhost/trick ]...OK
Database created successfully.

Current database is: remote:localhost/trick 
```

## Create a static database into the server configuration

To create a static database to use it from the server look at: [Server pre-configured storages](DB-Server#storages).

This is a command of the Orient console. To know all the commands go to [[Console-Commands|Console-Commands]].