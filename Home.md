## Quick Start
Are you new in OrientDB?

- [Quick Start Guide](https://github.com/orientechnologies/orientdb/wiki/Quick-Start) - Start using OrientDB today!
- [Download](http://www.orientechnologies.com/download/) - Jump directly to the downloads.
- [User Group](http://groups.google.com/group/orient-database) - Have question, troubles, problems?
- [[Clients|Production-Deployments]] - Clients using OrientDB in production.
- [[Roadmap]] - The future of OrientDB
- [Professional Support](http://orientechnologies.com/support.htm)
- [Training](http://orientechnologies.com/training.htm) - Training and classes.
- [[Events]] - Follow OrientDB at the next event!
- [[Team]] - Meet the team behind OrientDB
- [[Contribute|Contribute-to-OrientDB]] - Contribute to the project.

### Books
- [Getting Started with OrientDB](http://www.packtpub.com/getting-started-with-orientdb-1-3-0/book) - By Claudio Tesoriero. Based on OrientDB v1.3. Learn how to install, configure, use, and deploy OrientDB
Handy manual forEasy to follow step-by-step instructions to understanding OrientDB. And a quick reference for your projects.

### Videos
- [Overview](http://www.youtube.com/watch?v=o_7NCiTLVis)
- [Getting Started](https://www.youtube.com/watch?v=X-pXqvVTK6E)
- [Querying](https://www.youtube.com/watch?v=w0VfWljYEbw)
- [Creating a Schema](https://www.youtube.com/watch?v=KzkjKwkpMII)
- [Populating the Database](https://www.youtube.com/watch?v=MeXLuErdDHw)
- [Using the Database](https://www.youtube.com/watch?v=oAeY-pXBi-I)

## Migrations
Look at the [[Upgrade]] page to see the difference between versions and how to upgrade. Below the quick link to the upgrade of last versions:
- [Migration from version 1.5.x to version 1.6.x](wiki/Migration-from-1.5.x-to-1.6.x)
- [Migration from version 1.4.x to version 1.5.x](wiki/Migration-from-1.4.x-to-1.5.x)
- [Migration from version 1.3.x to version 1.4.x](wiki/Migration-from-1.3.x-to-1.4.x)

## Reference documentation

### General
- [[Main concepts|Concepts]]
  - [[URL|Concepts#database_url]], [[Record|Concepts#record]], [[Document|Concepts#document]], [[RecordID|Concepts#recordid]], [[Class|Concepts#class]], [[Relationships|Concepts#relationships]], [[Database|Concepts#database]], [[Storage|Concepts#storage]], [[Cluster|Concepts#cluster]], [[Data Segment|Concepts#data_segment]]
- [[Common use cases resolved|Use-Cases]]
- Languages
 - [[Drivers and Language Bindings (supported programming languages)|Programming-Language-Bindings]]
 - [[Plugins]]
- Configuration and tuning
 - [[Configuration]]
 - [[Performance tuning]]
 - [[Profiler]]
- [[Import-From-RDBMS|Import-From-RDBMS]], how to import Relational exports
- [[Troubleshooting]]:
  - [[Troubleshooting Java API|Troubleshooting-Java]]
- [[Project development cycle|Project-development-cycle]]

### **Hot Topics**
- All the [[Supported types|Types]]
- Object Oriented [[Inheritance]]
- [[Functions]]
- [[Security]] architecture
- [[Indexes]] to speed up searches
- [[Caching]] levels
- [[Distributed Architecture]] clustering multiple OrientDB servers all together. Look also at the [[Distributed Routing]], [[Replication]] and [[Distributed Configuration]]
- [[Logging]] strategies
- ACID [[Transactions]]
- [[Binary data management (BLOB)|Binary-Data]]

### API
- [[Java|Java-API]]
  - [JavaDoc (latest version)](http://www.orientechnologies.com/javadoc/latest/index.html?com/orientechnologies/orient/core/db/document/ODatabaseDocumentTx.html)
  - [[Graph Database (100% compliant with TinkerPop Blueprints standard)|Graph-Database-Tinkerpop]]
  - [[Document-Database|Document-Database]]
  - [[Object-Database|Object-Database]] and [[Object to record Java binding|Object-2-Record-Java-Binding]]
  - [[Graph native implementation|Graph-Database-Raw]] (Deprecated)
  - [[Traverse records|Java-Traverse]]
  - [[JDBC]]
  - [[Use it from Java Web Applications|Java-Web-Apps]]
  - [[Manage remote server instance via API|Server-Management-Java]]
  - [[Multi Threading|Java-Multi-Threading]]
  - [[Fetching-Strategies|Fetching-Strategies]]
  - [[Manage the Schema|Schema]]
  - [[Hooks - Triggers|Hook]]
  - [[Embed the Server|Embedded-Server]]
  - [[Troubleshooting Java API|Troubleshooting-Java]]
- [[HTTP|OrientDB-REST]]
- [[Javascript|Javascript-API]]
- [PHP](https://github.com/AntonTerekhov/OrientDB-PHP)
- [NodeJS](https://github.com/nitrog7/node-orientdb)
    - [Document API](https://github.com/nitrog7/node-orientdb/wiki/Document-Database)
    - [Graph API](https://github.com/nitrog7/node-orientdb/wiki/Graph-Database)
    - [Tutorial with ExpressJS](https://github.com/nitrog7/node-orientdb/wiki/ExpressJS-and-OrientDB)
- [[Scala|Scala-Language]]
- [[Other Languages|Programming-Language-Bindings]]

### Query languages
- [[SQL]]
  - [[SQL expression syntax|SQL-Where]] - [[Operators|SQL-Where#operators]] - [[Functions|SQL-Where#functions]]
  - [[Select|SQL-Query]] used as command and for queries
  - [[Traverse|SQL-Traverse]] to cross records by relationships
  - [[Insert|SQL-Insert]] to insert new records
  - [[Update|SQL-Update]] to update one or more records
  - [[Delete|SQL-Delete]] to delete one or more records
  - [[Create Vertex|SQL-Create-Vertex]], [[Create Edge|SQL-Create-Edge]], [[Delete Edge|SQL-Delete-Edge]] and [[Delete Vertex|SQL-Delete-Vertex]] to work with graphs
  - [[Truncate Class|SQL-Truncate-Class]], [[Truncate Cluster|SQL-Truncate-Cluster]], [[Truncate Record|SQL-Truncate-Record]]
  - [[Grant|SQL-Grant]] and [[Revoke|SQL-Revoke]]
  - [[Create Cluster|SQL-Create-Cluster]], [[Drop Cluster|SQL-Drop-Cluster]],
  - [[Create Class|SQL-Create-Class]], [[Alter Class|SQL-Alter-Class]], [[Drop Class|SQL-Drop-Class]], [[Create Property|SQL-Create-Property]], [[Alter Property|SQL-Alter-Property]], [[Drop Property|SQL-Drop-Property]]
  - [[Create Index|SQL-Create-Index]], [[Rebuild Index|SQL-Rebuild-Index]], [[Drop Index|SQL-Drop-Index]]
  - [[Create Link|SQL-Create-Link]]
  - [[Find References|SQL-Find-References]]
  - [[Alter Database|SQL-Alter-Database]], [[Alter Cluster|SQL-Alter-Cluster]]
  - [[Explain|SQL-Explain]]
  - [[Pagination]]
  - [[Pivoting-With-Query|Pivoting-With-Query]]
  - [[Syntax|SQL-Syntax]]
- [[Javascript|Javascript-Command]]
- [[Gremlin]] Graph manipulation language

### **Tools**
- [[DB-Server|DB-Server]] - ([roadmap](http://code.google.com/p/orient/issues/list?can=2&q=db&colspec=ID+Type+Status+Priority+Milestone+Owner+Summary&cells=tiles) - [history](http://code.google.com/p/orient/source/browse/trunk/history-db.txt))
  - Plugins:
    - [[Automatic-Backup|Automatic-Backup]]
    - [[EMail Plugin|Mail-Plugin]]
    - [[JMX-Plugin|JMX-Plugin]]
    - [[Distributed Server|Distributed-Configuration]]
    - [[Server-side script interpreter|Javascript-Command#enable_server_side_scripting]]
    - [Write your own](wiki/Extend-Server)
  - [[HTTP RESTful Protocol|OrientDB-REST]]
  - [[Network-Binary-Protocol|Network-Binary-Protocol]]
  - [[Wrapping-As-A-Windows-Service|Wrapping-As-A-Windows-Service]]
- [[OrientDB Studio app|OrientDB-Studio]]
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
  - [[Backup database|Console-Command-Backup]], [[Restore database|Console-Command-Restore]], [[Export database|Console-Command-Export]], [[Import database|Console-Command-Import]]
  - Config: [[Config|Console-Command-Config]], [[Config Get|Console-Command-Config-Get]], [[Config Set|Console-Command-Config-Set]]
  - [[Console Command Profiler|Profiler]], [[Declare Intent|Console-Command-Declare-Intent]], [[Properties|Console-Command-Properties]], [[Get|Console-Command-Get]], [[Set|Console-Command-Set]]
  - [[Freeze Database|Console-Command-Freeze-Db]], [[Release Database|Console-Command-Release-Db]]

### **Misc**
- [Continuous integration] (http://helios.orientechnologies.com/)

So many Open Source projects lack documentation. Please help us to improve it by writing to the [Group](http://groups.google.com/group/orient-database)!