# One-sentence summary of this page.

# Language bindings

We've 3 kinds of drivers:
- **Native binary remote**, that talks directly against the TCP/IP socket using the binary protocol specified in http://code.google.com/p/orient/wiki/NetworkBinaryProtocol
- **HTTP REST/JSON**, that talks directly against the TCP/IP socket using the HTTP protocol specified in http://code.google.com/p/orient/wiki/OrientDB_REST
- **Java wrapped**, as a layer that links in some way the native Java driver. This is pretty easy for languages that run into the JVM like Scala, Groovy and JRuby

This is the list of the known drivers to use OrientDB through different languages:

<table>
  <tr><td>**<h1>JAVA</h1>**<br/>[[Java (native) API|Java-API]], [JDBC driver](https://github.com/robfrank/orientdb-jdbc) for legacy and reporting/Business Intelligence applications and [JCA integration](https://github.com/kirpi4ik/orientdb-jca) for J2EE containers</td><td>[http://upload.wikimedia.org/wikipedia/commons/thumb/9/99/Unofficial_JavaScript_logo_2.svg/150px-Unofficial_JavaScript_logo_2.svg.png](http://en.wikipedia.org/wiki/JavaScript) <h1>**Javascript**</h1> <br/> [[Javascript Driver|Javascript-API]] HTTP protocol</td><td>[http://www.scala-lang.org/sites/default/files/newsflash_logo.png](http://www.scala-lang.org)<br/>Scala runs on top of JVM and it's fully compatible with Java applications like OrientDB. [[Scala page|Scala-Language]] offers suggestions and examples to use it without pains. [Scala utilities and tests](https://github.com/eptx/OrientDBScala) to help Scala developers using OrientDB</td></tr>
  <tr><td>**<h1>[C language](http://en.wikipedia.org/wiki/C_(programming_language))</h1>** <br/>[OrientDB-C](http://github.com/tglman/orientdb-c) Binary protocol compatibles with C++ and other languages that supports C calls<br/>[LibOrient](https://github.com/dam2k/liborient) as another Binary protocol driver</td><td>[http://static.php.net/www.php.net/images/php.gif](http://www.php.net/) <br/> [OrientDB-PHP](https://github.com/AntonTerekhov/OrientDB-PHP) binary protocol and [Orient CONGOW](https://github.com/congow/Orient) High level framework to use OrientDB from PHP</td><td>[http://www.ruby-lang.org/images/logo.gif](http://www.ruby-lang.org) <br/>[OrientDB-JRuby](https://github.com/aemadrid/orientdb-jruby) through Java driver, [OrientDB Client](https://github.com/ryanfields/orient_db_client) Ruby binary driver and [OrientDB4R](https://github.com/veny/orientdb4r) Ruby HTTP driver</td></tr>
  <tr><td>[http://i.microsoft.com/net/images/chrome/net_logo.jpg](http://www.microsoft.com)<br/> [C# binary driver](https://github.com/yojimbo87/Eastern) and [.NET HTTP protocol](http://netorientdb.codeplex.com/)</td><td>[http://www.python.org/images/python-logo.gif](http://www.python.org)<br/>[PyOrient](https://github.com/mogui/pyorient) is a wrapper over the c library liborient which is a client for the Binary Protocol of the NoSQL Graph-Document DBMS OrientDB (at version 1.0.1).<br/>[Bulbflow project](http://bulbflow.com) uses [Rexter](https://github.com/tinkerpop/rexster/wiki) Graph HTTP Server to access to OrientDB database. [Configure Rexster for OrientDB](https://github.com/tinkerpop/rexster/wiki/Rexster-Configuration).<br/>[Python](https://github.com/emehrkay/Compass) HTTP protocol.</td><td>[http://nodejs.org/images/logos/nodejs.png](http://nodejs.org)<br/> [orientdb](https://github.com/gabipetrovay/node-orientdb) Binary protocol, in development yet. Branched from [east](https://github.com/yojimbo87/east) and  [Node-OrientDB](https://github.com/maggiolo00/node-orientdb) HTTP protocol based on JS driver</td></tr>
  <tr><td>[http://clojure.org/space/showimage/clojure-icon.gif](http://clojure.org) <h1>Clojure</h1><br/>[Clojure binding](https://github.com/eduardoejp/clj-orient) through Java driver and [Clojure binding of Blueprints API](https://github.com/eduardoejp/clj-blueprints)</td><td>[https://github.com/wuman/orientdb-android/raw/master/doc/images/orientdb-android-logo.png](http://wuman.github.com/orientdb-android) OrientDB-Android is a port/fork of OrientDB for the Android platform by [David Wu](http://blog.wu-man.com/)</td></tr>
</table>

# Supported standards

This is the list of the library to use OrientDB by using such standard:

<table>
  <tr><td>[http://www.tinkerpop.com/images/tinkerpop-splash.png](http://www.tinkerpop.com)<br/>**[TinkerPop Blueprints](https://github.com/tinkerpop/blueprints/wiki)**, the standard for Graph Databases. OrientDB is 100% compliant with latest version</td><td>[http://service-architecture.static-barryandassociates.com/images/database/jdo-logo.gif](http://www.oracle.com/technetwork/java/index-jsp-135919.html)<br/>**[JDO 2.2](http://www.oracle.com/technetwork/java/index-jsp-135919.html)** and **[JPA 2](http://www.oracle.com/technetwork/articles/javaee/jpa-137156.html)** by using the **[Data Nucleus](http://www.datanucleus.org)** adapter: https://github.com/luigidellaquila/datanucleus-store-orientdb/</td></tr>
</table>

All the trademarks are property of their legal owners.
