# Main WIKI page

[![Build Status](https://secure.travis-ci.org/nuvolabase/orientdb.png?branch=master)](https://travis-ci.org/nuvolabase/orientdb)

**NOTE: This page has been moved with a script and therefore some links are not working. Until everything is fixed please refer to the original WiKi: http://code.google.com/p/orient/wiki/Main**

## Are you new in OrientDB?

1. What is OrientDB? Look at [[Presentations]] to know the main features
1. [[Download]] and [[Install|Installation]] OrientDB
1. Start using OrientDB from [[Tutorials]]
1. Have question, troubles, problems? Jump to the [OrientDB User Group](http://groups.google.com/group/orient-database)
1. [Who is using OrientDB in production?](Production_deployments)
1. Interested about the future of OrientDB ? Look at the [Roadmap](https://github.com/nuvolabase/orientdb/issues/milestones)
1. Need [NuvolaBase Professional Support](http://www.nuvolabase.com/site/professional.html)?
1. Need a [course](http://www.nuvolabase.com/site/training.html)?
1. Follow OrientDB at the next [[Events]]!
1. Meet the [[Team]] behind OrientDB

## Reference documentation

- [[Architecture]]
- [[Main concepts|Concepts]]
- [[URL|Concepts#database_url]], [[Record|Concepts#record]], [[Document|Concepts#document]], [[RecordID|Concepts#recordid]], [[Class|Concepts#class]], [[Relationships|Concepts#relationships]], [[Database|Concepts#database]], [[Storage|Concepts#storage]], [[Cluster|Concepts#cluster]], [[Data Segment|Concepts#data_segment]]
- [[Common use cases resolved|Use-Cases]]
- **Hot Topics**
- All the [[Supported types|Types]]
- Object Oriented [[Inheritance]]
- [[Functions]]
- [[Security]] architecture
- [[Indexes]] to speed up searches
- [[Caching]] levels
- [[Distributed Architecture]] clustering multiple OrientDB servers all together. Look also at the [[Distributed Routing]], [[Replication]] and [[Distributed Configuration]]
- [[Logging]] strategies
- ACID [[Transactions]]
- [Binary Data](Binary data management (BLOB))
- [Programming Language Bindings](Drivers and Language Bindings (supported programming languages)) - [[Plugins]]
- [[Configuration and Performance tuning|Performance-Tuning]], [[Profiler]]
- [[Import from RDBMS|Import-From-RDBMS]], how to import Relational exports
- [[Troubleshooting]]
- [Troubleshooting Java](Troubleshooting Java API)

- API
- [[Java APIs|Java-API]]
- [JavaDoc (latest version)](http://www.orientdb.org/releases/latest/javadoc/index.html?com/orientechnologies/orient/core/db/document/ODatabaseDocumentTx.html)
- [[Document Database|Document-Database]]
- [[Object Database|Object-Database]]
- [[Object to record Java binding|Object-2-Record-Java-Binding]]
- [[Graph Database]]
- [[Native raw implementation|Graph-Database-Raw]]
- [[Tinkerpop implementation|Graph-Database-Tinkerpop]] with the usage of Gremlin language
- [[Traverse records|Java-Traverse]]
- [JDBC](JDBC)
- [[Use it from Java Web Applications|Java-Web-Apps]]
- [[Manage remote server instance via API|Server-Management-Java]]
- [[Multi Threading|Java-Multi-Threading]]
- [[Fetching strategies|Fetching-Strategies]]
- [[Manage the Schema|Schema]]
- [[Hooks - Triggers|Hook]]
- [[Embed the Server|Embedded-Server]]
- [[Troubleshooting Java API|Troubleshooting-Java]]
- [[Scala API|Scala-Language]]
- [[Javascript API|Javascript-API]]
- [HTTP RESTful API](OrientDB_REST)

- Query languages:
- [[SQL]]
- [[SQL expression syntax|SQL-Where]] - [[Operators|SQL-Where#operators]] - [[Functions|SQL-Where#functions]]
- [[Select|SQL-Query]] used as command and for queries
- [[Traverse|SQL-Traverse]] to cross records by relationships
- [[Insert|SQL-Insert]] to insert new records
- [[Update|SQL-Update]] to update one or more records
- [[Delete|SQL-Delete]] to delete one or more records
- [[Create Vertex|SQL-Create-Vertex]], [[Create Edge|SQL-Create-Edge]], [[Delete Edge|SQL-Delete-Edge]] and [[Delete Vertex|SQL-Delete-Vertex]] to work with graphs
- [Truncate Class](SQLTruncateClass), [Truncate Cluster](SQLTruncateCluster), [Truncate Record](SQLTruncateRecord)
- [Grant](SQLGrant) and [Revoke](SQLRevoke)
- [[Create Class|SQL-Create-Class]], [[Alter Class|SQL-Alter-Class]], [[Drop Class|SQL-Drop-Class]], [Create Property](SQLCreateProperty), [Alter Property](SQLAlterProperty), [Drop Property](SQLDropProperty)
- [Create Index](SQLCreateIndex), [Rebuild Index](SQLRebuildIndex), [Drop Index](SQLDropIndex)
- [Create Link](SQLCreateLink)
- [Find References](SQLFindReferences)
- [Alter Database](SQLAlterDatabase), [Alter Cluster](SQLAlterCluster)
- [Explain](SQLExplain)
- [[Pagination]]
- [[Pivoting with query|Pivoting-With-Query]]
- [[Syntax|SQL-Syntax]]
- [[Javascript|Javascript-Command]]
- [[Gremlin]] Graph manipulation language

- **Tools**:
- [[DB Server|DB-Server]] - ([roadmap](http://code.google.com/p/orient/issues/list?can=2&q=db&colspec=ID+Type+Status+Priority+Milestone+Owner+Summary&cells=tiles) - [history](http://code.google.com/p/orient/source/browse/trunk/history-db.txt))
- Plugins:
- [[Automatic backup|Automatic-Backup]]
- [[EMail Plugin|Mail-Plugin]]
- [JMX Plugin](JMXPlugin)
- [[Distributed Server Manager|Distributed-Server-Manager]]
- [[Server-side script interpreter|Javascript-Command#enable_server_side_scripting]]
- [HTTP RESTful Protocol](OrientDB_REST)
- [[Network BINARY protocol|Network-Binary-Protocol]]
- [[Wrapping as a Windows Service|Wrapping-As-A-Windows-Service]]
- [OrientDB Studio app](OrientDB_Studio)
- [[Gephi Graph Analysis Visual tool|Gephi]]
- [[Rexster Support and configuration|Rexster]]
- [[Console|Console-Commands]]
- [[Connect|Console-Command-Connect]], [[Disconnect|Console-Command-Disconnect]]
- Database: [[Create Database|Console-Command-Create-Db]], [[Drop Database|Console-Command-Drop-Db]]
- Information: [[Info|Console-Command-Info]], [[Clusters|Console-Command-Clusters]], [[Browse Cluster|Console-Command-Browse-Cluster]],
- [[Info Class|Console-Command-Info-Class]], [[Classes|Console-Command-Classes]], [[Browse Class|Console-Command-Browse-Class]]
- Transactions: [[Begin|Console-Command-Begin]], [[Commit|Console-Command-Commit]], [[Rollback|Console-Command-Rollback]]
- Dictionary: [[Dictionary Keys|Console-Command-Dictionary-Keys]], [[Dictionary Get|Console-Command-Dictionary-Get]], [[Dictionary Put|Console-Command-Dictionary-Put]], [[Dictionary Remove|Console-Command-Dictionary-Remove]]
- [[Load Record|Console-Command-Load-Record]], [[Reload Record|Console-Command-Reload-Record]], [[Display Record|Console-Command-Display-Record]], [[Export Record|Console-Command-Export-Record]]
- [[Export database|Console-Command-Export]], [[Import database|Console-Command-Import]]
- Config: [[Config|Console-Command-Config]], [[Config Get|Console-Command-Config-Get]], [[Config Set|Console-Command-Config-Set]]
- [[Profiler|Console-Command-Profiler]], [[Declare Intent|Console-Command-Declare-Intent]], [[Properties|Console-Command-Properties]], [[Get|Console-Command-Get]], [[Set|Console-Command-Set]]
- [[Freeze Database|Console-Command-Freeze-Db]], [[Release Database|Console-Command-Release-Db]]

- **Misc**:
- [Continuous integration](http://datastorm.com.ua/jenkins/) kindly hosted and managed by Andrey Lomakin

So many Open Source projects lack documentation. Please help us to improve it by writing to the [Group](http://groups.google.com/group/orient-database)!
