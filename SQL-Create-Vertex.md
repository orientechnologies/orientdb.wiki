# SQL Create Vertex

This command creates a new Vertex into the database. Vertices, together with Edges, are the main components of a Graph. OrientDB supports polymorphism on vertices. The base class is "V" (before 1.4 was called "OGraphVertex"). Look also how to [[Create Edges|SQL-Create-Edge]].

## Syntax

```sql
CREATE VERTEX [<class>] [CLUSTER <cluster>] [SET <field> = <expression>[,]*]
```

## Available Since

1.1.0

## Examples

### Create a new vertex of the base class 'V', namely OGraphVertex

```sql
create vertex
```

### Create a new vertex type and a new vertex of the new type

```sql
create class V1 extends V
create vertex V1
```

### Create a new vertex in a particular cluster

```sql
create vertex V1 cluster recent
```

### Create a new vertex setting properties

```sql
create vertex set brand = 'fiat'
```

### Create a new vertex of type V1 setting properties

```sql
create vertex V1 set brand = 'fiat', name = 'wow'
```

### Create a vertex with JSON content
```sql
create vertex Employee content { "name" : "Jay", "surname" : "Miner" }
```


To know more about other SQL commands look at [[SQL commands|SQL]].