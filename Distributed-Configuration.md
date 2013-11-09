This page is referring to OrientDB v1.6 distributed configuration. Look also at [[Replication]] and pages.

# orientdb-dserver-config.xml

To enable and configure the clustering between nodes, add and enable the **OHazelcastPlugin**.  This task is configured as a [[Server handler|DB-Server#handlers]]. The default configuration is reported below.

File **orientdb-dserver-config.xml**:
```xml
<handler class="com.orientechnologies.orient.server.hazelcast.OHazelcastPlugin">
  <parameters>
    <!-- NODE-NAME. IF NOT SET IS AUTO GENERATED THE FIRST TIME THE SERVER RUN -->
    <!-- <parameter name="nodeName" value="europe1" /> -->
    <parameter name="enabled" value="true" />
    <parameter name="configuration.db.default" value="${ORIENTDB_HOME}/config/default-distributed-db-config.json" />
    <parameter name="configuration.hazelcast" value="${ORIENTDB_HOME}/config/hazelcast.xml" />
    <parameter name="conflict.resolver.impl" value="com.orientechnologies.orient.server.distributed.conflict.ODefaultReplicationConflictResolver" />
				
    <!-- PARTITIONING STRATEGIES -->
    <parameter name="sharding.strategy.round-robin" value="com.orientechnologies.orient.server.hazelcast.sharding.strategy.ORoundRobinPartitioninStrategy" />
  </parameters>
</handler>
```
Where:
| Parameter | Description | Default value |
|-----------|-----------|-----------|
|enabled|To enable or disable the plugin: <code>true</code> to enable it, <code>false</code> to disable it.|true|
|nodeName|An optional alias identifying the current node within the cluster. When omitted, a default value is generated as node<random-long-number>, example: "node239233932932"|automatic generated|
|configuration.db.default||${ORIENTDB_HOME}/config/default-distributed-db-config.json|
|configuration.hazelcast||${ORIENTDB_HOME}/config/hazelcast.xml|
|conflict.resolver.impl||com.orientechnologies.orient.server.distributed.conflict.ODefaultReplicationConflictResolver|
|sharding.strategy.round-robin|Partition sharding strategy. By default [Round-Robin](http://en.wikipedia.org/wiki/Round-robin_scheduling) is provided. [Round-Robin](http://en.wikipedia.org/wiki/Round-robin_scheduling) means that in case of multiple partitions all the partitions are assigned in circular order|com.orientechnologies.orient.server.hazelcast.sharding.strategy.ORoundRobinPartitioninStrategy|

<tr><td><b>configuration.db.default</b></td><td>The location of a file that describes, using JSON syntax, the synchronization <a href="#default-distributed-db-configjson">configuration</a> of the various clusters in the database.</td></tr>
<tr><td><b>configuration.hazelcast</b></td><td>The location of the <a href="#hazelcast-configuration">Hazelcast configuration file</a> (<code>hazelcast.xml</code>).</td></tr>
<tr><td><b>alignment.startup</b></td><td>Specifies whether to enable periodic database alignment check on start-up.  <code>true</code> or <code>false</code>.</td></tr>
<tr><td><b>alignment.timer</b></td><td>The delay (in milliseconds) between successive database alignment checks.</td></tr>
<tr><td><b>conflict.resolver.impl</b></td><td>The fully-qualified name of a Java class responsible for resolving conflicts caused by simultaneous record updates on different cluster nodes.  The default implementation is <code>com.orientechnologies.orient.server.distributed.conflict.ODefaultReplicationConflictResolver</code>, but you can provide your own implementation of <code>OReplicationConflictResolver</code>.</td></tr>
</table>

# default-distributed-db-config.json

This is the JSON file containing the default configuration for distributed databases. OrientDB copies this file in the database's directory the first time the database goes distributed.

```json
{
  "synchronization" : true,
  "clusters" : {
    "internal" : { "synchronization" : false },
    "index" : { "synchronization" : false },
    "ODistributedConflict" : { "synchronization" : false },
    "*" : {
      "synchronization" : true,
      "master" : "$auto",
      "synch-replicas" : 1,
      "asynch-replicas" : "100%"
    }
}
```

Where:
- **synchronization**, tells if synchronization is active for current database: true or false.
- **clusters**, if the object containing the clusters' configuration as map cluster-name : cluster-configuration. <code>*</code> means all the clusters and is the cluster's default configuration.
 - **synchronization**, tells if synchronization is active for current cluster: true or false.
 - **master**, defines the master server's specifying the server's node alias (custom alias or <code><i>ip-address</i>:<i>ip-port</i></code>). The default is <code>$auto</code> which means the server is selected automatically. Use <code>$auto</code> to have a dynamic configuration where server nodes can change at run-time
 - **synch-replicas** is the number of [synchronous replicas](Replication#synchronous-mode). Synchronous replicas slows down the replication because the client waits all the synchronous replicas are updated before to send back the ACK to the client. By default is 1 that means one copy.
 - **asynch-replicas** is the number of [asynchronous replicas](Replication#asynchronous-mode). Asynchronous replicas are very fast because are sent in background from the server that acts as master. Default is 100%, meaning all the active servers minus the synchronous replicated ones are updated.

In the default configuration all the clusters are replicated but <code>internal</code>, <code>index</code> and <code>ODistributedConflict</code> (the cluster used to store conflicts). Furthermore the synchronous copy is 1 that means when the client receives the ACK the record has been successfully updated in at least 2 different servers. The remaining nodes are updated asynchronously. So if we have 5 server nodes at runtime (namely: server1, server2, server3, server4 and server5) and an update against the records #44:22 is handled by server4 as master, then the server2 (automatically selected) is updated synchronously and the other 3 servers are updated in asynchronous way.


## Distributed 2nd Level cache

To enable the 2nd level cache using the distributed intra-JVM cache, set the <code>cache.level2.impl</code> parameter to <code>com.orientechnologies.orient.server.hazelcast.OHazelcastCache</code>.

Note that this will slow down massive insertion but will improve query and lookup operations.

Example in **orientdb-dserver-config.xml** file:
```xml
    ...
    <properties>
      <!-- Uses the Hazelcast distributed cache as 2nd level cache -->
      <entry name="cache.level2.impl" value="com.orientechnologies.orient.server.hazelcast.OHazelcastCache" />
    </properties>
```

# Hazelcast configuration

A OrientDB cluster is composed by two or multiple servers that are the **nodes** of the cluster. All the server nodes that want to be part of the same cluster must to define the same group. By default "orientdb" is the group name. Look at the <code>hazelcast.xml</code> file below:
```xml
    <group>
      <name>orientdb</name>
      <password>orientdb</password>
    </group>
```

To setup the Orient server cluster across a WAN, in Amazon cloud or as point-to-point refer to the [Hazelcast documentation](http://www.hazelcast.com/docs/2.1/manual/multi_html/ch12s02.html).

*NOTE: Change the name and password of the group to prevent external nodes from joining it!*

# Misc

## Load balancing

The simplest and most powerful way to achieve load balancing seems to use some hidden (to some) properties of DNS. The trick is to create a TXT record listing the servers.

The format is:
```
v=opf<version> (s=<hostname[:<port>]> )*
```

Example of TXT record for domain **test.nuvolabase.com**:
```
v=opf1 s=s1.nuvolabase.com s=s2.nuvolabase.com:3434
```

In this way if you open a database against the URL <code>remote:test.nuvolabase.com/demo</code> the OrientDB client library will try to connect to the address **s1.nuvolabase.com** port 2424. If the connection fails, then the next address **s2.nuvolabase.com** port 3434 is tried.

To enable this feature in Java Client driver set network.binary.loadBalancing.enabled=true:

```
java ... -Dnetwork.binary.loadBalancing.enabled=true
```
or via Java code:

```
OGlobalConfiguration.NETWORK_BINARY_DNS_LOADBALANCING_ENABLED.setValue(true);
```