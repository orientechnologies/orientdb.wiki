[Previous (Introduction to the NoSQL world)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Introduction-to-the-NoSQL-world) - [Next (Installation)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Installation)

!!! Draft !!!

OrientDB supports document and graph data models which provide extended set of features which can be used to solve various scenarios.

### Document model

Data in this model are stored inside documents. Document is a set of key/value pairs where key allows to access it's value. Value can hold for example primitive data type, embedded document or array of another values. Schema of document is not typicaly enforced therefore it's flexible to changes. Documents are stored into collections in order to group different kinds of data. OrientDB is using the concept of classes and clusters instead of collections for grouping documents which provide several benefits that will be discussed later on. Below is a table which compares document model with classic relational data model:

| Relational model | Document model   | OrientDB document model |
|------------------|------------------|-------------------------|
| Tables           | Collections      | Classes and clusters    |
| Rows             | Documents        | Documents               |         
| Columns          | Key/value pairs  | Key/value pairs         |

### Graph model

Graph represents a structure which consists of vertices that are interconnected by edges. 

[Previous (Introduction to the NoSQL world)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Introduction-to-the-NoSQL-world) - [Next (Installation)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Installation)