- [Storage](#storage)
- [Cluster](#cluster)
- [Data Segment](#data-segment)
- [Record](#record)
  - [RecordID](#recordid)
  - [Record version](#record-version)
- [Class](#class)
  - [Abstract Class](#abstract-class)
  - [When to use class or cluster in queries?](#when-to-use-class-or-cluster-in-queries)
- [Relationships](#relationships)
  - [Referenced relationships](#referenced-relationships)
      - [1-1 and N-1 referenced relationships](#1-1-and-n-1-referenced-relationships)
      - [1-N and N-M referenced relationships](#1-n-and-n-m-referenced-relationships)
  - [Embedded relationships](#embedded-relationships)
      - [1-1 and N-1 embedded relationships](#1-1-and-n-1-embedded-relationships)
      - [1-N and N-M embedded relationships](#1-n-and-n-m-embedded-relationships)
  - [Inverse Relationships](#inverse-relationships)
- [Database](#database)
  - [Database URL](#database-url)
  - [Database Usage](#database-usage)

# <a name="wiki-Storage">Storage</a>

OrientDB is a database. The data can be stored in memory or on disks. This is configured using:
- **local** or **[plocal](plocal-storage-components)**, where the access is made in the same process
- **remote**, by using the network to access a remote storage
- **memory**, all data remains in memory

A Storage is composed of multiple [Cluster](#Cluster) and [Data Segments](#Data_Segment). 

OrientDB provides utilities and API's to help you move physical files on the disk. To prevent data corruption, you must always use the OrientDB tools/API's to move physical files.

![](http://www.orientdb.org/images/orientdb-storage.png)

# <a name="wiki-Cluster">Cluster</a>

OrientDB uses **clusters** to store links to the data. A cluster is a generic way to group records. It is a concept that does not exist in the Relational world, so it is something that readers from the relational world should pay particular attention to. 

You can use a cluster to group all the records of a certain type, or by a specific value. Here are some examples of how clusters may be used:
- Use the cluster "Person" to group all the records of type "Person". This may at first look very similar to the RDBMS tables, but be aware that the concept is quite different.
- Use the cluster "Cache" to group all the records most accessed.
- Use the cluster "Today" to group all the records created today.
- Use the cluster "!CityCar" to group all the city cars.

If you have a background from the RDBMS world, you may benefit to think of a cluster as a table (at least in the beginning). OrientDB uses a cluster per "class" by default, so the similarities may be striking at first. However, as you get more advanced, we strongly recommend that you spend some time understanding clustering and how it differs from RDBMS tables.

A cluster can be local (physical) or in-memory. 

**Note: If you used an earlier version of OrientDB. The concept of "Logical Clusters" are not supported after the introduction of version 1.0.**

## <a name="wiki-Local_Physical_Cluster">Local Physical Cluster</a>

The cluster is mapped 1-by-2 to files in the underlying File System. The local physical cluster uses two or more files: One or more files with extension "ocl" (OrientDB Cluster) and only one file with the extension "och" (OrientDB Cluster Holes).

For example, if you create the "Person" cluster, the following files will be created in the folder that contains your database:
- person.0.ocl
- person.och

The first file contains the pointers to the record content in ODA (OrientDB Data Segment). The '0' in the name indicates that more successive data files can be created for this cluster. You can split a physical cluster into multiple real files. This behavior depends on your configuration. When a cluster file is full, a new file will be used. 

The second file is the "Hole" file that stores the holes in the cluster caused by deleted data.

**NOTE (again, but very important): You can move real files in your file system only by using the OrientDB APIs.**

## <a name="wiki-In-Memory_cluster">In-Memory cluster</a>

The information stored in "In-Member clusters" is volatile (that is, it is never stored to disk). Use this cluster only to work with temporary data. If you need an In-Memory database, create it as an In-memory Database. In-memory databases have only In-memory clusters.

# <a name="wiki-Data_Segment">Data Segment</a>

OrientDB uses **data segments** to store the record content. The data segment behaves similar to the physical cluster files: it uses two or more files. One or multiple files with the extension "oda" (OrientDB Data) and only one file with the extension "odh" (OrientDB Data Holes).

By default OrientDB creates the first data segment named "default". In the folder that contains your database you will find the following files:
- default.0.oda
- default.odh

The first file is the one that contains the real data. The '0' in the name indicates that more successive data files can be created for this cluster. You can split a data segment into multiple real files. This behavior depends on your configuration. When a data segment file is full, a new file will be used.

**NOTE (again, but it can't be said too many times): You can move real files in your file system only by using the OrientDB APIs.**

Interaction between components: load record use case:

![](http://www.orientdb.org/images/orientdb-loadrecord.png)

# <a name="wiki-Record">Record</a>

A record is the smallest unit that can be loaded from and stored into the database.

## <a name="wiki-Record_types">Record types</a>

There are several types of records.

### <a name="wiki-Document">Document</a>

Documents are the most flexible record available in OrientDB. They are softly typed and are defined by schema classes with the defined constraints, but can be used also in schema-less mode. Documents handle fields in a flexible way. A Document can be easily imported and exported in JSON format. Below is an example of a Document in JSON format:

```json
{
  "name": "Jay",
  "surname": "Miner",
  "job": "Developer",
  "creations": [
    { "name": "Amiga 1000",
      "company": "Commodore Inc."
    },
    { "name": "Amiga 500",
      "company": "Commodore Inc."
    }
  ]
}
```
OrientDB Documents support complex [relationships](#Relationships). From a programmer's perspective this can be seen as a sort of persistent Map<String,Object>.

### <a name="wiki-Flat">Flat</a>

Records are strings. No fields are supported, no indexing, no schema.

## <a name="wiki-RecordID">RecordID</a>

In OrientDB, each record has an auto assigned Unique ID. The RecordID (or RID) is composed in this way:
```
#[<cluster>:<position>]
```

Where:
- cluster, is the cluster id. Positive numbers mean persistent records. Negative numbers mean temporary records, like those used in result sets for queries that use projections.
- position, is the absolute position of the record inside a cluster.

*NOTE: After the 1.0rc4 release, the prefix character # is mandatory to recognize a RecordID.*

The record never looses its identity unless is deleted. Once deleted its identity could be recycled and assigned to a new record. See [Inverse relationships](#Inverse_relationships) to learn more about this.

You can access a record directly by its RecordID. For this reason you don't need to create a field as a primary key like in a Relational DBMS.

## <a name="wiki-Record_version">Record version</a>

Each record maintains its own version number that is incremented at every update. When a record is created, the version is zero. In optimistic transactions the version is checked in order to avoid conflicts at commit time.

# <a name="wiki-Class">Class</a>

A Class is a concept taken from the [Object Oriented paradigm](http://en.wikipedia.org/wiki/Object-oriented_programming). In OrientDB it defines a type of record. It's the closest concept to a Relational DBMS Table. Classes can be schema-less, schema-full or mixed.

A class can inherit from another, creating a tree of classes. [Inheritance](http://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming)) means that the sub-class extends the parent one, inheriting all the attributes.

Each class has its own [clusters](#Cluster). A class must have at least one cluster defined (its default cluster), but can support multiple ones. In this case by default OrientDB will write new records in the default cluster, but reads will always involve all the defined clusters.

When you create a new class by default a new [physical cluster](#Physical_Cluster) is created with the same name of the class in lowercase.

## <a name="wiki-Abstract_Class">Abstract Class</a>

If you know Object-Orientation you already know what is an abstract class. For all the rest:
- http://en.wikipedia.org/wiki/Abstract_type
- http://docs.oracle.com/javase/tutorial/java/IandI/abstract.html
For our purpose, we can sum up an abstract class as: 
- A class that can't have instances
- A class used as a foundation for defining other classes (eventually, concrete classes)

To create a new abstract class look at [[SQL Create Class|SQL-Create-Class#wiki-Abstract_class]].

Abstract classes are essential to support Object Orientation without the typical spamming of the database with always empty auto-created clusters.
_NOTE: available since 1.2.0_

## <a name="wiki-When_to_use_class_or_cluster_in_queries">When to use class or cluster in queries?</a>

Let's use an example: Let's assume you created a class "Invoice" and 2 clusters "invoice2011" and "invoice2012". 

You can now query all the invoices by using the class as target in SQL select:
```
SELECT FROM Invoice
```
If you want to filter per year 2012 and you've created a "year" field in Invoice class do:
```
SELECT FROM Invoice where year = 2012
```
You may also query specific objects from a single cluster (so, by splitting the Class Invoice in multiple clusters, e.g. one per year, you narrow your candidate objects):
```
SELECT FROM cluster:invoice2012
```
This query may be significantly faster because OrientDB can narrow the search to the targeted cluster.

The combination of Classes and Clusters is very powerful and has many use cases.

# <a name="wiki-Relationships">Relationships</a>

OrientDB supports two kinds of relationships: *referenced* and *embedded*. OrientDB can manage relationships in a schema-full or in schema-less scenario.

## <a name="wiki-Referenced_relationships">Referenced relationships</a>

Relationships in OrientDB are managed natively without computing costly JOINs as in a Relational DBMS. In fact, OrientDB stores the direct link(s) to the target objects of the relationship. This boosts up the load of entire graph of connected objects like in Graph and Object DBMSs.
Example:
```
                      customer
      Record A     ------------->    Record B
    CLASS=Invoice                 CLASS=Customer
      RID=5:23                       RID=10:2
```
  
<b>Record A</b> will contain the *reference* to **Record B** in the property called "customer". Note that both records are reachable by other records since they have a [RecordID](#RecordID).

### <a name="wiki-1-1_and_N-1_referenced_relationships">1-1 and N-1 referenced relationships</a>

This kind of relationships are expressed using the **LINK** type.

### <a name="wiki-1-N_and_N-M_referenced_relationships">1-N and N-M referenced relationships</a>

This kind of relationships are expressed using the collection of links such as:

- **LINKLIST**, as an ordered list of links
- **LINKSET**, as an unordered set of links. It doesn't accepts duplicates
- **LINKMAP**, as an ordered map of links with key a **String**. It doesn't accepts duplicated keys

## <a name="wiki-Embedded_relationships">Embedded relationships</a>

Embedded records, instead, are contained inside the record that embeds them. It's a kind of relationship stronger than the [reference](#Referenced_relationships). It can be represented like the [UML Composition relationship](http://en.wikipedia.org/wiki/Class_diagram#Composition). The embedded record will not have an own [RecordID](#RecordID), since it can't be directly referenced by other records. It's only accessible through the container record. If the container record is deleted, then the embedded record will be deleted too. Example:
```
                      address
      Record A     <>---------->   Record B
    CLASS=Account               CLASS=Address
      RID=5:23                     NO RID!
```
<b>Record A</b> will contain the entire **Record B** in the property called "address". **Record B** can be reached only by traversing the container record.

Example:
```
SELECT FROM account WHERE address.city = 'Rome'
```

### <a name="wiki-1-1_and_N-1_embedded_relationships">1-1 and N-1 embedded relationships</a>

These kinds of relationships are expressed using the **EMBEDDED** type.

### <a name="wiki-1-N_and_N-M_embedded_relationships">1-N and N-M embedded relationships</a>

These kinds of relationships are expressed using a collection of links such as:

- <b>EMBEDDEDLIST</b>, as an ordered list of records
- <b>EMBEDDEDSET</b>, as an unordered set of records. It doesn't accepts duplicates
- <b>EMBEDDEDMAP</b>, as an ordered map of records as value with key a **String**. It doesn't accept duplicated keys

## <a name="wiki-Inverse_relationships">Inverse relationships</a>

In OrientDB, all Graph Model edges (connections between vertices) are bi-directional. This differs from the Document Model where relationships are always mono-directional, thus requiring the developer to maintain data integrity. In addition, OrientDB automatically maintains the consistency of all bi-directional relationships (aka edges).

# <a name="wiki-Database">Database</a>

A database is an interface to access the real [Storage](#Storage). The database understands high-level concepts like Queries, Schemas, Metadata, Indexes, etc. OrientDB also provides multiple database types. Take a look at the [[Database types|Java-API#wiki-Database_types]] to learn more about them.

Each server or JVM can handle multiple database instances, but the database name must be UNIQUE. So you can't manage 2 databases named "customer" in 2 different directories at the same time. To handle this case use the $ (dollar) as separator instead of / (slash). OrientDB will bind the entire name, so it will be unique, but at the file system level it will convert $ with / allowing multiple databases with the same name in different paths. Example:
```
test$customers -> test/customers
production$customers = production/customers
```
The database must be opened as:
```
test = new ODatabaseDocumentTx("remote:localhost/test$customers");
production = new ODatabaseDocumentTx("remote:localhost/production$customers");
```

## <a name="wiki-Database_URL">Database URL</a>

OrientDB has its own [URL](http://en.wikipedia.org/wiki/Uniform_Resource_Locator) format:
```
<engine>:<db-name>
```

Where:
- **db-name** is the database name and depends on the engine used (see below)
- **[engine](http://code.google.com/p/orient/wiki/JavaAPI#Engines)** can be:

<table>
  <tr><th>Engine</th><th>Description</th><th>Example</th></tr>
  <tr><td>remote</td><td>The storage will be opened via remote network connection. It requires a OrientDB Server up and running. In this mode, the database is shared among multiple clients. Syntax: <code>remote:&lt;server&gt;:[&lt;port&gt;]/db-name</code>. The port is optional and defaults to 2424.</td><td><code>remote:localhost/petshop</code></td></tr>
  <tr><td>local</td><td>Direct access via the local File System using the path. In this configuration OrientDB runs as embedded. The database can't be opened by multiple processes (if you want this you have to use "remote" instead). It's the fastest access because it avoids any network connection and transfers. If you plan on using the database in either embedded server or distributed (Hazelcast) mode, make sure it either resides in <code>$ORIENT_HOME/databases</code> or it has a symbolic link in that same folder. If you only use direct local/embedded protocol you can place the database anywhere.</td><td><code>local:C:/temp/databases/petshop/petshop</code></td></tr>
  <tr><td>plocal</td><td>This engine is similar to <code>local</code> in that it uses the local file system to store data. Data doesn't reside on data segments but on cluster files. It supports compression (by default uses Google Snappy or GZip). Furthermore there is a LOG of changes to restore the storage in case of crash, so all in all <code>plocal</code> is much safer than <code>local</code>.</td><td><code>plocal:C:/temp/databases/petshop/petshop</code></td></tr>
  <tr><td>memory</td><td>Open a database completely in memory</td><td><code>memory:petshop</code></td></tr>
</table>

## <a name="wiki-Database_usage">Database usage</a>

The database must always be closed once you've finished working with it.

NOTE: OrientDB automatically closes all opened storages when the process dies softly (not by force killing). This is assured if the Operating System allows a graceful shutdown.