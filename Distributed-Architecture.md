OrientDB can be distributed across different servers and used in different ways to achieve the maximum of performance, scalability and robustness.

OrientDB uses the [Hazelcast Open Source project](http://www.hazelcast.com) to manage the clustering. Many of the references in this page are linked to the Hazelcast official documentation to get more information about such topic.

## Main topics
- [Tutorial to setup a distributed database](wiki/Tutorial:-setup-a-distributed-database)
- [[Distributed Architecture Lifecycle]]
- how to manage [[Replication]] of databases
- how the requests are [[routed|Distributed-Routing]] in the cluster
- how to [[configuration the cluster|Distributed-Configuration]]


## Distributed transactions

Starting from v1.6, OrientDB supports distributed transactions. When a transaction is committed, all the updated records are sent across all the servers, so each server is responsible to commit the transaction. In case one or more nodes fail on commit, the quorum is checked. If the quorum has been respected, then the failing nodes are aligned to the winner nodes, otherwise all the nodes rollback the transaction.

What about the visibility during distributed transaction?

During the distributed transaction, in case of rollback, there could be an amount of time when the records appear changed before they are rollbacked.

## Further readings

Continue with:
- [[Replication]] of databases
- [[Distributed-Routing|Distributed-Routing]] in the cluster
- [[Distributed database configuration|Distributed-Configuration]]