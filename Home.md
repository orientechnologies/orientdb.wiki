# Main WIKI page

[![Build Status](https://secure.travis-ci.org/nuvolabase/orientdb.png?branch=master)](https://travis-ci.org/nuvolabase/orientdb)

**NOTE: This page has been moved with a script and therefore some links are not working. Until everything is fixed please refer to the original WiKi: http://code.google.com/p/orient/wiki/Main**

## Are you new in OrientDB?

1. What is OrientDB? Look at [[Presentations]] to know the main features
1. [[Download]] and [Install](Installation) OrientDB
1. Start using OrientDB from [[Tutorials]]
1. Have question, troubles, problems? Jump to the [OrientDB User Group](http://groups.google.com/group/orient-database)
1. [Who is using OrientDB in production?](Production_deployments)
1. Interested about the future of OrientDB ? Look at the [[Roadmap]]
1. Need [NuvolaBase Professional Support](http://www.nuvolabase.com/site/professional.html)?
1. Need a [course](http://www.nuvolabase.com/site/training.html)?
1. Follow OrientDB at the next [[Events]]!
1. Meet the [[Team]] behind OrientDB

## Reference documentation

- [[Architecture]]
- [Main concepts](Concepts)
- [URL](Concepts#Database_URL), [Record](Concepts#Record), [Document](Concepts#Document), [RecordID](Concepts#RecordID), [Class](Concepts#Class), [Relationships](Concepts#Relationships), [Database](Concepts#Database), [Storage](Concepts#Storage), [Cluster](Concepts#Cluster), [Data Segment](Concepts#Data_Segment)
- [Common use cases resolved](Use Cases)
- **Hot Topics**
- All the [Supported types](Types)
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
- [Configuration and Performance tuning](Performance Tuning), [[Profiler]]
- [Import from RDBMS](ImportFromRDBMS), how to import Relational exports
- [[Troubleshooting]]
- [Troubleshooting Java](Troubleshooting Java API)

- API
- [Java APIs](JavaAPI)
- [JavaDoc (latest version)](http://www.orientdb.org/releases/latest/javadoc/index.html?com/orientechnologies/orient/core/db/document/ODatabaseDocumentTx.html)
- [[Document Database|Document Database]]
- [[Object Database|Object Database]]
- [Object to record Java binding](Object2RecordJavaBinding)
- [[Graph Database]]
- [[Graph Database Raw|Native raw implementation]]
- [[Graph Database Tinkerpop|Tinkerpop implementation]] with the usage of Gremlin language
- [[Java Traverse|Traverse records]]
- [JDBC](JDBC)
- [[Java Web Apps|Use it from Java Web Applications]]
- [[Server Management Java|Manage remote server instance via API]]
- [[Java Multi Threading|Multi Threading]]
- [[Fetching Strategies|Fetching strategies]]
- [[Schema|Manage the Schema]]
- [[Hook|Hooks - Triggers]]
- [[Embedded Server|Embed the Server]]
- [[Troubleshooting Java|Troubleshooting Java API]]
- [[Scala Language|Scala API]]
- [Javascript API](JavascriptAPI)
- [HTTP RESTful API](OrientDB_REST)

- Query languages:
- [[SQL]]
- [SQL expression syntax](SQLWhere) - [Operators](SQLWhere#Operators) - [Functions](SQLWhere#Functions)
- [Select](SQLQuery) used as command and for queries
- [Traverse](SQLTraverse) to cross records by relationships
- [Insert](SQLInsert) to insert new records
- [Update](SQLUpdate) to update one or more records
- [Delete](SQLDelete) to delete one or more records
- [Create Vertex](SQLCreateVertex), [Create Edge](SQLCreateEdge), [Delete Edge](SQLDeleteEdge) and [Delete Vertex](SQLDeleteVertex) to work with graphs
- [Truncate Class](SQLTruncateClass), [Truncate Cluster](SQLTruncateCluster), [Truncate Record](SQLTruncateRecord)
- [Grant](SQLGrant) and [Revoke](SQLRevoke)
- [Create Class](SQLCreateClass), [Alter Class](SQLAlterClass), [Drop Class](SQLDropClass), [Create Property](SQLCreateProperty), [Alter Property](SQLAlterProperty), [Drop Property](SQLDropProperty)
- [Create Index](SQLCreateIndex), [Rebuild Index](SQLRebuildIndex), [Drop Index](SQLDropIndex)
- [Create Link](SQLCreateLink)
- [Find References](SQLFindReferences)
- [Alter Database](SQLAlterDatabase), [Alter Cluster](SQLAlterCluster)
- [Explain](SQLExplain)
- [[Pagination]]
- [[Pivoting With Query|Pivoting with query]]
- [Syntax](SQLSyntax)
- [[Javascript Command|Javascript]]
- [[Gremlin]] Graph manipulation language

- **Tools**:
- [DB Server](DBServer) - ([roadmap](http://code.google.com/p/orient/issues/list?can=2&q=db&colspec=ID+Type+Status+Priority+Milestone+Owner+Summary&cells=tiles) - [history](http://code.google.com/p/orient/source/browse/trunk/history-db.txt))
- Plugins:
- [[Automatic Backup|Automatic backup]]
- [[Mail Plugin|EMail Plugin]]
- [JMX Plugin](JMXPlugin)
- [[Distributed Server Manager|Distributed Server Manager]]
- [Server-side script interpreter](JavascriptCommand#Enable_Server_side_scripting)
- [HTTP RESTful Protocol](OrientDB_REST)
- [[Network Binary Protocol|Network BINARY protocol]]
- [Wrapping as a Windows Service](WrappingAsAWindowsService)
- [OrientDB Studio app](OrientDB_Studio)
- [[Gephi|Gephi Graph Analysis Visual tool]]
- [[Rexster|Rexster Support and configuration]]
- [[Console Commands|Console]]
- [[Console Command Connect|Connect]], [[Console Command Disconnect|Disconnect]]
- Database: [[Console Command Create Db|Create Database]], [[Console Command Drop Db|Drop Database]]
- Information: [[Console Command Info|Info]], [[Console Command Clusters|Clusters]], [[Console Command Browse Cluster|Browse Cluster]],
- [[Console Command Info Class|Info Class]], [[Console Command Classes|Classes]], [[Console Command Browse Class|Browse Class]]
- Transactions: [[Console Command Begin|Begin]], [[Console Command Commit|Commit]], [[Console Command Rollback|Rollback]]
- Dictionary: [[Console Command Dictionary Keys|Dictionary Keys]], [[Console Command Dictionary Get|Dictionary Get]], [[Console Command Dictionary Put|Dictionary Put]], [[Console Command Dictionary Remove|Dictionary Remove]]
- [[Console Command Load Record|Load Record]], [[Console Command Reload Record|Reload Record]], [[Console Command Display Record|Display Record]], [[Console Command Export Record|Export Record]]
- [[Console Command Export|Export database]], [[Console Command Import|Import database]]
- Config: [[Console Command Config|Config]], [[Console Command Config Get|Config Get]], [[Console Command Config Set|Config Set]]
- [[Console Command Profiler|Profiler]], [[Console Command Declare Intent|Declare Intent]], [[Console Command Properties|Properties]], [[Console Command Get|Get]], [[Console Command Set|Set]]
- [[Console Command Freeze Db|Freeze Database]], [[Console Command Release Db|Release Database]]

- **Misc**:
- [Continuous integration](http://datastorm.com.ua/jenkins/) kindly hosted and managed by Andrey Lomakin

So many Open Source projects lack documentation. Please help us to improve it by writing to the [Group](http://groups.google.com/group/orient-database)!