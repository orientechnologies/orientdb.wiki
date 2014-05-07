The **SQL Create Class** command creates a new class in the schema. *NOTE: If a cluster with the same name exists in the database will be used as default cluster.*

## Syntax

```sql
CREATE CLASS <class> [EXTENDS <super-class>] [CLUSTER <clusterId>*]
```

Where:
- *class* is the class name to create. The first character must be alphabetic and others can be any alphanumeric characters plus underscore _ and dash -.
- *super-class*, optional, is the super-class to extend
- *clusterId* can be a list separated by comma (,)

## See also
- [alter class](SQL Alter Class)
- [drop class](SQL Drop Class)
- [create cluster](SQL Create Cluster)
- [[SQL commands|SQL]]
- [[Console commands|Console-Commands]]

## Examples

Create the class 'Account':
```sql
CREATE CLASS Account
```

Create the class 'Car' that extends 'Vehicle':
```sql
CREATE CLASS Car extends Vehicle
```

Create the class 'Car' with clusterId 10:
```sql
CREATE CLASS Car CLUSTER 10
```

## Abstract class

Create the class 'Person' as [[ABSTRACT]|Concepts#abstract_classabstract]]:
```sql
CREATE CLASS Person ABSTRACT
```
