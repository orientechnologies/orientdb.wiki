# SQL - DROP CLUSTER

The **Drop Cluster** command removes a cluster and all its content. This operation cannot be rollbacked.

## Syntax

```sql
DROP CLUSTER <cluster-name>|<cluster-id>
```

Where:
- **cluster-name** is the cluster name as string
- **cluster-id** is the cluster id as integer

## See also
- [create cluster](SQL Create Cluster)
- [alter cluster](SQL Alter Cluster)
- [drop class](SQL Drop Class)
- [SQL commands](SQL)
- [Console commands](Console-Commands)

## Examples

Remove the cluster 'Account':
```sql
DROP CLUSTER Account
```
