The **SQL Drop Cluster** command removes a cluster and all its content. This operation cannot be rollbacked.

## Syntax

```xml
    DROP CLUSTER <cluster-name>|<cluster-id>
```

Where:
- **cluster-name** is the cluster name as string
- **cluster-id** is the cluster id as integer

## Examples

Remove the cluster 'Account':
```java
    DROP CLUSTER Account
```

To create a new cluster use the [[Create Cluster|SQL-Create-Cluster]] command.

To know more about other SQL commands look at [[SQL commands|SQL]].

This is a command of the Orient console. To know all the commands go to [[Console-Commands|Console-Commands]].
