# Graph Database

<wiki:toc max_depth="4" />

# Introduction

OrientDB is a Document-Graph DBMS because has the features of both Document DBMS and Graph DBMS. This section explores the Graph capabilities of OrientDB. To better understand how OrientDB compares to other GraphDB in features and performance look at this [[comparison|GraphDB-Comparison]]. To know more about Graph Databases look at the following presentations:
- [GraphDB PHP](http://www.slideshare.net/ingdavidino/graph-db-inphp) contains an amazing introduction to what GraphDB can do for you
- [A walk in Graph Databases](http://www.slideshare.net/pierredewilde/a-walk-in-graph-databases-v10)

NOTE: _If you plan to use OrientDB as pure Graph Database look at the [[Graph Ed Tutorial|Graph(Ed) tutorial]].

The principal feature of a GraphDB is the ability to handle relationships. A GraphDB can traverse thousands of edges at a fraction of the cost of the Relational JOINs because relationships are direct links between document/nodes.

The GraphDB has few but strong concepts:
- **Vertex** or Node, the linked entity. Vertexes can have properties
- **Edge** or Arc, as the link between Vertexes. Edges can have properties and can be unidirectional or bidirectional
- **Property**, is a value to assign to Vertexes and Edges. A property has a name and a value

[[http://www.orientechnologies.com/images/graph-schema.png]]

In this diagram on the left we represent the simplified domain of a PetShop application using the UML class diagram notation following the Object Oriented paradigm. How to model it using the OrientDB's graph model?

OrientDB supports a superset of [TinkerPop Blueprints](http://blueprints.tinkerpop.com) model, the [Property Graph Model](https://github.com/tinkerpop/blueprints/wiki/Property-Graph-Model). The difference is that with OrientDB you can create custom types of vertices and edges. In this example the orange classes are Vertex types, while the green one is the Edge type.

To cross the graph you can use the powerful [[Gremlin|Gremlin]] language, the OrientDB's SQL (an extended version of SQL with new operators to work with Trees and Graphs or a mix of both.

[[http://www.orientechnologies.com/images/graph-instance.png]]

Extract, per each food, the list of animals that eat that food:
```java
    > SELECT name, in.out.in.name FROM Food
    
    Meat, [Gaudì,Kelly]
```
Extract the name of the animals that eat less than 1Kg of meat per day:
```xml
    > SELECT name FROM Animal WHERE out.kgPerDay < 1 AND out[@class='Eat'].in.name = 'Meat'
    
    Gaudì
```
Extract the name of the animals that eat at 10 AM:
```java
    > SELECT FROM Animal WHERE out[@class='Eat'].whenAsHours CONTAINS 10
    
    Kelly
```
Usage of SQL + [[Gremlin|Gremlin]] to extract all the outgoing vertices connected to 'Gaudì' Animal:
```java
    > SELECT GREMLIN("current.out") FROM Animal where name = 'Gaudì'
    
    Kelly
```

# Usage

You can work with graphs using three approaches: 
- **[[Graph Database Raw]]**: Raw native API, the fastest but not so fluent API
- **[[Graph Database Native]]**: Native APIs, built on top of core engine (deprecated)
- **[[Graph Database Tinkerpop]]**: APIs, using all the technologies buil on top of it such as Gremlin language and Pipes

# How is it implemented?

```java
    +--------------+                                       +--------------+
    |              | out       * +------------+ in         |              |
    |              |------------>|            |----------->|              |
    |   V(ertex)   |             |   E(dge)   |            |   V(ertex)   | 
    |              |<------------|            |<-----------|              |
    |              |         out +------------+         in |              |
    +--------------+                                       +--------------+
```
Since the internal Document-Graph architecture of OrientDB is flexible and fast with links, the Object Database, Graph Database and Key/Value Database are all built on top of the Document Database interface ([ODatabaseDocumentTx](http://code.google.com/p/orient/source/browse/trunk/core/src/main/java/com/orientechnologies/orient/core/db/document/ODatabaseDocumentTx.java) class). In reality there are other layers behind the Document Database but that APIs are not yet documented and probably are too raw to be used for a real use case (unless you're writing a distributed file system)...

The GraphDB stores vertices in the class **[OGraphVertex](http://code.google.com/p/orient/source/browse/trunk/core/src/main/java/com/orientechnologies/orient/core/db/graph/OGraphVertex.java)** just called **V** and edges in **[OGraphEdge](http://code.google.com/p/orient/source/browse/trunk/core/src/main/java/com/orientechnologies/orient/core/db/graph/OGraphEdge.java)** just called **E**. Both classes extend [OGraphElement](http://code.google.com/p/orient/source/browse/trunk/core/src/main/java/com/orientechnologies/orient/core/db/graph/OGraphElement.java) that extends [ODocumentWrapper](http://code.google.com/p/orient/source/browse/trunk/core/src/main/java/com/orientechnologies/orient/core/type/ODocumentWrapper.java).

So you can always query your graph using the OrientDB SQL language and act at lower level if you maintain the constraints of the GraphDB itself:
- Edges must be always bi-directionals
- **[OGraphVertex](http://code.google.com/p/orient/source/browse/trunk/core/src/main/java/com/orientechnologies/orient/core/db/graph/OGraphVertex.java)** (also called **V**) instances store outgoing edges in the property "out" and input edges in "in". Both the properties are declared as OType.LINKSET
- **[OGraphEdge](http://code.google.com/p/orient/source/browse/trunk/core/src/main/java/com/orientechnologies/orient/core/db/graph/OGraphEdge.java)** (also called **E**) instances store outgoing vertex in the property "out" and incoming vertex in "in". Both the properties are declared as OType.LINK

If you're using the [Blueprints API](https://github.com/tinkerpop/blueprints/wiki/Property-Graph-Model) then:
- [Vertex](https://github.com/tinkerpop/blueprints/blob/master/blueprints-core/src/main/java/com/tinkerpop/blueprints/pgm/Vertex.java) is a wrapper of **[OGraphVertex](http://code.google.com/p/orient/source/browse/trunk/core/src/main/java/com/orientechnologies/orient/core/db/graph/OGraphVertex.java)**
- [Edge](https://github.com/tinkerpop/blueprints/blob/master/blueprints-core/src/main/java/com/tinkerpop/blueprints/pgm/Edge.java) is a wrapper of **[OGraphEdge](http://code.google.com/p/orient/source/browse/trunk/core/src/main/java/com/orientechnologies/orient/core/db/graph/OGraphEdge.java)**
- The "label" is stored as "label" property of the OGraphVertex and OGraphEdge

# Manipulate graphs as documents

Since the graph model has been built on top of OrientDB, you can use all the OrientDB features to manipulate graphs even without the graph API.

# SQL

Simple query against vertexes:
```java
    SELECT FROM V WHERE out CONTAINS ( label = 'knows' )
```

Retrieves all the vertices connected to the outgoing edges.
```java
    SELECT out.in AS labels FROM V WHERE out CONTAINS ( label IS NOT NULL )
```

Traverse all the retrieved nodes with name "Tom". The traversal cross the out edges but only where the linked (in) Vertex has label "Ferrari" and then forward to the:
```java
    SELECT out[in.label = 'Ferrari'] FROM v WHERE name = 'Tom'
```

To know more about crossing graph in SQL projections look at [SQL Projections](Document_Field_Part#Use_in_graphs).

Or if you've installed the [Graph(Ed)](http://code.google.com/p/orient/wiki/GraphEdTutorial) you can mix [[Gremlin|Gremlin]] and SQL together:

Simple query against vertexes:
```java
    SELECT GREMLIN( 'current.outE.inV' ) AS labels FROM V WHERE out CONTAINS ( label IS NOT NULL )
```

Get all the friends you know by traversing up 7th level the friends of your social network profile:
```xml
    TRAVERSE friends FROM ( SELECT FROM Profile WHERE name = 'Jay Miner' ) WHERE $depth <= 7
```

Create a couple of vertices and connects them with an edge:
```java
    CREATE VERTEX driver SET name = 'Magnum PI'
    CREATE VERTEX car SET brand = 'Ferrari'
    CREATE EDGE drive FROM #10:2 TO #13:6 SET since = 1980
```

For more information about TRAVERSE command look at [[Traverse operator|SQL-Traverse#using_traverse_with_graph_model_and_api]].

Do you have doubts if the Graph Model fits at the best your needs? Look at [http://code.google.com/p/orient/wiki/UseCases#Document_or_Graph_model?]
