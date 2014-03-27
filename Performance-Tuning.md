This guide contains the general tips to optimize your application that use the OrientDB. Below you can find links for the specific guides different per database type used. Look at the specific guides based on the database type you're using:

- [[TinkerPop Blueprints Graph Database performance tuning|Performance-Tuning-Blueprints]]
- [[Document Database performance tuning|Performance-Tuning-Document]]
- [[Object Database performance tuning|Performance-Tuning-Object]]
- [[Native Graph Database performance tuning|Performance-Tuning-Graph]] (Deprecated)

## Configuration
To tune OrientDB look at the [[Configuration]] settings.

## Platforms
- [[Performance analysis on ZFS|http://carloprad.blogspot.it/2014/03/orientdb-on-zfs-performance-analysis.html]]

## General settings
### JVM settings

The JVM settings suggested when you run your application that uses OrientDB are:
```java
    -server -XX:+AggressiveOpts -XX:CompileThreshold=200
```
### Memory optimization

What can make the difference is the right balancing between the heap and the virtual memory used by Memory Mapping, specially on large datasets (GBs, TBs and more) where the in memory cache structures count less than raw IO.

For example if you can assign 4GB to the Java process, it could be better assigning small heap and large Virtual Memory. Rather than:

```
    java -Xmx4g ...
```
You could instead try this:
```
    java -Xmx800m -Dfile.mmap.maxMemory=3.2gb ...
```

The parameter **file.mmap.maxMemory** tells how much memory to use for the Memory Mapping at the storage level. The default value for 32-bit systems is very tiny (134 Mb) but with 32-bit architecture you have a lot of limitation and you need to pay attention to set it too large. On 64 bit systems I suggest to set it to: <code>( os tot memory - orientdb heap ) * 85%</code>. 85% should be reduced when you're running other memory expensive process on your OS.

On 64 bit systems the default value is <code>(maxOsMemory - maxProcessHeapMemory) / 2</code>.

*NOTE: If you use too much memory your system will goes in swap and the entire machine will slow down. Play with this parameter in order to find the best value for your configuration.*

### High concurrent updates

OrientDB has an optimistic concurrency control system, but on very high concurrent updates on the few records it could be more efficient locking records to avoid retries. You could synchronize the access by yourself or by using the storage API. Note that this works only with non-remote databases.

```
((OStorageEmbedded)db.getStorage()).acquireWriteLock(final ORID iRid)
((OStorageEmbedded)db.getStorage()).acquireSharedLock(final ORID iRid)
((OStorageEmbedded)db.getStorage()).releaseWriteLock(final ORID iRid)
((OStorageEmbedded)db.getStorage()).releaseSharedLock(final ORID iRid)
```

Example of usage. Writer threads:
```
try{
  ((OStorageEmbedded)db.getStorage()).acquireWriteLock(record.getIdentity());

  // DO SOMETHING
} finally {
  ((OStorageEmbedded)db.getStorage()).releaseWriteLock(record.getIdentity());
}
```

Reader threads:

```
try{
  ((OStorageEmbedded)db.getStorage()).acquireSharedLock(record.getIdentity());
  // DO SOMETHING

} finally {
  ((OStorageEmbedded)db.getStorage()).releaseSharedLock(record.getIdentity());
}
```

### File System access strategy

This is more technical. It tells to the storage engine the strategy to use when access to the file system. Previous versions always used the 0 strategy, namely uses Memory Mapping techniques for all. Mode 1 tells to use Memory Mapping but on reads only if there is room in memory, otherwise regular Java NIO file channel read will be used. The strategy 2 is more conservative since reads will use Memory Mapping only if the requested data has already been loaded in memory. The strategy 3 means use Memory Mapping until there is space in the pool, then use regular Java NIO file channel read/write. Strategy 4 means don't use Memory Mapping at all.

By default the strategy 1 is used, but feel free to test the others to know what is the best for your use case.

## Remote connections

There are many ways to improve performance when you access to the database using the remote connection.

### Fetching strategy

When you work with a remote database you've to pay attention to the [fetching strategy](Fetching-Strategies) used. By default OrientDB Client loads only the record contained in the result set. For example if a query returns 100 elements, but then you cross these elements from the client, then OrientDB client lazily loads the elements with one more network call to the server foreach missed record.

By specifying a fetch plan when you execute a command you're telling to OrientDB to prefetch the elements you know the client application will access. By specifying a complete fetch plan you could receive the entire result in _just one network call_.

For more information look at: [[Fetching-Strategies]].

### Network Connection Pool

Each client, by default, uses only one network connection to talk with the server. Multiple threads on the same client share the same network connection pool.

When you've multiple threads could be a bottleneck since a lot of time is spent on waiting for a free network connection. This is the reason why is much important to configure the network connection pool.

The configurations is very simple, just 2 parameters:

- **minPool**, is the initial size of the connection pool. The default value is configured as global parameters "client.channel.minPool" (see [parameters](#Parameters))
- **maxPool**, is the maximum size the connection pool can reach. The default value is configured as global parameters "client.channel.maxPool" (see [parameters](#Parameters))

At first connection the **minPool** is used to pre-create network connections against the server. When a client thread is asking for a connection and all the pool is busy, then it tries to create a new connection until **maxPool** is reached.

If all the pool connections are busy, then the client thread will wait for the first free connection.

Example of configuration by using database properties:
```java
    database = new ODatabaseDocumentTx("remote:localhost/demo");
    database.setProperty("minPool", 2);
    database.setProperty("maxPool", 5);
    
    database.open("admin", "admin");
```

### Enlarge timeouts

If you see a lot of messages like:
```
    WARNIGN: Connection re-acquired transparently after XXXms and Y retries: no errors will be thrown at application level 
```
means that probably default timeouts are too low and server side operation need more time to complete. It's strongly suggested you enlarge your timeout only after tried to enlarge the [Network Connection Pool](#Network_Connection_Pool). The timeout parameters to tune are:
- <code>network.lockTimeout</code>, the timeout in ms to acquire a lock against a channel. The default is 15 seconds.
- <code>network.socketTimeout</code>, the TCP/IP Socket timeout in ms. The default is 10 seconds.

## Query

### Use of indexes

The first improvement to speed up queries is to create [[Indexes|Indexes]] against the fields used in WHERE conditions. For example this query:
```sql
    SELECT FROM Profile WHERE name = 'Jay' 
```
Browses the entire "profile" cluster looking for records that satisfy the conditions. The solution is to create an index against the 'name' property with:
```sql
    CREATE INDEX profile.name UNIQUE
```

Use NOTUNIQUE instead of UNIQUE if the value is not unique.

For more complex queries like
```sql
    select * from testClass where prop1 = ? and prop2 = ?
```
Composite index should be used
```sql
    CREATE INDEX compositeIndex ON testClass (prop1, prop2) UNIQUE
```
or via Java API:
```java
    oClass.createIndex("compositeIndex", OClass.INDEX_TYPE.UNIQUE, "prop1", "prop2");
```
Moreover, because of partial match searching, this index will be used for optimizing query like 
```sql
    select * from testClass where prop1 = ?
```

For deep understanding of query optimization look at the unit test:
http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/auto/SQLSelectIndexReuseTest.java

### Right usage of the graph

OrientDB is a graph database. This means that traversing is very efficient. You can use this feature to optimize queries. A common technique is the [[Pivoting|Pivoting-With-Query]].

### Avoid use of @rid in WHERE conditions (not actual from 1.3 version)

Using **@rid** in where conditions slow down queries. Much better to use the [[RecordID|Concepts#recordid]] as target. Example:

Change this:
```sql
    SELECT FROM Profile WHERE @rid = #10:44
```
With this:
```sql
    SELECT FROM #10:44
```
Also 
```sql
    SELECT FROM Profile WHERE @rid IN [#10:44, #10:45]
```
With this:
```sql
    SELECT FROM [#10:44, #10:45]
```

## Massive Insertion

### Use the Massive Insert intent

Intents suggest to OrientDB what you're going to do. In this case you're telling to OrientDB that you're executing a massive insertion. OrientDB auto-reconfigure itself to obtain the best performance. When done you can remove the intent just setting it to null.

Example:
```java
    db.declareIntent( new OIntentMassiveInsert() );
    
    // YOUR MASSIVE INSERTION
    
    db.declareIntent( null );
```

## Massive Updates

Updates generates "holes" at Storage level because rarely the new record fits perfectly the size of the previous one. Holes are free spaces between data. Holes are recycled but an excessive number of small holes it's the same as having a highly defragmented File System: space is wasted (because small holes can't be easily recycled) and performance degrades when the database growth.

### Oversize

If you know you will update certain type of records, create a class for them and set the Oversize (default is 0) to 2 or more.

By default the OGraphVertex class has an oversize value setted at 2. If you define your own classes set this value at least at 2.

OClass myClass = getMetadata().getSchema().createClass("Car");
myClass.setOverSize(2);

## Wise use of transactions

To obtain real linear performance with OrientDB you should avoid to use [[Transactions]] as far as you can. In facts OrientDB keeps in memory all the changes until you flush it with a commit. So the bottleneck is your Heap space and the management of local transaction cache (implemented as a Map).

[[Transactions]] slow down massive inserts unless you're using a "remote" connection. In that case it speeds up all the insertion because the client/server communication happens only at commit time.

### Disable Transaction Log

If you need to group operations to speed up remote execution in a logical transaction but renouncing to the Transaction Log, just disable it by setting the property **tx.useLog** to false.

Via JVM configuration:
```
    java ... -Dtx.useLog=false ...
```
or via API:
```java
    OGlobalConfiguration.TX_USE_LOG.setValue(false);
```

*NOTE: Please note that in case of crash of the JVM the pending transaction OrientDB could not be able to rollback it.*

## Keep the database small

The smaller the database you have, the bigger are the number of records you can cache in memory. Furthermore small database means faster seek in filesystem and minor loading time from disk/network. In order to keep your database small follow the following suggestions:

### Keep field names short
OrientDB is schema-less that means field names are stored with the values too. So if you call a field "out" instead of "outVertices" you saves 8 characters, namely 8 bytes per record. Applying this to millions of records allows you to save several Megabytes.