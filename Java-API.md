OrientDB is written 100% in Java. You can use the native Java APIs without any driver or adapter. 

## Contents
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

First of all need to choose the database type to use by checking what you need:

[[http://www.orientdb.org/images/orientdb-api-stack.png]]

## Database types

  <tr><th>Type</th><th>Use this if</th><th>Description</th><th>Java class</th><th>Query</th><th>Schema Less</th><th>Schema full</th><th>Speed<code>*</code></th></tr>

### Graph API

|API|[[Graph API|Graph-Database-Tinkerpop]]|
|----|----|
|Use this if|If you work with <b>graphs</b> and want your code to be <b>portable</b> across <b>TinkerPop Blueprints</b> implementations|
|Description|The bridge to use OrientDB with all <a href="http://www.tinkerpop.com">TinkerPop technologies</a>|
|Java class|<a href="https://github.com/tinkerpop/blueprints/blob/master/blueprints-orient-graph/src/main/java/com/tinkerpop/blueprints/impls/orient/OrientGraph.java">OrientGraph</a>|
|Query|Yes|
|Schema Less|Yes
|Schema full|Yes|
|Speed<code>*</code>|90%|

### Document API

|API|[[Document API|Document-Database]]|
|----|----|
|Use this if|If you need <b>high performance</b> and/or work with <b>schema-less structures</b>.|
|Description|Handles records as documents. Documents are comprised of fields. Fields can be any of the types supported. Does not need a Java domain POJO, as required for the Object Database. Can be used as schema-less or schema-base modes|
|Java class|<a href="http://www.orientechnologies.com/javadoc/latest/index.html?com/orientechnologies/orient/core/db/document/ODatabaseDocumentTx.html">ODatabaseDocumentTx</a>|
|Query|Yes|
|Schema Less|Yes
|Schema full|Yes|
|Speed<code>*</code>|100%|


### Object API

|API|[[Object Database]]|
|----|----|
|Use this if|If you need a full <b>Object Oriented</b> abstraction that binds all the database entities to <b>POJO</b> (Plain Old Java Object)|
|Description|It's the higher level database. Able to store and retrieve POJOs transparently. Under the hood, it uses the Document Database to store object information. Can be used in schema-less or schema-based modes|
|Java class|<a href="http://www.orientechnologies.com/javadoc/latest/index.html?com/orientechnologies/orient/object/db/OObjectDatabaseTx.html">OObjectDatabaseTx</a>|
|Query|Yes|
|Schema Less|Yes
|Schema full|Yes|
|Speed<code>*</code>|50%|

<code>*</code> Speed comparison for generic CRUD operations such as query, insertion, update and deletion. Larger is better. 100% is fastest. In general the price of a high level of abstraction is a speed penalty, but remember that Orient is orders of magnitude faster than the classic RDBMS. So using the Object Database gives you a high level of abstraction with much less code to develop and maintain.

## JavaDoc

Browse the [Orient DB API JavaDoc](http://www.orientechnologies.com/javadoc/latest/index.html).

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

OrientDB supports pluggable engines. The engine is the first part of the [[database URL|Concepts#database_url]]. By default the "plocal" and "memory" are self-registered, while the "remote" requires to link the orient-client.jar library in your classpath.

## Multi-threading

None of the database classes are thread-safe. For this reason use different Database instances in each thread. The local client cache is shared between all threads. When your client is connected to a remote OrientDB Server instance it is always best to work inside a [[transaction|Transactions]]. In this way local changes will only be transmitted at commit time while transactions continue to see local changes. For more information: [[Multi Threading|Java-Multi-Threading]].

## Schema APIs

If you are using a database that supports a schema (see the table above), check the [Schema APIs](JavaSchemaAPI) page. Schema APIs are common to all databases that support this feature.

## Hooks

Starting from v. 0.9.16 OrientDB supports **hooks**. Hook works like a trigger. Hook lets the user application intercept internal events. See [[Hook API|Hook]].