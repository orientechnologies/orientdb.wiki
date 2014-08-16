# SQL Alter Cluster

The **SQL Alter Cluster** command update a cluster.

## Syntax

```sql
ALTER CLUSTER <cluster-name>|<cluster-id> <attribute-name> <attribute-value>
```

Where:
- **cluster-name** name of the cluster to modify
- **cluster-id** id of the cluster to modify
- **attribute-name** between those supported:
 - **NAME** cluster's name
 - **DATASEGMENT** [[data-segment|Concepts#data_segment]] to use for this cluster
 - **COMPRESSION** compression used between: nothing, snappy, gzip and any other compression registered in OCompressionFactory class. OrientDB calls compress() method every time saves record to the storage, and uncompress() every time it loads the record from the storage. You can also use the OCompression interface to manage encryption
 - **USE_WAL** use the Journal (Write Ahead Log) when OrientDB operates against the cluster
 - **RECORD_GROW_FACTOR** grow factor to save more space on record creation. This is useful when you plan to update the record with additional information. Bigger record avoids defragmentation because OrientDB has not to find a new space in case of update with more data
 - ** RECORD_OVERFLOW_GROW_FACTOR** like RECORD_GROW_FACTOR, but on update. When the size limit is reached this setting is considered to get more space (factor > 1)
- **attribute-value** attribute's value to set


## See also
- [create cluster](SQL Create Cluster)
- [drop cluster](SQL Drop Cluster)
- [alter class](SQL Alter Class)
- [[SQL commands|SQL]]
- [[Console commands|Console-Commands]]

## Examples

```sql
ALTER CLUSTER profile NAME profile2
```

```sql
ALTER CLUSTER 9 NAME profile2
```

To know more about other SQL commands look at [[SQL commands|SQL]].
