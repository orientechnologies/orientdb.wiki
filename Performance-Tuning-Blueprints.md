This guide is specific for the [[TinkerPop Blueprints Graph Database|Graph-Database-Tinkerpop]]. Please be sure to read the generic guide to the [[Performance-Tuning|Performance-Tuning]].

## Connect to the database locally

Local connection is much faster than remote. So use "local" or "plocal" based on the storage engine used on database creation. If you need to connect to the database from the network you can use the [["Embed the server technique"|Embedded-Server]].

## Avoid putting properties on edges
Even though supports properties on edges, this is much expensive because it creates a new record per edge. So if you need them you've to know that the database will be bigger and insertion time will be much longer.

## Set properties all together
It's much lighter to set properties in block than one by one. Look at this paragraph: [[Graph-Database-Tinkerpop#setting-multiple-properties]].

## Set properties on vertex and edge creation
It's even faster if you set properties directly on creation of vertices and edges. Look at this paragraph: [[Graph-Database-Tinkerpop#create-element-and-properties]].

## Massive Insertion

See [[Generic improvement on massive insertion|Performance-Tuning#massive_insertion]]. To access to the underlying database use:

    ODatabaseDocumentTx db = database.getRawGraph();
    db.declareIntent( new OIntentMassiveInsert() );
  
    // YOUR MASSIVE INSERTION
 
    db.declareIntent( null );

## Avoid transactions if you can

Use the OrientGraphNoTx implementation that doesn't use transaction at all. OrientGraphNoTx is not compatible with OrientBatchGraph so use it plain:

    OrientGraphNoTx graph = new OrientGraphNoTx("local:/tmp/mydb");

## Use the schema

Even if you can model your graph with only the entities (V)ertex and (E)dge it's much better to use schema for your types extending Vertex and Edge classes. In this way traversing will be faster and vertices and edges will be split on different files. For more information look at: [[Graph Schema]].

Example:

    OClass account = graph.createVertexType("Account");
    Vertex v = graph.addVertex("class:Account");

## Use indexes to lookup vertices by an ID

If you've your own ID on vertices and you need to lookup them to create edges then create an index against it:

    graph.createKeyIndex("id", Vertex.class, new Parameter("class", "Account"));

If the ID is unique then create an UNIQUE index that is much faster and lighter:

    graph.createKeyIndex("id", Vertex.class, new Parameter("type", "UNIQUE"), new Parameter("class", "Account"));

To lookup vertices by ID:

    for( Vertex v : graph.getVertices("Account.id", "23876JS2") ) {
      System.out.println("Found vertex: " + v );
    }

For more information look at: https://github.com/tinkerpop/blueprints/wiki/OrientDB-Implementation