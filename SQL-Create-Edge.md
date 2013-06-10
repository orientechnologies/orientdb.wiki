# SQL Create Edge

This command creates a new Edge into the database. Edges, together with Vertices, are the main components of a Graph. OrientDB supports polymorphism on edges. The base class is "E" (before 1.4 was called "OGraphEdge"). Look also how to [[Create Vertex|SQL-Create-Vertex]].

## Syntax

```sql
CREATE EDGE [<class>] [CLUSTER <cluster>] FROM <rid>|(<query>)|[<rid>]* TO <rid>|(<query>)|[<rid>]* [SET <field> = <expression>[,]*]
```

## Available Since

- 1.1.0: the command
- 1.2.0: the support for query and collection of RIDs in FROM/TO

## Examples

### Create a new edge between two vertices of the base class 'E', namely OGraphEdge

```java
create edge from #10:3 to #11:4
```

### Create a new edge type and a new edge of the new type

```java
create class E1 extends E
create edge E1 from #10:3 to #11:4
```

### Create a new edge in a particular cluster

```java
create edge E1 cluster EuropeEdges from #10:3 to #11:4
```

### Create a new edge setting properties

```java
create edge from #10:3 to #11:4 set brand = 'fiat'
```

### Create a new edge of type E1 setting properties

```java
create edge E1 from #10:3 to #11:4 set brand = 'fiat', name = 'wow'
```
### Create new edges of type Watched between all the action Movies and me using sub-queries

```java
create edge Watched from (select from account where name = 'Luca') to (select from movies where type.name = 'action')
```

### Create edge with JSON content
```java
create edge E from #22:33 to #22:55 content { "name" : "Jay", "surname" : "Miner" }
```

To know more about other SQL commands look at [[SQL commands|SQL]].
