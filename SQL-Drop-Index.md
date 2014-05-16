The **SQL Drop Index** command removes an index on a property defined in the schema.

## See also
- [[SQL Create Index]]
- [[Indexes]]
- [[SQL commands|SQL]]

## Syntax

```sql
DROP INDEX <index-name>|<class>.<property>
```

Where:
- **class** is the class of the schema
- **property**, is the property created into the **class**

## Examples

```sql
DROP INDEX users.Id
```
