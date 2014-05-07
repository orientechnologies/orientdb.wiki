### Welcome to OrientDB Documentation

|Getting Started	|Developers	|Operations	|Reference|
|-----------------------|---------------|---------------|---------|
|[Introduction to OrientDB](Introduction) | [[SQL]]| [[Configuration]] | [[Concepts]]
|[[Installation]]  | [HTTP API](OrientDB-REST) | [[Performance Tuning|Performance tuning]]| [Console](Console-Commands)|
|[First Steps](Tutorial%3A-Introduction-to-the-NoSQL-world) | [Java API](Graph-Database-Tinkerpop)  | [[Upgrade]] | [Studio](https://github.com/orientechnologies/orientdb-studio/wiki) web tool|
|| [Other APIs](Programming-Language-Bindings) | [Import from Relational DB](Import-From-RDBMS) | [Workbench](http://www.orientechnologies.com/enterprise/1.6.2/userguide.html)  (Enterprise Edition) |
|[[Troubleshooting]]: look here before to ask for help | [[Indexes]] | [[Backup and Restore]] | |
| | [[Security]] | [[Export and Import]]  | |
| | [[Functions]] | [[Distributed Architecture]] | |
| [Enterprise Edition](Enterprise-Edition)  |[[ACID Transactions|Transactions]] | [[Network-Binary-Protocol|Network-Binary-Protocol]] | 

Resources:
- [User Group](http://www.orientechnologies.com/active-user-community/) - Have question, troubles, problems?
- [Professional Support](http://orientechnologies.com/support/)
- [Training](http://orientechnologies.com/training/) - Training and classes.
- [Events](http://www.orientechnologies.com/events/) - Follow OrientDB at the next event!
- [[Team]] - Meet the team behind OrientDB
- [[Contribute|Contribute-to-OrientDB]] - Contribute to the project.
- [Who is using OrientDB?](http://www.orientechnologies.com/customers/) - Clients using OrientDB in production.

### Books
- [Getting Started with OrientDB](http://www.packtpub.com/getting-started-with-orientdb-1-3-0/book) - By Claudio Tesoriero. Based on OrientDB v1.3. Learn how to install, configure, use, and deploy OrientDB
Handy manual forEasy to follow step-by-step instructions to understanding OrientDB. And a quick reference for your projects.

## Reference documentation

### General topics
- [[Common Use Cases|Use-Cases]]
  - [[Profiler]]
- [[Supported Data Types|Types]]
- [[Object Oriented Inheritance|Inheritance]]
- [[Caching Levels|Caching]]
- [[Logging Strategies|Logging]]
- [[Binary Data Management (BLOB)|Binary-Data]]

### API


- [[Javascript|Javascript-Command]]
- [[Gremlin]] Graph manipulation language

### **Tools**
- [OrientDB Server](DB-Server)
  - [[Plugins]]:
    - [[Automatic-Backup|Automatic-Backup]]
    - [[EMail Plugin|Mail-Plugin]]
    - [[JMX-Plugin|JMX-Plugin]]
    - [[Distributed Server|Distributed-Configuration]]
    - [[Server-side script interpreter|Javascript-Command#enable_server_side_scripting]]
    - [Write your own](wiki/Extend-Server)
  - [[HTTP RESTful Protocol|OrientDB-REST]]
  - [[Network-Binary-Protocol|Network-Binary-Protocol]]
  - [Secure SSL connections](Using-SSL-with-OrientDB)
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