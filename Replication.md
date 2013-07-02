# Introduction

OrientDB supports the [Multi Master replication](http://en.wikipedia.org/wiki/Multi-master_replication). This means that all the nodes in the cluster are Master and are able to read and write to the database. This allows to scale up horizontally without bottlenecks like most of any other RDBMS and NoSQL solution do.

Replication works only in the [[Distributed-Architecture|Distributed-Architecture]] and is subject to [[Distributed-Routing|Distributed-Routing]] in the cluster. Remember in current version you can't hot share the database, but you've to copy the database directory on all the servers before to start replication.

# How does it work?

## Operation Log

In distributed configuration each Server Node maintains own **Operation Log** by writing all the non idempotent operations that modify the database. Log is written before to apply changes to the database.

[[http://www.orientdb.org/images/replication-log.png]]

## Synchronous mode

Guarantees two databases are always consistent. It's more expensive than asynchronous because the First Server waits for the Second Server's answer before to send back the ACK to the client. After ACK the Client is secure the data is placed in multiple nodes at the same time.

[[http://www.orientdb.org/images/replication-synch.png]]

### Flow

[[http://www.orientdb.org/images/replication-synch-flow.png]]

## Asynchronous mode

Changes are propagated without waiting for the answer. Two databases could be not consistent in the range of few ms. For this reason it's called “Eventually Consistent”. It's much less expensive than synchronous replication.

[[http://www.orientdb.org/images/replication-asynch.png]]

### Flow

Operations from **5a** to **7a** are executed in parallel with **5b** avoiding the latency cost of synchronous mode.

[[http://www.orientdb.org/images/replication-asynch-flow.png]]

## Alignment of nodes

Alignment is done automatic when a Server Node joins the cluster by comparing the last operation-id in the Server’s log files.

[[http://www.orientdb.org/images/alignment.png]]

### Request

When the Server #3 joins the cluster, it sends an alignment request specifying last operation id in log. Each Server Node will send the newer operations in turn.

[[http://www.orientdb.org/images/alignment-request.png]]

### Orchestration

Server #1 acquires the distributed lock “align.DB-1” and start to send the delta. Once finished the lock is removed and the end alignment message is sent.

[[http://www.orientdb.org/images/alignment-orchestration.png]]

### End

Server #1 releases the distributed lock “align.DB-1” and sends back the Alignment Response.

[[http://www.orientdb.org/images/alignment-ends.png]]

### Continues with other nodes

Server #3 sends a new alignment request against Server #2 with the new operation-id 92:999 but the Server #2 has no new operations, so returns 0 operations aligned.

[[http://www.orientdb.org/images/alignment-continues.png]]

### Completed

All the Server Nodes are perfectly aligned to the last operation id.

[[http://www.orientdb.org/images/alignment-done.png]]

# Further readings

Continue with:
- [[Distributed-Architecture|Distributed-Architecture]]
- [[Distributed-Routing|Distributed-Routing]] in the cluster
- [[Distributed database configuration|Distributed-Configuration]]