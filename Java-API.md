# Java API

OrientDB is written 100% in Java. You can use the native Java APIs without any driver or adapter.

## Architecture of components

![image](http://www.orientdb.org/images/orientdb-api-stack.png)

OrientDB provides 3 different Java APIs to work with OrientDB. Each one has pros and cons.

## APIs

### Graph API

Use OrientDB as a Graph Database working with Vertices and Edges. Graph API is 100% compliant with <a href="http://www.tinkerpop.com">TinkerPop</a> standard.

API: [Graph API](Graph-Database-Tinkerpop.md)

### Document API

Handles records as documents. Documents are comprised of fields. Fields can be any of the types supported. Does not need a Java domain POJO, as required for the Object Database. Can be used as schema-less or schema-base modes.

API: [Document API](Document-Database.md)


### Object API

It's the JPA like interface where POJO are automatically bound to the database as documents. Can be used in schema-less or schema-based modes.

API: [Object Database](Object-Database.md)


## What to use? Feature Matrix

|    | Graph | Document | Object |
|----|----|----|----|
|API|[Graph API](Graph-Database-Tinkerpop.md)|[Document API](Document-Database.md)|[Object Database](Object-Database.md)|
|Use this if|You work with <b>graphs</b> and want your code to be <b>portable</b> across <b>TinkerPop Blueprints</b> implementations|Your domain fits better the Document Database use case with <b>schema-less structures</b>|If you need a full <b>Object Oriented</b> abstraction that binds all the database entities to <b>POJO</b> (Plain Old Java Object)|
Easy to switch from|Other GraphDBs like Neo4J or Titan. If you used TinkerPop standard OrientDB is a drop-in replacement|Other DocumentDB like MongoDB and CouchDB|JPA applications|
|Java class|<a href="https://github.com/orientechnologies/orientdb/blob/master/graphdb/src/main/java/com/tinkerpop/blueprints/impls/orient/OrientGraph.java">OrientGraph</a>|<a href="http://www.orientechnologies.com/javadoc/latest/index.html?com/orientechnologies/orient/core/db/document/ODatabaseDocumentTx.html">ODatabaseDocumentTx</a>|<a href="http://www.orientechnologies.com/javadoc/latest/index.html?com/orientechnologies/orient/object/db/OObjectDatabaseTx.html">OObjectDatabaseTx</a>|
|Query|Yes|Yes|Yes|
|Schema Less|Yes|Yes|Yes
|Schema full|Yes||Yes|Yes
|Speed<code>*</code>|90%|100%|50%|

<code>*</code> Speed comparison for generic CRUD operations such as query, insertion, update and deletion. Larger is better. 100% is fastest. In general the price of a high level of abstraction is a speed penalty, but remember that Orient is orders of magnitude faster than the classic RDBMS. So using the Object Database gives you a high level of abstraction with much less code to develop and maintain.


## Contents
- [JavaDoc (latest version)](http://www.orientechnologies.com/javadoc/latest/index.html?com/orientechnologies/orient/core/db/document/ODatabaseDocumentTx.html)
- [Graph Database (100% compliant with TinkerPop Blueprints standard)](Graph-Database-Tinkerpop.md)
- [Document-Database](Document-Database.md)
- [Object-Database](Object-Database.md) and [Object to record Java binding](Object-2-Record-Java-Binding.md)
- [Binary-Data](Binary-Data.md)
- [Traverse records](Java-Traverse.md)
- [JDBC](JDBC.md)
- [Use it from Java Web Applications](Java-Web-Apps.md)
- [Manage remote server instance via API](Server-Management-Java.md)
- [Multi Threading](Java-Multi-Threading.md)
- [Fetching-Strategies](Fetching-Strategies.md)
- [Manage the Schema](Schema.md)
- [Hooks - Triggers](Hook.md)
- [Embed the Server](Embedded-Server.md)
- [Graph native implementation](Graph-Database-Raw.md) (Deprecated)
- [Troubleshooting Java API](Troubleshooting-Java.md)

## Which library do I use?

OrientDB comes with some jar files contained in the lib directory
<table><tbody>
  <tr><th>JAR name</th><th>Description</th><td> When required? </td><th>Depends on 3rd party jars</th></tr>
  <tr><td>orient-commons-*.jar</td><td>Library with some utility classes that are not part of OrientDB itself but usable with any kind of project</td><td>Always</td></tr>
  <tr><td>orientdb-core-*.jar</td><td>Core library</td><td>Always</td><td>snappy-*.jar,<br><b>Optional Performance Pack</b>: orientdb-nativeos-*.jar,jna-*.jar and jna-platform-*.jar</td></tr>
  <tr><td>orientdb-client-*.jar</td><td>Remote client</td><td>When your application talks with a remote server</td></tr>
  <tr><td>orientdb-enterprise-*.jar</td><td>Base package with the protocol and network classes shared by client and server</td><td>When your application talks with a remote server</td></tr>
  <tr><td>orientdb-server-*.jar</td><td>Server component</td><td>It's used by the server component. Include it only if you're embedding a server</td></tr>
  <tr><td>orientdb-tools-*.jar</td><td>Contain the console and console commands</td><td>Never, unless you want to execute console command directly by your application. Used by the console application</td></tr>
  <tr><td>orientdb-object-*.jar</td><td>Contain the Object Database interface</td><td>Include it if you're using this interface</td><td>javassist.jar, persistence-api-1.0.jar</td></tr>
  <tr><td>orientdb-graphdb-*.jar</td><td>Contain the GraphDB interface</td><td>Include it if you're using this interface</td><td>blueprints-core-*.jar, blueprints-orient-graph-*.jar</td></tr>
  <tr><td>orientdb-distributed-*.jar</td><td>Contain the distributed plugin</td><td>Include it if you're working with a server cluster</td><td>hazelcast-*.jar</td></tr>
</tbody></table>

## Engines

OrientDB supports pluggable engines. The engine is the first part of the [database URL](Concepts.md#database_url). By default the "plocal" and "memory" are self-registered, while the "remote" requires to link the orient-client.jar library in your classpath.

## Multi-threading

None of the database classes are thread-safe. For this reason use different Database instances in each thread. The local client cache is shared between all threads. When your client is connected to a remote OrientDB Server instance it is always best to work inside a [transaction](Transactions.md). In this way local changes will only be transmitted at commit time while transactions continue to see local changes. For more information: [Multi Threading](Java-Multi-Threading.md).

## Schema APIs

If you are using a database that supports a schema (see the table above), check the [Schema APIs](JavaSchemaAPI.md) page. Schema APIs are common to all databases that support this feature.

## Hooks

Starting from v. 0.9.16 OrientDB supports **hooks**. Hook works like a trigger. Hook lets the user application intercept internal events. See [Hook API](Hook.md).
