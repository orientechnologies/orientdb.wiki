[Previous (Introduction to the NoSQL world)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Introduction-to-the-NoSQL-world) - [Next (Installation)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Installation)

OrientDB icosupports document and graph data models which provide extended set of features which can be used to solve various scenarios.

### Document model

Data in this model are stored inside documents. Document is a set of key/value pairs (also called fields or properties) where key allows to access it's value. Value can hold for example primitive data type, embedded document or array of another values. Schema of document is not typicaly enforced therefore it's flexible to changes. Documents are stored into collections in order to group different kinds of data. OrientDB is using the concept of classes and clusters instead of collections for grouping documents which provide several benefits that will be discussed later on. Below is a table which compares document model with classic relational data model:

| Relational model | Document model   | OrientDB document model |
|------------------|------------------|-------------------------|
| Tables           | Collections      | Classes and clusters    |
| Rows             | Documents        | Documents               |         
| Columns          | Key/value pairs  | Key/value pairs         |
| Joins            | not available    | Links                   |

### Graph model

Graph represents a network like structure which consists of vertices (also known as nodes) interconnected by edges (also known as relationships). OrientDB's graph model is represented by a concept of property graph. This concept defines the following:

 - **vertex** - is an entity which can be linked with other vertices and has the following mandatory properties:
   - unique identifier
   - set of incoming edges
   - set of outgoing edges
 - **edge** - is an entity which links two vertices and has the following mandatory properties:
   - unique identifier
   - link to incoming (also known as head) vertex
   - link to outgoing (also known as tail) vertex
   - label which defines the type of connection/relationship between head and tail vertex

Apart from mandatory ones, each vertex or edge can also hold a set of custom properties which can be defined by us which might look like vertices and edges being similar to documents. Below is a table which compares graph model with classic relational data model:

| Relational model | Graph model            | OrientDB graph    model                  |
|------------------|------------------------|------------------------------------------|
| Tables           | Vertices and Edges set | Vertices and Edges set + sub-types sets  |
| Rows             | Vertices               | Vertices                                 |         
| Columns          | Key/value pairs        | Key/value pairs                          |
| Joins            | Edges                  | Edges and Links                          |


[Previous (Introduction to the NoSQL world)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Introduction-to-the-NoSQL-world) - [Next (Installation)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Installation)