OrientDB supports the [Multi Master replication](http://en.wikipedia.org/wiki/Multi-master_replication). This means that all the nodes in the cluster are Master and are able to read and write to the database. This allows to scale up horizontally without bottlenecks like most of any other RDBMS and NoSQL solution do.

Replication works only in the [[Distributed-Architecture|Distributed-Architecture]].

## Sharing of database
In Distributed Architecture the replicated database must have he same name. When a OrientDB Server is starting, sends the list of current databases (all the databases located under ```$ORIENTDB_HOME/databases``` directory) to all the nodes in the cluster. If other nodes have databases with the same name, a replication is automatically set.

[[http://www.orientdb.org/images/distributed-db-share.png]]

_NOTE: In Distributed Architecture assure to avoid conflict with database names, otherwise 2 different databases could start replication with the chance to get corrupted._

If the [database configuration](https://github.com/orientechnologies/orientdb/wiki/Distributed-Configuration#default-distributed-db-configjson) has the setting ```"autoDeploy" : true```, then the databases are automatically deployed across the network to the other nodes as soon as they join the cluster.

[[http://www.orientdb.org/images/distributed-db-autodeploy.png]]

## How replication works?

## Sharding

## Further readings

Continue with:
- [[Distributed-Architecture|Distributed-Architecture]]
- [[Distributed database configuration|Distributed-Configuration]]