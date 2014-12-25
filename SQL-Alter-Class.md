# SQL - ALTER CLASS

The **Alter Class** command alters a class in the schema.

## Syntax

```sql
ALTER CLASS <class> <attribute-name> <attribute-value>
```

Where:
- **class** is the class name to change
- **attribute-name**, is the attribute name to alter. Supported attribute names are:
 - **NAME**, the class name. Accepts a string as value
 - **SHORTNAME**, the short name. Accepts a string as value. NULL to remove it
 - **SUPERCLASS**, the superclass name to assign. Accepts a string as value. NULL to remove it
 - **OVERSIZE**, the oversize factor. Accepts a decimal number as value
 - **ADDCLUSTER**, add a cluster to be part of the class. If the cluster doesn't exist, a physical cluster is created automatically. See also [Create Cluster](SQL-Create-Cluster.md) command. Adding clusters to classes is useful also to store records in distributed servers. Look at [Distributed Sharding](Distributed-Sharding.md)
 - **REMOVECLUSTER**, remove a cluster from a class. The cluster will be not deleted.
 - **STRICTMODE**, enable or disable the strict mode. With the strict mode enabled you work in schema-full mode and you can't add new properties in record if the class
 - **CLUSTERSELECTION** sets the strategy used on selecting the cluster where to create new records. On class creation the settings is inherited by database's [cluster-selection property](SQL-Alter-Database.md). For more information look also at [Cluster Selection](Cluster-Selection.md)
 - **CUSTOM**, to set custom properties. Property name and value must be expressed using the syntax: "<code>&lt;name&gt;=&lt;value&gt;</code>" without spaces between name and value
- **attribute-value**, is the new attribute value to set

## See also
- [create class](SQL-Create-Class.md)
- [drop class](SQL-Drop-Class.md)
- [alter cluster](SQL-Alter-Cluster.md)
- [SQL commands](SQL.md)
- [Console commands](Console-Commands.md)

## Examples

Change the name of the class 'Account':

```sql
ALTER CLASS Account NAME Seller
```

Change the oversize factor of the class 'Account':

```
ALTER CLASS Account OVERSIZE 2
```

Adds a cluster by name to a class. If the cluster didn't exist, it's created automatically:
```
ALTER CLASS Account ADDCLUSTER account2
```

Removes a cluster by id to a class without dropping the cluster:
```
ALTER CLASS Account REMOVECLUSTER 34
```

Add custom properties (in this case used in [Record level security](Security.md#record_level_security)):
```sql
ALTER CLASS Post CUSTOM onCreate.fields=_allowRead,_allowUpdate
ALTER CLASS Post CUSTOM onCreate.identityType=role
```

Create a new cluster to the class and set the cluster-selection strategy as "balanced":

```sql
CREATE CLUSTER Employee_1
ALTER CLASS ADDCLUSTER Employee_1
ALTER CLASS CLUSTERSELECTION balanced
```

## History
### 1.7

- Added support for CLUSTERSELECTION that sets the strategy used on selecting the cluster where to create new records
