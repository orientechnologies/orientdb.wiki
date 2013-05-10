[[Previous (Working with graphs)|Tutorial:-working-with-graphs]]     -      [[Next - (Coming soon)|Tutorial:-Booo]]

OrientDB can run in a [[Distributed Architecture|Distributed-Architecture]] by sharing a database across multiple server instances.

Start a distributed server by launching the **dserver.sh** (or dserver.bat) instead of server.sh:

    > cd bin
    > ./dserver.sh
    
    2013-05-11 00:34:49:381 INFO Loading configuration from: config/orientdb-dserver-config.xml...
    2013-05-11 00:34:49:554 INFO Profiler is recording metrics with configuration: 0,0,0 [OJVMProfiler]
    2013-05-11 00:34:49:555 INFO OrientDB Server v1.4.0-SNAPSHOT (build 142) is starting up... [OServer]
    2013-05-11 00:34:50:151 INFO -> Loaded memory database 'temp' [OServer]
    2013-05-11 00:34:50:181 INFO Listening binary connections on 0.0.0.0:2424 [OServerNetworkListener]
    2013-05-11 00:34:50:182 INFO Listening http connections on 0.0.0.0:2480 [OServerNetworkListener]
    2013-05-11 00:34:50:187 INFO Installing GREMLIN language v.2.4.0-SNAPSHOT [OGraphServerHandler]

Note the configuration file isn't orientdb-server-config.xml but the distributed version of it: **orientdb-dserver-config.xml**. This file contains the *OHazelcastPlugin* plugin with the default configuration:

    <!-- CLUSTER PLUGIN, TO TURN ON SET THE 'ENABLED' PARAMETER TO 'true' -->
    <handler class="com.orientechnologies.orient.server.hazelcast.OHazelcastPlugin">
    <parameters>
        <!-- <parameter name="alias" value="europe1" /> -->
        <parameter name="enabled" value="true" />
        <parameter name="configuration.db.default" value="${ORIENTDB_HOME}/config/default-distributed-db-config.json" />
        <parameter name="configuration.hazelcast" value="${ORIENTDB_HOME}/config/hazelcast.xml" />
        <parameter name="alignment.startup" value="true" />
        <parameter name="alignment.timer" value="120000" />
        <parameter name="conflict.resolver.impl" value="com.orientechnologies.orient.server.distributed.conflict.ODefaultReplicationConflictResolver" />
      </parameters>
    </handler>

The rest of the server startup log is below:

    2013-05-11 00:34:50:211 INFO Configuring Hazelcast from 'config/hazelcast.xml'. [FileSystemXmlConfig]
    2013-05-11 00:34:50:390 INFO [10.37.129.2]:2434 [orientdb] Hazelcast Community Edition 2.1.2 (20120530) starting at Address[10.37.129.2]:2434 [system]
    2013-05-11 00:34:50:390 INFO [10.37.129.2]:2434 [orientdb] Copyright (C) 2008-2012 Hazelcast.com [system]
    2013-05-11 00:34:50:401 INFO [10.37.129.2]:2434 [orientdb] Address[10.37.129.2]:2434 is STARTING [LifecycleServiceImpl]
    2013-05-11 00:34:52:633 INFO [10.37.129.2]:2434 [orientdb]
    Members [1] {
    	Member [10.37.129.2]:2434 this
    }
     [MulticastJoiner]
    2013-05-11 00:34:52:645 INFO [10.37.129.2]:2434 [orientdb] Address[10.37.129.2]:2434 is STARTED [LifecycleServiceImpl]
    2013-05-11 00:34:52:646 WARN DISTRIBUTED <> opening database demo... [OHazelcastPlugin]
    2013-05-11 00:34:52:648 WARN DISTRIBUTED Initializing storage 'demo' [OStorageSynchronizer]
    2013-05-11 00:34:52:935 WARN DISTRIBUTED <> opening database tinkerpop... [OHazelcastPlugin]
    2013-05-11 00:34:52:935 WARN DISTRIBUTED Initializing storage 'tinkerpop' [OStorageSynchronizer]
    2013-05-11 00:34:52:981 WARN DISTRIBUTED <> opening database temp... [OHazelcastPlugin]
    2013-05-11 00:34:53:019 INFO [10.37.129.2]:2434 [orientdb] Initializing cluster partition table first arrangement... [PartitionManager]
    2013-05-11 00:34:53:050 WARN DISTRIBUTED <> updated node status to 'aligning' for 10.37.129.2:2434 [OHazelcastPlugin]
    2013-05-11 00:34:53:052 WARN DISTRIBUTED -> detected running nodes [] [OHazelcastPlugin]
    2013-05-11 00:34:53:053 WARN DISTRIBUTED <> updated node status to 'online' for 10.37.129.2:2434 [OHazelcastPlugin]
    2013-05-11 00:34:53:063 INFO Mail plugin installed and active. Loaded 1 profile(s): [default] [OMailPlugin]
    2013-05-11 00:34:53:063 INFO OrientDB Server v1.4.0-SNAPSHOT is active. [OServer]


[[Previous (Working with graphs)|Tutorial:-working-with-graphs]]     -      [[Next - (Coming soon)|Tutorial:-Booo]]