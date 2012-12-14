# SQL Rebuild Index

The **SQL Rebuild Index** command rebuilds an automatic index.

## Syntax

```
REBUILD INDEX <index-name>
```

Where:
- **index-name** name of the index. Use * to rebuild all the automatic indices

## Examples

```java
    REBUILD INDEX Profile.nick
```

```java
    REBUILD INDEX *
```

For complete index guide look at [[Index guide|Indexes]].

To know more about other SQL commands look at [[SQL commands|SQL]].
