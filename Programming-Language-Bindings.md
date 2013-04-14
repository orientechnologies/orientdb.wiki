# One-sentence summary of this page.

## Language bindings

We've 3 kinds of drivers:
- **Native binary remote**, that talks directly against the TCP/IP socket using the [binary protocol](https://github.com/nuvolabase/orientdb/wiki/Network-Binary-Protocol)
- **HTTP REST/JSON**, that talks directly against the TCP/IP socket using the [HTTP protocol](https://github.com/nuvolabase/orientdb/wiki/OrientDB-REST)
- **Java wrapped**, as a layer that links in some way the native Java driver. This is pretty easy for languages that run into the JVM like Scala, Groovy and JRuby

This is the list of the known drivers to use OrientDB through different languages:

### JAVA
- [[Java (native) API|Java-API]]
- [JDBC driver](https://github.com/robfrank/orientdb-jdbc) for legacy and reporting/Business Intelligence applications and [JCA integration](https://github.com/kirpi4ik/orientdb-jca) for J2EE containers

<a href="http://en.wikipedia.org/wiki/JavaScript"><img src="http://upload.wikimedia.org/wikipedia/commons/thumb/9/99/Unofficial_JavaScript_logo_2.svg/150px-Unofficial_JavaScript_logo_2.svg.png" /></a>

### Javascript

- [[Javascript Driver|Javascript-API]] HTTP protocol

### Scala
- Scala runs on top of JVM and it's fully compatible with Java applications like OrientDB.
- [[Scala page|Scala-Language]] offers suggestions and examples to use it without pains.
- [Scala utilities and tests](https://github.com/eptx/OrientDBScala) to help Scala developers using OrientDB

### C Language
- [C language](http://en.wikipedia.org/wiki/C_(programming_language\))
- [OrientDB-C](http://github.com/tglman/orientdb-c) Binary protocol compatibles with C++ and other languages that supports C calls
- [LibOrient](https://github.com/dam2k/liborient) as another Binary protocol driver

<a href="http://www.php.net/"><img src="http://static.php.net/www.php.net/images/php.gif" /></a>
### PHP
- [OrientDB-PHP](https://github.com/AntonTerekhov/OrientDB-PHP) binary protocol and [Doctrine ODM](https://github.com/doctrine/orientdb-odm) High level framework to use OrientDB from PHP

<a href="http://www.ruby-lang.org"><img src="http://www.ruby-lang.org/images/logo.gif" /></a>
### Ruby
- [OrientDB-JRuby](https://github.com/aemadrid/orientdb-jruby) through Java driver
- [OrientDB Client](https://github.com/ryanfields/orient_db_client)
- Ruby binary driver and [OrientDB4R](https://github.com/veny/orientdb4r) Ruby HTTP driver

<a href="http://www.microsoft.com"><img src="http://i.microsoft.com/net/images/chrome/net_logo.jpg" /></a>
### .Net
- [C# binary driver](https://github.com/yojimbo87/OrientDB-NET.binary)
- [.NET HTTP driver](http://netorientdb.codeplex.com/)

<a href="http://www.python.org"><img src="http://www.python.org/images/python-logo.gif" /></a>
### Python
- [PyOrient](https://github.com/mogui/pyorient) is a wrapper over the c library liborient which is a client for the Binary Protocol of the NoSQL Graph-Document DBMS OrientDB (at version 1.0.1).
- [Bulbflow project](http://bulbflow.com) uses [Rexter](https://github.com/tinkerpop/rexster/wiki) Graph HTTP Server to access to OrientDB database. [Configure Rexster for OrientDB](https://github.com/tinkerpop/rexster/wiki/Rexster-Configuration).
- [Python](https://github.com/emehrkay/Compass) HTTP protocol.

<a href="http://nodejs.org"><img src="http://nodejs.org/images/logos/nodejs.png" /></a>
### Node.js
- [orientdb](https://github.com/gabipetrovay/node-orientdb) Binary protocol, in development yet. Branched from [east](https://github.com/yojimbo87/east) 
- [Node-OrientDB](https://github.com/maggiolo00/node-orientdb) HTTP protocol based on JS driver.
- [Gremlin-Node](https://github.com/entrendipity/gremlin-node) to execute Gremlin queries against a remote OrientDB server

<a href="http://clojure.org"><img src="http://clojure.org/space/showimage/clojure-icon.gif" /></a>
### Clojure
- [Clojure binding](https://github.com/eduardoejp/clj-orient) through Java driver and [Clojure binding of Blueprints API](https://github.com/eduardoejp/clj-blueprints)

<a href="http://wuman.github.com/orientdb-android"><img src="https://github.com/wuman/orientdb-android/raw/master/doc/images/orientdb-android-logo.png" /></a>
### Android
- OrientDB-Android is a port/fork of OrientDB for the Android platform by [David Wu](http://blog.wu-man.com/)


## Supported standards

This is the list of the library to use OrientDB by using such standard:

<a href="http://www.tinkerpop.com"><img src="http://www.tinkerpop.com/images/tinkerpop-splash.png" /></a>
### TinkerPop Blueprints
[TinkerPop Blueprints](https://github.com/tinkerpop/blueprints/wiki), the standard for Graph Databases. OrientDB is 100% compliant with latest version

<a href="http://www.oracle.com/technetwork/java/index-jsp-135919.html"><img src="http://service-architecture.static-barryandassociates.com/images/database/jdo-logo.gif" /></a>
### JDO
- [JDO 2.2](http://www.oracle.com/technetwork/java/index-jsp-135919.html) and [JPA 2](http://www.oracle.com/technetwork/articles/javaee/jpa-137156.html)** by using the **[Data Nucleus](http://www.datanucleus.org) adapter: [datanucleus](https://github.com/luigidellaquila/datanucleus-store-orientdb/)

All the trademarks are property of their legal owners.