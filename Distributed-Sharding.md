Many NoSQL do sharding against an hashed key (see MongoDB or any DHT system like DynamoDB). This wouldn’t work well in a Graph Database where traversing relationships means jumping from a node to another one with very high probability.

So the sharding strategy is in charge to the developer/dba. How? By defining multiple [clusters](Concepts#cluster) per [class](Concepts#class). Example of splitting the [class](Concepts#class) “Client” in 3 [clusters](Concepts#cluster):

[Class](Concepts#class) **Client** -> [Clusters](Concepts#cluster) [ **client_0**, **client_1**, **client_2** ]
 
This means that OrientDB will consider any record/document/graph element in any of such [clusters](Concepts#cluster) as “Clients” (Client [class](Concepts#class) relies on such [clusters](Concepts#cluster)).

Now you can assign each [cluster](Concepts#cluster) to one or more servers. If more servers are enlisted the records will be copied in all the servers. Example:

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
    "client_0": {
      "servers" : [ "europe", "usa" ]
    },
    "client_1": {
      "servers" : [ "usa" ]
    },
    "client_2": {
      "servers" : [ "asia", "europe", "usa" ]
    },
    "*": {
      "servers" : [ "<NEW_NODE>" ]
    }
  }
}
```

In this case I’ve split the Client [class](Concepts#class) in the [clusters](Concepts#cluster) client_0, client_1 and client_2, each one with different configuration:

- **client_0**, will write to “europe” and “usa” nodes
- **client_1**, only to “usa” node
- **client_2**, to all the nodes (it would be equivalent as writing “<NEW_NODE>”, see cluster ‘*’, the default one)

On application when I want to write a new Client to the first [cluster](Concepts#cluster) I can use this syntax (Graph API):

```java
graph.addVertex("class:Client,cluster:client_0");
``` 

### Document API

```java
ODocument doc = new ODocument("Client");

// FILL THE RECORD
doc.save( "client_0" );
``` 

OrientDB will send the record to both “europe” and “usa” nodes.

All the query works by aggregating the result sets of all the involved nodes. Example:

```sql
 select from cluster:client_0
```


Will be executed against node “europe” or “usa”. Instead this query:

```sql
 select from Client
```

Will be executed against all 3 [clusters](Concepts#cluster) that made the Client [class](Concepts#class), so against all the nodes.

Cool!

Also projections works in a Map/Reduce fashion. Example:


```sql
 select max(amount), count(*), sum(amount) from Client
```

In this case the query is executed across the nodes and then filtered again on starting node. Right now not 100% of the cases are covered, see below.