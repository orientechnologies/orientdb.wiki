# SQL

Although OrientDB is a NoSQL DBMS, it supports SQL as language to execute queries and commands. The choice was made for the main reason that most developers already know SQL and they feel more comfortable using something familiar at first. However there are few differences covered in [[OrientDB-SQL-dialect]].

Many SQL commands share the [[WHERE conditions|SQL-Where]]. In these examples the SQL keywords are in uppercase but OrientDB ignore the case when parses.

Bear in mind that field names are case-sensitive. If you have a class <code>MyClass</code> with a field named <code>id</code>, then the SQL statement <code>SELECT FROM MyClass WHERE ID = 1</code> will always return an empty result set. For the class names, case sensitivity doesn't hold so you can write them in any case.

- [[SQL expression syntax|SQL-Where]] - [[Operators|SQL-Where#operators]] - [[Functions|SQL-Where#functions]]
- [[Select|SQL-Query]] used as command and for queries
- [[Traverse|SQL-Traverse]] to cross records by relationships
- [[Insert|SQL-Insert]] to insert new records
- [[Update|SQL-Update]] to update one or more records
- [[Delete|SQL-Delete]] to delete one or more records
- [[Create Vertex|SQL-Create-Vertex]] and [[Create Edge|SQL-Create-Edge]] to work with graphs
- [[Truncate Class|SQL-Truncate-Class]], [[Truncate Cluster|SQL-Truncate-Cluster]], [[Truncate Record|SQL-Truncate-Record]]
- [[Grant|SQL-Grant]] and [[Revoke|SQL-Revoke]]
- [[Create Class|SQL-Create-Class]], [[Alter Class|SQL-Alter-Class]], [Drop Class](SQLRemoveClass), [[Create Property|SQL-Create-Property]], [[Alter Property|SQL-Alter-Property]], [Drop Property](SQLRemoveProperty)
- [[Create Index|SQL-Create-Index]], [[Rebuild Index|SQL-Rebuild-Index]], [Drop Index](SQLRemoveIndex)
- [[Create Link|SQL-Create-Link]]
- [[Find References|SQL-Find-References]]
- [[Alter Database|SQL-Alter-Database]], [[Alter Cluster|SQL-Alter-Cluster]]
- [[Pagination]]
- [[OrientDB-SQL-dialect]]
- [[Syntax|SQL-Syntax]]