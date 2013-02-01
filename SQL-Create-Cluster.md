# SQL command: CREATE CLUSTER

# Create Cluster

The **SQL Create Cluster** command creates a new cluster.

## Syntax

```xml
    CREATE CLUSTER <name> <type> [DATASEGMENT <data-segment>|default] [LOCATION <path>|default] [POSITION <position>|append]
```

Where:
- *name* is the cluster name to create. The first character must be alphabetic and others can be any alphanumeric characters plus underscore _ and dash -.
- *type*, can be PHYSICAL or MEMORY
- *data-segment*, optional, is the data segment used by default. If omitted or it's equals to 'default' the first data segment is used.
- *path*, optional, is the path where to create the new cluster. If omitted or it's equals to 'default' the database's path is used
- *position*, optional, is the position where to add the cluster. If omitted or it's equals to 'default' the cluster is appended at the end
## Examples

Create the cluster 'Account':
```java
    CREATE CLUSTER account PHYSICAL
```

To remove a cluster use the [Drop Cluster](SQLRemoveCluster) command.

To know more about other SQL commands look at [[SQL commands|SQL]].

This is a command of the Orient console. To know all the commands go to [[Console-Commands|Console-Commands]].