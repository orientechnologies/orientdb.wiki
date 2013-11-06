[[Previous (Working with graphs)|Tutorial:-working-with-graphs]]     -      [[Next - (Coming soon)|Tutorial:-Booo]]

OrientDB can run in a [[Distributed Architecture|Distributed-Architecture]] by sharing a database across multiple server instances. 

For the purpose of this tutorial we're going to run 2 servers. There are 2 ways to share the same database across multiple nodes:
- before to start the very same database directory must be copied to all the servers before to start the server instances. Copy & Paste the database directory under "databases" folder is enough.
- or keep the database on the first node running, the default configuration shares automatically the database with the new servers that join

To start OrientDB in distributed mode don't use **bin/server.sh** (or .bat on Windows), but rather the **bin/dserver.sh** (or bin/dserver.bat) script:

    > cd bin
    > ./dserver.sh

    INFO OrientDB Server v1.6 (build 897) is starting up... [OServer]
    INFO Databases directory: ./databases [OServer]
    INFO Listening binary connections on 0.0.0.0:2424 (protocol v.18) [OServerNetworkListener]
    INFO Listening http connections on 0.0.0.0:2480 (protocol v.10) [OServerNetworkListener]
    INFO Installing dynamic plugin 'studio-1.6.zip'... [OServerPluginManager]
    INFO Installing GREMLIN language v.2.5.0-SNAPSHOT - graph.pool.max=20 [OGraphServerHandler]

Note the configuration file isn't orientdb-server-config.xml but the distributed version of it: **orientdb-dserver-config.xml**. For more information look at [[Distributed Configuration|Distributed-Configuration]].

The rest of the server startup log is below:

    INFO Starting distributed server 'node1383734730415'... [OHazelcastPlugin]
    INFO Configuring Hazelcast from ./config/hazelcast.xml'. [FileSystemXmlConfig]
    INFO [10.1.28.101]:2434 [orientdb]
    Members [1] {
    	Member [10.1.28.101]:2434 this
    }
    [MulticastJoiner]
    WARN [node1383734730415] opening database 'GratefulDeadConcerts'... [OHazelcastPlugin]
    INFO [node1383734730415] loaded database configuration from disk: ./config/default-distributed-db-config.json [OHazelcastPlugin]
    ---------- [OHazelcastPlugin]
    INFO [node1383734730415] adding node 'node1383734730415' in partition: GratefulDeadConcerts.*.0 [OHazelcastDistributedDatabase]
    INFO updated distributed configuration for database: GratefulDeadConcerts:
    ----------
    {
      "replication":true, "autoDeploy":true, "hotAlignment":true, "resyncEvery":15,
      "clusters":{
        "internal":{ "replication":false },
        "index":{ "replication":false },
        "*":{ "replication":true,
          "readQuorum":1,
          "writeQuorum":2,
          "failureAvailableNodesLessQuorum":false,
          "readYourWrites":true,
          "partitioning":{
            "strategy":"round-robin",
            "default":0,
            "partitions":[["<NEW_NODE>","node1383734730415"]]
          }
        }
      }
    }

By reading the last piece of log we should pay attention that by default the **nodeId** is empty in **orientdb-dserver-config.xml**, so it's automatically assigned to random value, "node1383734730415" in this case. Use a more familiar name like "europe0" or "production1". 

On starting OrientDB loads all the databases in "databases" directory and configure them to run in distributed mode. For this reason the first time the default distributed configuration contained in **config/default-distributed-db-config.json** is copied into the database's directory. On next start the file databases/GratefulDeadConcerts/default-distributed-db-config.json will be used instead of default configuration. This is because the shape of cluster of servers changes every time nodes join or leave and the configuration is kept updated by OrientDB on each server node.

To know more about the meaning of the configuration contained in **default-distributed-db-config.json** file look at [Distributed Configuration](Distributed-Configuration).

Now do the same in the other server instance(s). Assure both servers has the same Hazelcast's credentials to join the same cluster (hazelcast.xml). The fastest way is to copy & paste the OrientDB directory from the first node to the other ones. If you run multiple server instances in the same host (makes sense only for testing purpose) remember to change the port in hazelcast.xml file.

Once the other node is online both nodes see each other and dump a message like this:

    Members [2] {
      Member [10.37.129.2]:2434
      Member [10.37.129.2]:2435 this
    }

In this case 2 server nodes were started on the same machine (ip=10.37.129.2), but with 2 different ports (2434 and 2435 where the current is "this"). The rest of the log is relative to the distribution of the database to the second server.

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

The Node2 will log these messages (if logging level is at least to "WARNing"):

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