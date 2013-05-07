# SQL Alter Database

The **SQL Alter Database** command update database settings.

## Syntax

```sql
ALTER DATABASE <attribute-name> <attribute-value>
```

Where:
- **attribute-name** between those supported:
 - **STATUS** database's status between:
 - **IMPORTING** to set importing status
 - **DEFAULTCLUSTERID** to set the default cluster. By default is 2 = "default"
 - **TYPE** to change the database type. This makes only sense when you want to switch from any database to a graph specifying "graph"
 - **CUSTOM** set custom properties
- **attribute-value** attribute's value to set

## Examples

### Change the database type to "graph"

```sql
    ALTER DATABASE TYPE graph
```

### Use GraphDB created with releases before 1.4
```sql
alter database custom useLightweightEdges false
alter database custom useClassForEdgeLabel false
alter database custom useClassForVertexLabel false
alter database custom useVertexFieldsForEdgeLabels false
```

To know more about other SQL commands look at [[SQL commands|SQL]].