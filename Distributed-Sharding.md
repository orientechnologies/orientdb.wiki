# Sharding

Many NoSQL products do sharding against an hashed key (see MongoDB or any DHT system like DynamoDB). This wouldn’t work well in a Graph Database where traversing relationships means jumping from a node to another one with very high probability.

So the sharding strategy is in charge to the developer/dba. How? By defining multiple [clusters](Concepts.md#cluster) per [class](Concepts.md#class). Example of splitting the [class](Concepts.md#class) “Client” in 3 [clusters](Concepts.md#cluster):

[Class](Concepts.md#class) **Client** -> [Clusters](Concepts.md#cluster) [ **client_usa**, **client_europe**, **client_china** ]

This means that OrientDB will consider any record/document/graph element in any of such [clusters](Concepts.md#cluster) as “Clients” (Client [class](Concepts.md#class) relies on such [clusters](Concepts.md#cluster)). In [Distributed-Architecture](Distributed-Architecture.md) each cluster can be assigned to one or multiple server nodes.

![image](http://www.orientdb.org/images/distributed-sharding-class.png)

Shards, based on clusters, work against indexed and non-indexed class/clusters.

## Multiple servers per cluster
You can assign each [cluster](Concepts.md#cluster) to one or more servers. If more servers are enlisted the records will be copied in all the servers. This is similar to what [RAID](http://en.wikipedia.org/wiki/RAID) stands for Disks. The first server in the list will be the master server for that cluster.

This is an example of configuration where the Client [class](Concepts.md#class) has been split in the 3 [clusters](Concepts.md#cluster) client_usa, client_europe and client_china, each one with different configuration:
- **client_usa**, will be managed by "usa" and "china" nodes
- **client_europe**, will be managed by all the nodes (it would be equivalent as writing “<NEW_NODE>”, see cluster ‘*’, the default one)
- **client_china**, will be managed only by "china" node

![image](http://www.orientdb.org/images/distributed-sharding-replica-class.png)

## Configuration
In order to keep things simple, the entire OrientDB Distributed Configuration is stored on a single JSON file.
Example of [distributed database configuration](Distributed-Configuration.md#default-distributed-db-configjson) for (Multiple servers per cluster)[Distributed-Sharding#Multiple-servers-per-cluster] use case:

```json
{
  "autoDeploy": true,
  "hotAlignment": false,
  "readQuorum": 1,
  "writeQuorum": 2,
  "failureAvailableNodesLessQuorum": false,
  "readYourWrites": true,
  "clusters": {
    "internal": {
    },
    "index": {
    },
    "client_usa": {
      "servers" : [ "usa", "europe" ]
    },
    "client_europe": {
      "servers" : [ "europe" ]
    },
    "client_china": {
      "servers" : [ "china", "usa", "europe" ]
    },
    "*": {
      "servers" : [ "<NEW_NODE>" ]
    }
  }
}
```

## Autosharding

To enable autosharding, create one cluster per server for all the classes you want to automatic shard. This can be done automatically by OrientDB every time a new class is created by executing this command:
```sql
alter database minimumclusters 4
```
This will create 4 clusters per every new created class, so the following command will create the "Garden" class with 4 clusters (garden_0, garden_1, garden_2, garden_3):

```sql
create class Garden
```

By default each class has the [ROUND_ROBIN](SQL-Create-Class.md#cluster-selection-strategy) strategy, where each cluster is used in turn on insertion. This works generally well when you pre-create multiple clusters, but if you add further clusters at existent class, they will be 0 records at the beginning. In this case you can use the [BALANCED](SQL-Create-Class.md#cluster-selection-strategy) strategy to privilege the most empty cluster to be filled faster than others.

## Define the target cluster/shard
The application can decide where to insert a new Client. To insert it into the first [cluster](Concepts.md#cluster) the cluster name must be specified.

### SQL

```sql
INSERT INTO Client CLUSTER:client_0 SET name = 'Jay'
```

### Java Graph API

```java
OrientVertex v = graph.addVertex("class:Client,cluster:client_0");
v.setProperty("name", "Jay");
```

### Java Document API

```java
ODocument doc = new ODocument("Client");
doc.field("name", "Jay");
doc.save( "client_0" );
```

## Retrieve records
### Against a shard

In both cases, OrientDB will send the record to both “europe” and “usa” nodes, because client_0 has been configured with 2 servers: [ "europe", "usa" ].

All the query works by aggregating the result sets of all the involved nodes. Example of a query against a particular cluster:

```sql
select from cluster:client_0
```

### Against all the shards
This query will be executed against “europe” or “usa” node. Instead this query (against the Class):

```sql
select from Client
```

Will be executed against all 3 [clusters](Concepts.md#cluster) that made the Client [class](Concepts.md#class), so against all the nodes.

## Map/Reduce
OrientDB supports [Map/Reduce](http://en.wikipedia.org/wiki/MapReduce) by using the OrientDB [SQL](SQL.md). The Map/Reduce operation is totally transparent to the developer. When a query involve multiple shards (clusters), OrientDB executes the query against all the involved server nodes (Map operation) and then merge the results (Reduce operation). Example:

```sql
select max(amount), count(*), sum(amount) from Client
```

![image](http://www.orientdb.org/images/distributed-query-map.png)

In this case the query is executed across all the 3 nodes and then filtered again on starting node.

![image](http://www.orientdb.org/images/distributed-query-reduce.png)

### Limitation

1. Hot change of distributed configuration not available. This will be introduced at release 2.0 via command line and in visual way in the Workbench of the Enterprise Edition (commercial licensed).
1. Not complete merging of results for all the projections. Some functions like AVG() doesn’t work on map/reduce


## Indexes
All the indexes are managed locally to a server. This means that if a class is spanned across 3 clusters on 3 different servers, each server will have own local indexes. By executing a [distributed query (Map/Reduce like)](Distributed-Sharding.md#mapreduce) each server will use own indexes.

## Hot management of distributed configuration
With Community Edition the distributed configuration cannot be changed at run-time but you have to stop and restart all the nodes. [Enterprise Edition](http://www.orientechnologies.com/orientdb-enterprise) allows to create and drop new shards without stopping the distributed cluster.

By using Enterprise Edition and the [Workbench](http://www.orientechnologies.com/enterprise/last/clustermgmt.html), you can deploy the database to the new server and defining the cluster to assign to it. In this example a new server "usa2" is created where only the cluster "client_1" will be copied. After the deployment, cluster "client_1" will be replicated against nodes "usa" and "usa2".

![image](http://www.orientdb.org/images/distributed-sharding-addserver.png)