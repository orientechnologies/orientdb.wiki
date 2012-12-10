# SQL

Althought OrientDB is a NoSQL dbms, it supports SQL as language to execute queries and commands. The choice was made for the main reason that developers already know SQL and they feel more comfortable if start to use something familiar.

Many SQL commands share the [WHERE conditions](SQLWhere). In these examples the SQL keyworks are in uppercase but OrientDB ignore the case when parses.

Bear in mind that field names are case-sensitive. If you have a class !MyClass with a field named 'id', than sql statement {{{SELECT FROM MyClass WHERE ID = 1}}} will always return an empty result set. For the class names, case sensitivity doesn't hold so you can write them in any register.

- [SQL expression syntax](SQLWhere) - [Operators](SQLWhere#Operators) - [Functions](SQLWhere#Functions)
- [Select](SQLQuery) used as command and for queries
- [Traverse](SQLTraverse) to cross records by relationships
- [Insert](SQLInsert) to insert new records
- [Update](SQLUpdate) to update one or more records
- [Delete](SQLDelete) to delete one or more records
- [Create Vertex](SQLCreateVertex) and [Create Edge](SQLCreateEdge) to work with graphs
- [Truncate Class](SQLTruncateClass), [Truncate Cluster](SQLTruncateCluster), [Truncate Record](SQLTruncateRecord)
- [Grant](SQLGrant) and [Revoke](SQLRevoke)
- [Create Class](SQLCreateClass), [Alter Class](SQLAlterClass), [Drop Class](SQLRemoveClass), [Create Property](SQLCreateProperty), [Alter Property](SQLAlterProperty), [Drop Property](SQLRemoveProperty)
- [Create Index](SQLCreateIndex), [Rebuild Index](SQLRebuildIndex), [Drop Index](SQLRemoveIndex)
- [Create Link](SQLCreateLink)
- [Find References](SQLFindReferences)
- [Alter Database](SQLAlterDatabase), [Alter Cluster](SQLAlterCluster)
- [[Pagination]]
- [Syntax](SQLSyntax)