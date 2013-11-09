[[Previous (Setup a distributed database)|Tutorial:-setup-a-distributed-database]]

Now that a server joined the distributed cluster all the clients are constantly notified about it, so in case of failure they switch transparently to the next available server. Check this by using the console. When OrientDB runs in distributed configuration the current cluster shape is visible with "info" command.

```
$ cd bin
$ ./console.sh

OrientDB console v.1.6 www.orientechnologies.com
Type 'help' to display all the commands supported.
Installing extensions for GREMLIN language v.2.5.0-SNAPSHOT

orientdb> connect remote:localhost/GratefulDeadConcerts admin admin
Connecting to database [remote:localhost/GratefulDeadConcerts] with user 'admin'...OK
orientdb> info

Current database: GratefulDeadConcerts (url=remote:localhost/GratefulDeadConcerts)

Cluster configuration: {
  "members":[{
    "name":"node1384015873680",
    "listeners":[{"protocol":"ONetworkProtocolBinary","listen":"192.168.1.179:2425"},{"protocol":"ONetworkProtocolHttpDb","listen":"192.168.1.179:2481"}],
    "id":"3bba4280-b285-40ab-b4a0-38788691c4e7",
    "startedOn":"2013-11-09 17:51:13",
    "databases":[]
    },{
    "name":"node1383734730415",
    "listeners":[{"protocol":"ONetworkProtocolBinary","listen":"192.168.1.179:2424"},{"protocol":"ONetworkProtocolHttpDb","listen":"192.168.1.179:2480"}],
    "id":"5cb7972e-ccb1-4ede-bfda-c835b0c2e5da",
    "startedOn":"2013-11-09 17:30:56",
    "databases":[]
    }],
  "localName":"_hzInstance_1_orientdb",
  "localId":"5cb7972e-ccb1-4ede-bfda-c835b0c2e5da"
}
...
```

Now execute a query to see all the Vertices.

```
orientdb> select from V
```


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

```
INFO [10.37.129.2]:2435 [orientdb] Removing Address Address[10.37.129.2]:2434
INFO [10.37.129.2]:2435 [orientdb] Starting to send partition replica diffs...true
INFO [10.37.129.2]:2435 [orientdb] Total 0 partition replica diffs have been processed.
INFO [10.37.129.2]:2435 [orientdb] 
    Members [1] {
        Member [10.37.129.2]:2435 this
    }
WARN DISTRIBUTED -> disconnected cluster node 10.37.129.2:2434
INFO Sent updated cluster configuration to the remote client 127.0.0.1:58556
INFO [10.37.129.2]:2435 [orientdb] Remaining migration tasks in queue => Immediate-Tasks: 1, Scheduled-Tasks: 0
INFO [10.37.129.2]:2435 [orientdb] Re-partitioning cluster data... Immediate-Tasks: 0, Scheduled-Tasks: 0
```

Node2 recognizes the Node1 is unreachable. Now remain connected to the Node2 with the console and create a new vertex:

    orientdb> create vertex V set node = 2
    Created vertex 'V#9:816{node:2} v1' in 0,014000 sec(s).

The Node2 will log these messages (if logging level is at least to "WARNing"):

```
WARN Journaled operation RECORD_CREATE #9:-1 as #1368226255724.24
WARN DISTRIBUTED <-[10.37.129.2:2435/tinkerpop] CREATE RECORD #9:-1 v.0
WARN Updating status operation #1368226255724.24 rid #9:816
```

The operation has been journaled to be synchronized to the Node1 once it will become online again. Now restart Node1 and see what happens:

```
WARN DISTRIBUTED -> detected running nodes [10.37.129.2:2435]
WARN DISTRIBUTED <> updated node status to 'aligning' for 10.37.129.2:2434
WARN DISTRIBUTED --> send align request in broadcast for database demo from -1:-1
INFO DISTRIBUTED ->[10.37.129.2:2435/demo] setting node in alignment state
WARN DISTRIBUTED --> send align request in broadcast for database tinkerpop from 1368226255724:14
INFO DISTRIBUTED ->[10.37.129.2:2435/tinkerpop] setting node in alignment state 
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

[[Previous (Setup a distributed database)|Tutorial:-setup-a-distributed-database]]
