[[Previous (Working with graphs)|Tutorial:-working-with-graphs]]     -      [[Next - (Coming soon)|Tutorial:-Booo]]

OrientDB can run in a [[Distributed Architecture|Distributed-Architecture]] by sharing a database across multiple server instances. Before to start working in distributed mode you've to copy the database to all the servers before to start the server instances. Copy & Paste the database directory under "databases" folder is enough.

Once all the servers have the same database let's start the first one by launching the **dserver.sh** (or dserver.bat) script instead of the classic server.sh:

    > cd bin
    > ./dserver.sh
    
    2013-05-11 00:34:49:381 INFO Loading configuration from: config/orientdb-dserver-config.xml...
    2013-05-11 00:34:49:554 INFO Profiler is recording metrics with configuration: 0,0,0 [OJVMProfiler]
    2013-05-11 00:34:49:555 INFO OrientDB Server v1.4.0-SNAPSHOT (build 142) is starting up... [OServer]
    2013-05-11 00:34:50:151 INFO -> Loaded memory database 'temp' [OServer]
    2013-05-11 00:34:50:181 INFO Listening binary connections on 0.0.0.0:2424 [OServerNetworkListener]
    2013-05-11 00:34:50:182 INFO Listening http connections on 0.0.0.0:2480 [OServerNetworkListener]
    2013-05-11 00:34:50:187 INFO Installing GREMLIN language v.2.4.0-SNAPSHOT [OGraphServerHandler]

Note the configuration file isn't orientdb-server-config.xml but the distributed version of it: **orientdb-dserver-config.xml**. For more information look at [[Distributed Configuration|Distributed-Configuration]].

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

Now do the same in the other server instance. If you run multiple server instances in the same host (makes sense only for testing purpose) remember to change the port in hazelcast.xml file.

Once the other node is online both nodes see each other and dump a message like this:

    Members [2] {
      Member [10.37.129.2]:2434
      Member [10.37.129.2]:2435 this
    }

In this case 2 server nodes were started on the same machine (ip=10.37.129.2) but with 2 different ports (2434 and 2435 where the current is "this").



[[Previous (Working with graphs)|Tutorial:-working-with-graphs]]     -      [[Next - (Coming soon)|Tutorial:-Booo]]