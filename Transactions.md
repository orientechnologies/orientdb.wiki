OrientDB is an [ACID](http://en.wikipedia.org/wiki/ACID) compliant DBMS. By default no transaction is opened when you use Orient. 

In some situations transactions can improve performance, typically in the client/server scenario. If you use an Optimistic Transaction, the OrientDB engine optimizes the network transfer between the client and server, saving both CPU and bandwidth.

# Record IDs

OrientDB uses temporary [[RecordID|Concepts#recordid]]s with transaction as scope that will be transformed to finals once the transactions is successfully committed to the database. This avoid to ask for a free slot every time a client creates a record.

# Fail-over

An Orient instance can fail for several reasons:
- HW problems, such as loss of power or disk error
- SW problems, such as a Operating System crash
- Application problem, such as a bug that crashes your application that is  connected to the Orient engine.

You can use the OrientDB engine directly in the same process of your application. This gives superior performance due to the lac of inter-process communication. In this case, should your application crash (for any reason), the OrientDB Engine also crashes.

If you're using an OrientDB Server connected remotely, if your application crashes the engine continue to work, but any pending transaction owned by the client will be rolled back.

# Auto-recovery

At start-up the OrientDB Engine checks to if it is restarting from a crash. In this case, the auto-recovery phase starts which rolls back all pending transactions.

# Transaction types

## No Transaction

Default mode. Each operation is executed instantly.

Calls to <code>begin()</code>,  <code>commit()</code> and  <code>rollback()</code> have no effect.

## Optimistic Transaction

This mode uses the well known [Multi Version Control System (MVCC)](http://en.wikipedia.org/wiki/Multiversion_concurrency_control) by allowing multiple reads and writes on the same records. The integrity check is made on commit. If the record has been saved by another transaction in the interim, then a OConcurrentModificationException exception will be throw. The application can choose either to repeat the transaction or abort it.

```java
    db.open("remote:localhost:7777/petshop");
    
    try{
      db.begin(TXTYPE.OPTIMISTIC);
      ...
      // WRITE HERE YOUR TRANSACTION LOGIC
      ...
      db.commit();
    }catch( Exception e ){
      db.rollback();
    } finally{
      db.close();
    }
```

In Optimistic transaction new records take temporary [[RecordID|Concepts#recordid]]s to avoid to ask to the server a new [[RecordID|Concepts#recordid]] every time. Temporary [[RecordID|Concepts#recordid]]s have Cluster Id -1 and Cluster Position < -1. When a new transaction begun the counter is reset to -1:-2. So if you create 3 new records you'll have:
- -1:-2
- -1:-3
- -1:-4

At commit time these record temporary [[RecordID|Concepts#recordid]]s will be converted in the final ones.

## Pessimistic Transaction

This mode is not supported yet by the engine. Track [issue](http://code.google.com/p/orient/issues/detail?id=12) for more information.

# Isolation

OrientDB has different level of isolation based on the configuration. By using local, plocal and memory access everything has the highest level of isolation: **SERIALIZABLE**. By using the remote protocol it's **READ COMMITTED**.

Look at this examples:

|Sequence| Client/Thread 1 | Client/Thread 2 | Result |
|-----|-----|-------|------|
|1| Begin of Transaction |  | 
|2| read(x) |  | |
|3|  | Begin of Transaction | |
|4|  | read(x) | |
|5|  |  write(x) |  | 
|6|  |  commit |  | 
|7| read(x)  |  |  
|8| commit |  | 

At operation 7 the client 1 continues to read the same version of x read in operation 2.

|Sequence| Client/Thread 1 | Client/Thread 2 | Result |
|-----|-----|-------|------|
|1| Begin of Transaction |  | 
|2| read(x) |  | |
|3|  | Begin of Transaction | |
|4|  | read(y) | |
|5|  |  write(y) |  | 
|6|  |  commit |  | 
|7| read(y)  |  |  
|8| commit |  | 

At operation 7 the client 1 reads the version of y which was written at operation 6 by client 2. This is because it never reads y before.


## Breaking of ACID properties when using remote protocol and Commands (SQL, Gremlin, JS, etc)
Transactions are client-side only until the commit. This means that if you're using the "remote" protocol the server can't see local changes
![Transaction in Remote context](http://www.orientdb.org/images/transaction-remote.png)

In this scenario you can have different isolation levels with commands.

# Improve reliability in case of hw/sw crash

By default OrientDB, uses the Operating System's capabilities to speed up access to the underlying file system.

If you have a reliable IO system such as RAID hardware device this is not a problem. But if you run OrientDB on top of non-reliable HW (no RAID controller) or you want to reduce at the minimum database integrity problems on improvise crash of the Server machine then enable a synch for each transaction log operation.

Via JVM configuration:
```java
    java ... -Dtx.log.synch=true ...
```

or via API:
```java
    OGlobalConfiguration.TX_LOG_SYNCH.setValue(true);
```

You can also execute a synch against every single database file once transaction commit is completed.

Via JVM configuration:
```java
    java ... -Dtx.commit.synch=true ...
```
or via API:
```java
    OGlobalConfiguration.TX_COMMIT_SYNCH.setValue(true);
```

# Tuning

For further information look at [[Transaction tuning|Performance-Tuning#wise_use_of_transactions]] to know more.

# Distributed environment

Today transactions can't be distributed across multiple servers. The transaction semantic is not guarantee if the involved records come from different server nodes.