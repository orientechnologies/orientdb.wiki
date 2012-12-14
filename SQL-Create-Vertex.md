# SQL Create Vertex

This command creates a new Vertex into the database. Vertices, together with Edges, are the main components of a [[Graph Database|Graph-Database]]. A Vertex is a document of class OGraphVertex or a sub-class. Look also how to [[Create Edges|SQL-Create-Edge]].

## Syntax

```xml
    CREATE VERTEX [<class>] [CLUSTER <cluster>] [SET <field> = <expression>[,]*]
```

## Available Since

1.1.0

## Examples

### Create a new vertex of the base class 'V', namely OGraphVertex

```java
    > create vertex
```

### Create a new vertex type and a new vertex of the new type

```java
    > create class V1 extends V
    > create vertex V1
```

### Create a new vertex in a particular cluster

```java
    > create vertex V1 cluster recent
```

### Create a new vertex setting properties

```java
    > create vertex set brand = 'fiat'
```

### Create a new vertex of type V1 setting properties

```java
    > create vertex V1 set brand = 'fiat', name = 'wow'
```


To know more about other SQL commands look at [[SQL commands|SQL]].
