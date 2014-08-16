# SQL - REBUILD INDEXES

The **Rebuild Index** command rebuilds an automatic index.

## Syntax

```sql
REBUILD INDEX <index-name>
```

Where:
- **index-name** name of the index. Use * to rebuild all the automatic indices

## See also
- [SQL Create Index](SQL Create Index)
- [SQL Drop Index](SQL Drop Index)
- [Indexes](Indexes)
- [SQL commands](SQL)


## Examples

```sql
REBUILD INDEX Profile.nick
```

```sql
REBUILD INDEX *
```
