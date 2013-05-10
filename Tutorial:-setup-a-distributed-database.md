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

Let's create a new vertex by connecting with the console against Node1:

    orientdb> create vertex V set node = 1
    Created vertex 'V#9:815{node:1} v1' in 0,013000 sec(s).

Now connect to the node2 and execute this command:

    orientdb> select from v where node = 1
    ----+------+----
    #   |@RID  |node
    ----+------+----
    0   |#9:815|1
    ----+------+----
    1 item(s) found. Query executed in 0.19 sec(s).

The vertex has been correctly replicated on Node2. Well. Now kill the node1 process. You will see these messages in the console of node2:

    2013-05-11 00:57:28:357 INFO [10.37.129.2]:2435 [orientdb] Removing Address Address[10.37.129.2]:2434
    2013-05-11 00:57:28:359 INFO [10.37.129.2]:2435 [orientdb] Starting to send partition replica diffs...true
    2013-05-11 00:57:28:360 INFO [10.37.129.2]:2435 [orientdb] Total 0 partition replica diffs have been processed.
    2013-05-11 00:57:28:361 INFO [10.37.129.2]:2435 [orientdb] 
    Members [1] {
        Member [10.37.129.2]:2435 this
    }
    2013-05-11 00:57:28:362 WARN DISTRIBUTED -> disconnected cluster node 10.37.129.2:2434
    2013-05-11 00:57:28:363 INFO Sent updated cluster configuration to the remote client 127.0.0.1:58556
    2013-05-11 00:57:30:022 INFO [10.37.129.2]:2435 [orientdb] Remaining migration tasks in queue => Immediate-Tasks: 1, Scheduled-Tasks: 0
    2013-05-11 00:57:31:378 INFO [10.37.129.2]:2435 [orientdb] Re-partitioning cluster data... Immediate-Tasks: 0, Scheduled-Tasks: 0

Node2 recognizes the Node1 is unreachable. Now remain connected to the Node2 with the console and create a new vertex:

    orientdb> create vertex V set node = 2
    Created vertex 'V#9:816{node:2} v1' in 0,014000 sec(s).

The Node2 will log these messages:

    2013-05-11 01:00:19:806 WARN Journaled operation RECORD_CREATE #9:-1 as #1368226255724.24
    2013-05-11 01:00:19:807 WARN DISTRIBUTED <-[10.37.129.2:2435/tinkerpop] CREATE RECORD #9:-1 v.0
    2013-05-11 01:00:19:808 WARN Updating status operation #1368226255724.24 rid #9:816

The operation has been journaled to be synchronized to the Node1 once it will become online again. Now restart Node1 and see what happens:

    2013-05-11 01:02:12:126 WARN DISTRIBUTED -> detected running nodes [10.37.129.2:2435]
    2013-05-11 01:02:12:129 WARN DISTRIBUTED <> updated node status to 'aligning' for 10.37.129.2:2434
    2013-05-11 01:02:12:130 WARN DISTRIBUTED --> send align request in broadcast for database demo from -1:-1
    2013-05-11 01:02:12:130 INFO DISTRIBUTED ->[10.37.129.2:2435/demo] setting node in alignment state
    2013-05-11 01:02:12:139 WARN DISTRIBUTED --> send align request in broadcast for database tinkerpop from 1368226255724:14
    2013-05-11 01:02:12:139 INFO DISTRIBUTED ->[10.37.129.2:2435/tinkerpop] setting node in alignment state 
    2013-05-11 01:02:12:141 INFO OrientDB Server v1.4.0-SNAPSHOT is active.
    2013-05-11 01:02:12:147 WARN DISTRIBUTED <-[10.37.129.2:2435/tinkerpop] executing group of 1 command(s)
    2013-05-11 01:02:12:147 WARN Journaled operation RECORD_CREATE #9:816 as #1368226255724.24
    2013-05-11 01:02:12:148 WARN DISTRIBUTED <-[10.37.129.2:2435/tinkerpop] CREATE RECORD #9:816 v.1
    2013-05-11 01:02:12:160 WARN Updating status operation #1368226255724.24 rid #9:816
    2013-05-11 01:02:12:166 WARN DISTRIBUTED <-[10.37.129.2:2435/tinkerpop] alignment ended: 1 operation(s)

Node1 joined the Node2 again and was aligned by creating the new record #9:816 created on Node2 just before. Let's connect with the console against Node1 to check if the node has been aligned after the restart:

    orientdb> select from v where node = 2
    ----+------+----
    #   |@RID  |node
    ----+------+----
    0   |#9:816|2
    ----+------+----
    1 item(s) found. Query executed in 0.209 sec(s).

Aligned! You can do the same with N servers where every server is a Master. For more information look at [[Distributed Architecture|Distributed-Architecture#how-does-it-work]].

[[Previous (Working with graphs)|Tutorial:-working-with-graphs]]     -      [[Next - (Coming soon)|Tutorial:-Booo]]