[Previous (Introduction to the NoSQL world)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Introduction-to-the-NoSQL-world) - [Next (Installation)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Installation)

!!! Draft !!!

OrientDB supports document and graph data models which provide extended set of features which can be used to solve various scenarios.

### Document model

Data in this model are stored inside documents. Document is a set of key/value pairs where key allows to access it's value. Value can hold for example primitive data type, embedded document or array of another values. Schema of document is not typicaly enforced therfore it's flexible to changes. Documents are stored into collections in order to group different kinds of data. Lets compare document model with classic relational data model:

| Relational model | Document model |
|------------------|----------------|
| Table            | Collection     |
| Row              | Document       |
| Column           | Key/value pair |

OrientDB is using classes and clusters instead of collections to group documents and these concepts will be discussed later on.

### Graph model

[Previous (Introduction to the NoSQL world)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Introduction-to-the-NoSQL-world) - [Next (Installation)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Installation)