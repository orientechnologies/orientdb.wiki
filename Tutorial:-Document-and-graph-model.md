[Previous (Introduction to the NoSQL world)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Introduction-to-the-NoSQL-world) - [Next (Installation)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Installation)

OrientDB supports both document and graph data models that provide extended set of features that can be used to solve several different scenarios.

### Document model

The data in this model is stored inside documents. A document is a set of key/value pairs (also called fields or properties) where the key allows to access its value. Values can hold, for instance, primitive data types, embedded documents or arrays of other values. Documents are not typically forced to have a schema and therefore they are flexible and easy to change. Also, documents are stored into collections in order to group different kinds of data. OrientDB uses the concept of classes and clusters instead of the one of collections for grouping documents providing several benefits that will be discussed later on. In the table below you can find a comparison between the document model, the classic relational model and the OrientDB document model:

| Relational model | Document model   | OrientDB document model |
|------------------|------------------|-------------------------|
| Tables           | Collections      | Classes and clusters    |
| Rows             | Documents        | Documents               |         
| Columns          | Key/value pairs  | Key/value pairs         |
| Joins            | not available    | Links                   |

### Graph model

A graph represents a network-like structure consisting in vertices (also known as nodes) interconnected by edges (also known as relationships). OrientDB's graph model is represented by the concept of property graph, which defines the following:

 - **vertex** - an entity that can be linked with other vertices and has the following mandatory properties:
   - unique identifier
   - set of incoming edges
   - set of outgoing edges
 - **edge** - an entity that links two vertices and has the following mandatory properties:
   - unique identifier
   - link to incoming vertex (also known as head)
   - link to outgoing vertex (also known as tail)
   - label that defines the type of connection/relationship between head and tail vertex

Mandatory properties aside, each vertex or edge can also hold a set of custom properties that can be defined by us, which might look like vertices and edges being similar to documents. In the table below you can find a comparison between the graph model, the classic relational data model and  the OrientDB graph model:

| Relational model | Graph model            | OrientDB graph    model                  |
|------------------|------------------------|------------------------------------------|
| Tables           | Vertices and Edges set | Vertices and Edges set + sub-types sets  |
| Rows             | Vertices               | Vertices                                 |         
| Columns          | Key/value pairs        | Key/value pairs                          |
| Joins            | Edges                  | Edges                                    |


[Previous (Introduction to the NoSQL world)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Introduction-to-the-NoSQL-world) - [Next (Installation)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Installation)