# Settings #
OrientDB can be configured in several ways. To know the current settings use the console with the [[config command|Console-Command-Config]].

To dump the OrientDB configuration you can set a parameter at JVM launch:

```java
    java -Denvironment.dumpCfgAtStartup=true ...
```

Or via API at any time:

```java
    OGlobalConfiguration.dumpConfiguration(System.out);
```

## By command line

```
java -Dcache.size=10000 -Dstorage.keepOpen=true ...
```
## By server configuration

Put in the <code>&lt;properties&gt;</code> section of the file **orientdb-server-config.xml** the entries to configure. Example:
```java
      ...
      <properties>
        <entry name="cache.size" value="10000" />
        <entry name="storage.keepOpen" value="true" />
      </properties>
      ...
```
## At run-time

```java
      OGlobalConfiguration.MVRBTREE_NODE_PAGE_SIZE.setValue(2048);
```
## Parameters ##

To know more look at the Java enum: [OGlobalConfiguration.java](http://code.google.com/p/orient/source/browse/trunk/core/src/main/java/com/orientechnologies/orient/core/config/OGlobalConfiguration.java).
<table><tbody>
  <tr><th>Area</th><th>Parameter</th><th>Default 32bit</th><th>Default 64bit</th><th>Default Server 32bit</th><th>Default Server 64bit</th><th>Allowed input</th><th>Description</th><th>Since</th></tr>
  <tr><td>Environment</td><td><code>environment.dumpCfgAtStartup</code></td><td>true</td><td>true</td><td>true</td><td>true</td><td>true or false</td><td>Dumps the configuration at application startup</td></tr>
  <tr><td>Environment</td><td><code>environment.concurrent</code></td><td>true</td><td>true</td><td>true</td><td>true</td><td>true or false</td><td>Specifies if running in multi-thread environment. Setting this to false turns off the internal lock management</td></tr>
  <tr><td>Memory</td><td><code>memory.optimizeThreshold</code></td><td>0.85</td><td>0.85</td><td>0.85</td><td>0.85</td><td>0.5-0.95</td><td>Threshold of heap memory where to start the optimization of memory usage. Deprecated since 1.0rc7 </td></tr>
  <tr><td>Storage</td><td><code>storage.keepOpen</code></td><td>true</td><td>true</td><td>true</td><td>true</td><td>true or false</td><td>Tells to the engine to not close the storage when a database is closed. Storages will be closed when the process will shutdown </td></tr>
  <tr><td>Storage</td><td><code>storage.record.lockTimeout</code></td><td>5000</td><td>5000</td><td>5000</td><td>5000</td><td>0-N</td><td>Maximum timeout in milliseconds to lock a shared record </td></tr>
  <tr><td>Cache</td><td><code>cache.level1.enabled</code></td><td>true</td><td>true</td><td>false</td><td>false</td><td>true or false</td><td>Uses the level-1 cache</td></tr>
  <tr><td>Cache</td><td><code>cache.level1.size</code></td><td>-1</td><td>-1</td><td>0</td><td>0</td><td>-1 - N</td><td>Size of the Level-1 cache in terms of record entries. -1 means no limit but when the free Memory Heap is low then cache entries are freed</td></tr>
  <tr><td>Cache</td><td><code>cache.level2.enabled</code></td><td>true</td><td>true</td><td>false</td><td>false</td><td>true or false</td><td>Uses the level-2 cache</td></tr>
  <tr><td>Cache</td><td><code>cache.level2.size</code></td><td>-1</td><td>-1</td><td>0</td><td>0</td><td>-1 - N</td><td>Size of the Level-2 cache in terms of record entries. -1 means no limit but when the free Memory Heap is low then cache entries are freed</td></tr>
  <tr><td>Database</td><td><code>db.mvcc</code></td><td>true</td><td>true</td><td>true</td><td>true</td><td>true or false</td><td>Enable Multi Version Control Checking (MVCC) or not</td></tr>
  <tr><td>Database</td><td><code>object.saveOnlyDirty</code></td><td>false</td><td>false</td><td>false</td><td>false</td><td>true or false</td><td>Object Database saves only object bound to dirty records</td></tr>
  <tr><td>Database</td><td><code>nonTX.recordUpdate.synch</code></td><td>false</td><td>false</td><td>false</td><td>false</td><td>true or false</td><td>Executes a synch against the file-system at every record operation. This slows down records updates but guarantee reliability on unreliable drives</td></tr>
  <tr><td>Transaction</td><td><code>tx.useLog</code></td><td>true</td><td>true</td><td>true</td><td>true</td><td>true or false</td><td>Transactions use log file to store temporary data to being rollbacked in case of crash</td></tr>
  <tr><td>Transaction</td><td><code>tx.log.fileType</code></td><td>classic</td><td>classic</td><td>classic</td><td>classic</td><td>'classic' or 'mmap'</td><td>File type to handle transaction logs: mmap or classic</td></tr>
  <tr><td>Transaction</td><td><code>tx.log.synch</code></td><td>false</td><td>false</td><td>false</td><td>false</td><td>true or false</td><td>Executes a synch against the file-system for each log entry. This slows down transactions but guarantee transaction reliability on non-reliable drives</td></tr>
  <tr><td>Transaction</td><td><code>tx.commit.synch</code></td><td>false</td><td>false</td><td>true</td><td>true</td><td>true or false</td><td>Synchronizes the storage after transaction commit (see [Disable the disk synch](#Disable_the_disk_synch))</td></tr>
  <tr><td>[[TinkerPop Blueprints|Graph-Database-Tinkerpop]]</td><td><code>blueprints.graph.txMode</code></td><td>0</td><td>0</td><td>0</td><td>0</td><td>0 or 1</td><td>Transaction mode used in [[TinkerPop Blueprints|Graph-Database-Tinkerpop]] implementation. 0 = Automatic (default), 1 = Manual</td></tr>
  <tr><td>Index</td><td><code>index.auto.rebuildAfterNotSoftClose</code></td><td>true</td><td>true</td><td>true</td><td>true</td><td>Auto rebuild all automatic indexes after upon database open when wasn't closed propertly</td><td>1.3.0</td></tr>
  <tr><td>MVRB Tree (index and dictionary)</td><td><code>mvrbtree.lazyUpdates</code></td><td>20000</td><td>20000</td><td>1</td><td>1</td><td>-1=Auto, 0=always lazy until express lazySave() is called by application, 1=No lazy, commit at each change. >1=Commit at every X changes</td><td>Configure the MVRB Trees (indexes and dictionaries) as buffered or not</td></tr>
  <tr><td>MVRB Tree (index and dictionary)</td><td><code>mvrbtree.nodePageSize</code></td><td>128</td><td>128</td><td>128</td><td>128</td><td>63-65535</td><td>Page size of each single node. 1,024 means that 1,024 entries can be stored inside a node</td></tr>
  <tr><td>MVRB Tree (index and dictionary)</td><td><code>mvrbtree.loadFactor</code></td><td>0.7f</td><td>0.7f</td><td>0.7f</td><td>0.7f</td><td>0.1-0.9</td><td>HashMap load factor</td></tr>
  <tr><td>MVRB Tree (index and dictionary)</td><td><code>mvrbtree.optimizeThreshold</code></td><td>200000</td><td>200000</td><td>200000</td><td>200000</td><td>10-N</td><td>Auto optimize the MVRB Tree every X operations as get, put and remove. -1=Auto (default)</td></tr>
  <tr><td>MVRB Tree (index and dictionary)</td><td><code>mvrbtree.entryPoints</code></td><td>16</td><td>16</td><td>16</td><td>16</td><td>1-200</td><td>Number of entry points to start searching entries</td></tr>
  <tr><td>MVRB Tree (index and dictionary)</td><td><code>mvrbtree.optimizeEntryPointsFactor</code></td><td>1.0f</td><td>1.0f</td><td>1.0f</td><td>1.0f</td><td>0.1-N</td><td> Multiplicand factor to apply to entry-points list (parameter <code>mvrbtree.entrypoints</code>) to determine if needs of optimization</td></tr>
  <tr><td>MVRB Tree RIDs (index and dictionary)</td><td><code>mvrbtree.ridBinaryThreshold</code></td><td>8</td><td>8</td><td>8</td><td>8</td><td>-1 - N</td><td>Valid for set of rids. It's the threshold as number of entries to use the binary streaming instead of classic string streaming. -1 means never use binary streaming</td></tr>
  <tr><td>MVRB Tree RIDs (index and dictionary)</td><td><code>mvrbtree.ridNodePageSize</code></td><td>16</td><td>16</td><td>16</td><td>16</td><td>4 - N</td><td>Page size of each treeset node. 16 means that 16 entries can be stored inside each node</td></tr>
  <tr><td>MVRB Tree RIDs (index and dictionary)</td><td><code>mvrbtree.ridNodeSaveMemory</code></td><td>False</td><td>False</td><td>False</td><td>False</td><td>true or false</td><td>Save memory usage by avoid keeping RIDs in memory but creating them at every access</td></tr>
  <tr><td>Lazy Collections</td><td><code>lazyset.workOnStream</code></td><td>true</td><td>true</td><td>false</td><td>false</td><td>true or false</td><td>Work directly on streamed buffer to reduce memory footprint and improve performance</td></tr>
  <tr><td>File (I/O)</td><td><code>file.lock</code></td><td>false</td><td>false</td><td>false</td><td>false</td><td>true or false</td><td>Locks the used files so other process can't modify them</td></tr>
  <tr><td>File (I/O)</td><td><code>file.defrag.strategy</code></td><td>0</td><td>0</td><td>0</td><td>0</td><td>0,1</td><td>Strategy to recycle free space. 0=recycles the first hole with enough size (default): fast, 1=recycles the best hole: better usage of space but slower</td></tr>
  <tr><td>File (I/O)</td><td><code>file.defrag.holeMaxDistance</code></td><td>32768 (32Kb)</td><td>32768 (32Kb)</td><td>32768 (32Kb)</td><td>32768 (32Kb)</td><td>8K-N</td><td>Max distance in bytes between holes to execute the defrag of them. Set it to -1 to use dynamic size. Pay attention that is db is huge, then moving blocks to defrag could be expensive</td></tr>
  <tr><td>File (I/O)</td><td><code>file.mmap.useOldManager</code></td><td>false</td><td>false</td><td>false</td><td>false</td><td>true or false</td><td>Manager that will be used to handle mmap files. true = USE OLD MANAGER, false = USE NEW MANAGER</td></tr>
  <tr><td>File (I/O)</td><td><code>file.mmap.lockMemory</code></td><td>true</td><td>true</td><td>true</td><td>true</td><td>true or false</td><td>When using new map manager this parameter specify prevent memory swap or not. true = LOCK MEMORY, false = NOT LOCK MEMORY(If you want this parameter take effect you need to have Orient Native OS jar in class path)</td></tr>
  <tr><td>File (I/O)</td><td><code>file.mmap.strategy</code></td><td>0</td><td>0</td><td>0</td><td>0</td><td>0-4</td><td>Strategy to use with memory mapped files. 0 = USE MMAP ALWAYS, 1 = USE MMAP ON WRITES OR ON READ JUST WHEN THE BLOCK POOL IS FREE, 2 = USE MMAP ON WRITES OR ON READ JUST WHEN THE BLOCK IS ALREADY AVAILABLE, 3 = USE MMAP ONLY IF BLOCK IS ALREADY AVAILABLE, 4=NEVER USE MMAP</td></tr>
  <tr><td>File (I/O)</td><td><code>file.mmap.blockSize</code></td><td>1048576 (1Mb)</td><td>1048576 (1Mb)</td><td>1048576 (1Mb)</td><td>1048576 (1Mb)</td><td>10k-N</td><td>Size of the memory mapped block(this property takes effect only if file.mmap.useOldManager is set up to true)</td></tr>
  <tr><td>File (I/O)</td><td><code>file.mmap.bufferSize</code></td><td>8192 (8Kb)</td><td>8192 (8Kb)</td><td>8192 (8Kb)</td><td>8192 (8Kb)</td><td>1K-N</td><td>Size of the buffer for direct access to the file through the channel(this property takes effect only if file.mmap.useOldManager is set up to true)</td></tr>
  <tr><td>File (I/O)</td><td><code>file.mmap.maxMemory</code></td><td>134217728 (134Mb)</td><td>(maxOsMemory - maxProcessHeapMemory) / 2</td><td>134217728 (134Mb)</td><td>(maxOsMemory - maxProcessHeapMemory) / 2</td><td>100000-the maximum allowed by OS</td><td>Max memory allocable by memory mapping manager. Note that on 32bit OS the limit is to 2Gb but can change to OS by OS(this property takes effect only if file.mmap.useOldManager is set up to true)</td></tr>
  <tr><td>File (I/O)</td><td><code>file.mmap.overlapStrategy</code></td><td>2</td><td>2</td><td>2</td><td>2</td><td>0-2</td><td>Strategy when a request overlap in-memory buffers: 0 = Use the channel access, 1 = force the in memory buffer and use the channel access, 2 = always create an overlapped in-memory buffer (default) (this property takes effect only if file.mmap.useOldManager is set up to true)</td></tr>
  <tr><td>File (I/O)</td><td><code>file.mmap.forceDelay</code></td><td>500 (0.5sec)</td><td>500 (0.5sec)</td><td>500 (0.5sec)</td><td>500 (0.5sec)</td><td>100-5000</td><td>Delay time in ms to wait for another force flush of the memory mapped block to the disk</td></tr>
  <tr><td>File (I/O)</td><td><code>file.mmap.forceRetry</code></td><td>20</td><td>20</td><td>20</td><td>20</td><td>0-N</td><td>Number of times the memory mapped block will try to flush to the disk</td></tr>
  <tr><td>JNA</td><td><code>jna.disable.system.library</code></td><td>true</td><td>true</td><td>true</td><td>true</td><td>true or false</td><td>This property disable to using JNA installed in your system. And use JNA bundled with database.</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.socketBufferSize</code></td><td>32768</td><td>32768</td><td>32768</td><td>32768</td><td>8K-N</td><td>TCP/IP Socket buffer size</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.lockTimeout</code></td><td>15000 (15secs)</td><td>15000 (15secs)</td><td>15000 (15secs)</td><td>15000 (15secs)</td><td>0-N</td><td>Timeout in ms to acquire a lock against a channel, 0=no timeout</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.socketTimeout</code></td><td>10000 (10secs)</td><td>10000 (10secs)</td><td>10000 (10secs)</td><td>10000 (10secs)</td><td>0-N</td><td>TCP/IP Socket timeout in ms, 0=no timeout</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.retry</code></td><td>5</td><td>5</td><td>5</td><td>5</td><td>0-N</td><td>Number of times the client connection retries to connect to the server in case of failure</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.retryDelay</code></td><td>500 (0.5sec)</td><td>500 (0.5sec)</td><td>500 (0.5sec)</td><td>500 (0.5sec)</td><td>1-N</td><td>Number of ms the client wait to reconnect to the server in case of failure</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.binary.maxLength</code></td><td>100000 (100Kb)</td><td>100000 (100Kb)</td><td>100000 (100Kb)</td><td>100000 (100Kb)</td><td>1K-N</td><td>TCP/IP max content length in bytes of BINARY requests</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.binary.readResponse.maxTime</code></td><td>30</td><td>30</td><td>30</td><td>30</td><td>0-N</td><td>Maximum time (in seconds) to wait until response will be read. Otherwise response will be dropped from chanel</td><td>1.0rc9</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.binary.debug</code></td><td>false</td><td>false</td><td>false</td><td>false</td><td>true or false</td><td>Debug mode: print all the incoming data on binary channel</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.http.maxLength</code></td><td>100000 (100Kb)</td><td>100000 (100Kb)</td><td>100000 (100Kb)</td><td>100000 (100Kb)</td><td>1000-N</td><td>TCP/IP max content length in bytes of HTTP requests</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.http.charset</code></td><td>utf-8</td><td>utf-8</td><td>utf-8</td><td>utf-8</td><td>Supported HTTP charsets</td><td>Http response charset</td></tr>
  <tr><td>Networking (I/O)</td><td><code>network.http.sessionExpireTimeout</code></td><td>300 (5min)</td><td>300 (5min)</td><td>300 (5min)</td><td>300 (5min)</td><td>0-N</td><td>Timeout to consider a http session expired in seconds</td></tr>
  <tr><td>[[Profiler]]</td><td><code>profiler.enabled</code></td><td>false</td><td>false</td><td>false</td><td>false</td><td>true or false</td><td>Enable the recording of statistics and counters</td></tr>
  <tr><td>[[Profiler]]</td><td><code>profiler.autoDump.interval</code></td><td>0</td><td>0</td><td>0</td><td>0</td><td>0=inactive >0=time in seconds</td><td>Dumps the profiler values at regular intervals. Time is expressed in seconds</td><td>1.0rc8</td></tr>
  <tr><td>[[Profiler]]</td><td><code>profiler.autoDump.reset</code></td><td>true</td><td>true</td><td>true</td><td>true</td><td>true or false</td><td>Resets the profiler at every auto dump</td><td>1.0rc8</td></tr>
  <tr><td>[[Profiler]]</td><td><code>profiler.config</code></td><td>null</td><td>null</td><td>null</td><td>null</td><td>String with 3 values separated by comma with the format: <code>&lt;seconds-for-snapshot&gt;,&lt;archive-snapshot-size&gt;,&lt;summary-size&gt;</code></td><td>Configure the profiler</td><td>1.2.0</td></tr>
  <tr><td>Log</td><td><code>log.console.level</code></td><td>info</td><td>info</td><td>info</td><td>info</td><td>fine, info, warn, error</td><td>Console's logging level</td></tr>
  <tr><td>Log</td><td><code>log.file.level</code></td><td>fine</td><td>fine</td><td>fine</td><td>fine</td><td>fine, info, warn, error</td><td>File's logging level</td></tr>
  <tr><td>Client</td><td><code>client.channel.minPool</code></td><td>1</td><td>1</td><td>1</td><td>1</td><td>1-N</td><td>Minimum size of the channel pool</td></tr>
  <tr><td>Client</td><td><code>client.channel.maxPool</code></td><td>5</td><td>5</td><td>5</td><td>5</td><td>1-N</td><td>maximum size of the channel pool</td></tr>
  <tr><td>Server</td><td><code>server.channel.cleanDelay</code></td><td>5000</td><td>5000</td><td>5000</td><td>5000</td><td>0-N</td><td>Time in ms of delay to check pending closed connections</td><td>1.0</td></tr>
  <tr><td>Server</td><td><code>server.log.dumpClientExceptionLevel</code></td><td>FINE</td><td>FINE</td><td>FINE</td><td>FINE</td><td>OFF, FINE, CONFIG, INFO, WARNING, SEVERE</td><td>Logs client exceptions. Use any level supported by Java java.util.logging.Level class</td><td>1.0</td></tr>
  <tr><td>Server</td><td><code>server.log.dumpClientExceptionFullStackTrace</code></td><td>false</td><td>false</td><td>false</td><td>false</td><td>true or false</td><td>Dumps the full stack trace of the exception to sent to the client</td><td>1.0</td></tr>
  <tr><td>Server</td><td><code>server.cache.staticFile</code></td><td>false</td><td>false</td><td>false</td><td>false</td><td>true or false</td><td>Cache static resources after loaded. It was <code>server.cache.file.static</code> before 1.0</td></tr>
  <tr><td>Distributed cluster</td><td><code>distributed.async.timeDelay</code></td><td>0</td><td>0</td><td>0</td><td>0</td><td>0-N</td><td>Delay time (in ms) of synchronization with slave nodes. 0 means early synchronization</td></tr>
  <tr><td>Distributed cluster</td><td><code>distributed.sync.maxRecordsBuffer</code></td><td>100</td><td>100</td><td>100</td><td>100</td><td>0-10000</td><td>Maximum number of records to buffer before to send to the slave nodes</td></tr>
</tbody></table>

*NOTE: On 64-bit systems you have not the limitation of 32-bit systems with memory.*


# Storage configuration #
OrientDB allows to change the storage configuration. Even though this will be supported with high level commands now it's pretty "internal" using Java API.

To get the storage configuration get it from the current database:

    OStorageConfiguration cfg = db.getStorage().getConfiguration();

Look at OStorageConfiguration to discover all the properties you can change. To change the configuration of a cluster get it by id;

    OStoragePhysicalClusterConfigurationLocal clusterCfg = ( (OStoragePhysicalClusterConfigurationLocal) cfg.clusters.get(3) );

To change the default settings for new clusters get the file template object. In this example we change the initial file size from 500Kb (the default one) to 10Kb:

    OStorageSegmentConfiguration defaultCfg = ( (OStorageSegmentConfiguration) cfg. fileTemplate );
    defaultCfg.fileStartSize = "10Kb";

After changes call the .update() against the OStorageConfiguration object:

    cfg.update();
