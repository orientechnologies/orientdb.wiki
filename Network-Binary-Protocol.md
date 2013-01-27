# Network BINARY protocol specification

Current protocol version for 1.0-SNAPSHOT: **12**. Look at [compatibility](#Compatibility) for retro-compatibility.

<wiki:toc max_depth="3" />

# Introduction

The OrientDB binary protocol is the fastest way to interface a client application to an OrientDB Server instance. The aim of this page is to provide a starting point from which to build a language binding, maintaining high-performance.

If you'd like to develop a new binding, please take a look to the available ones before starting a new project from scratch
- **[C Language binding](https://github.com/tglman/orientdb-c)** compatible with C++ and other languages that support C calls,
- **[OrientDB-PHP](https://github.com/AntonTerekhov/OrientDB-PHP)** binary protocol,
- Ruby, publicly available soon

Also, check the available [REST implementations](OrientDB_REST).

Before starting, please note that:
- **[[Record|Concepts#record]]** is an abstraction of **[[Document|Concepts#document]]**. However, keep in mind that in OrientDB you can handle structures at a lower level than Documents. These include positional records, raw strings, raw bytes, etc. Look at [[Record|Concepts#record_types]] for more information.

For more in-depth information please look at the Java classes:
- Client side: [OStorageRemote.java](http://code.google.com/p/orient/source/browse/trunk/client/src/main/java/com/orientechnologies/orient/client/remote/OStorageRemote.java)
- Server side: [ONetworkProtocolBinary.java](http://code.google.com/p/orient/source/browse/trunk/server/src/main/java/com/orientechnologies/orient/server/network/protocol/binary/ONetworkProtocolBinary.java)
- Protocol constants: [OChannelBinaryProtocol.java](http://code.google.com/p/orient/source/browse/trunk/enterprise/src/main/java/com/orientechnologies/orient/enterprise/channel/binary/OChannelBinaryProtocol.java)

## Connection

*(Since 0.9.24-SNAPSHOT Nov 25th 2010)* Once connected, the server sends a short number (2 byte) containing the binary protocol number. The client should check that it supports that version of the protocol. Every time the protocol changes the version is incremented.

## Getting started

After the connection has been established, a client can [Connect](#CONNECT) to the server or request the opening of a database [Database Open](#DB_OPEN). Currently, only TCP/IP raw sockets are supported. For this operation use socket APIs appropriate to the language you're using. After the [Connect](#CONNECT) and [Database Open](#DB_OPEN) all the client's requests are sent to the server until the client closes the socket. When the socket is closed, OrientDB Server instance frees resources the used for the connection.

The first operation following the socket-level connection must be one of:
- [Connect to the server](#CONNECT) to work with the OrientDB Server instance
- [Database Open](#DB_OPEN) to open an existing database

In both cases a [Session-Id](#Session-Id) is sent back to the client. The server assigns a unique Session-Id to the client. This value must be used for all further operations against the server. 
## Session-Id

All the operations that follow the open/connect must contain, as the first parameter, the client **Session-Id** (as Integer, 4 bytes) and it will be sent back on completion of the request just after the result field.

*NOTE: In order to create a new server-side connection, the client must send a negative number into the open/connect calls.*

This **Session-Id** can be used into the client to keep track of the requests if it handles multiple session bound to the same connection. In this way the client can implement a sharing policy to save resources. This requires that the client implementation handle the response returned and dispatch it to the correct caller thread.
# Enable debug messages on protocol

To make the development of a new client easier it's strongly suggested to activate debug mode on the binary channel. To activate this, edit the file orientdb-server-config.xml and configure the new parameter "network.binary.debug" on the "binary" or "distributed" listener. E.g.:

```java
      ...
      <listener protocol="distributed" port-range="2424-2430"
                ip-address="127.0.0.1">
        <parameters>
          <parameter name="network.binary.debug" value="true" />
        </parameters>
      </listener>
      ...
```

In the log file (or the console if you have configured the orientdb-server-log.properties file)
all the packets received will be printed.

# Exchange

This is the typical exchange of messages between client and server sides:
```java
    +------+                    +------+
    |Client|                    |Server|
    +------+                    +------+
       | TCP/IP Socket connection  |
       +-------------------------->|
       | DB_OPEN                   |
       +-------------------------->|
       |  RESPONSE (+ SESSION-ID)  |
       +<--------------------------+
      ...                         ...
       | REQUEST (+ SESSION-ID)    |
       +-------------------------->|
       |  RESPONSE (+ SESSION-ID)  |
       +<--------------------------+
      ...                         ...
       | DB_CLOSE (+ SESSION-ID)   |
       +-------------------------->|
       | TCP/IP Socket close       |
       +-------------------------->|
```
# Network message format

In explaining the network messages these conventions will be used:
- fields are bracketed by parenthesis and contain the name and the type separated by ':'. E.g. <code>(length:int)</code>

# Supported types

The network protocol supports different types of information:
<table>
 <tbody>
  <tr><th>Type</th><th>Minimum length in bytes</th><th>Maximum length in bytes</th><th>Notes</th><th>Example</th></tr>
  <tr><th>boolean</th><td>1</td><td>1</td><td>Single byte: 1 = true, 0 = false</td><td>1</td></tr>
  <tr><th>byte</th><td>1</td><td>1</td><td>Single byte, used to store small numbers and booleans</td><td>1</td></tr>
  <tr><th>short</th><td>2</td><td>2</td><td>Signed short type</td><td>01</td></tr>
  <tr><th>int</th><td>4</td><td>4</td><td>Signed integer type</td><td>0001</td></tr>
  <tr><th>long</th><td>8</td><td>8</td><td>Signed long type</td><td>00000001</td></tr>
  <tr><th>bytes</th><td>4</td><td>N</td><td>Used for binary data. The format is <code>(length:int)[bytes)]((content:&lt;length&gt;)</code>. Send -1 as NULL</td><td><code>000511111</code></td></tr>
  <tr><th>string</th><td>4</td><td>N</td><td>Used for text messages.The format is: <code>(length:int)[bytes)]((content:&lt;length&gt;)</code>. Send -1 as NULL</td><td><code>0005Hello</code></td></tr>
  <tr><th>record</th><td>2</td><td>N</td><td>An entire record serialized. The format depends if a RID is passed or an entire record with its content. In case of null record then -2 as short is passed. In case of RID -3 is passes as short and then the RID: <code>(-3:short)(cluster-id:short)(cluster-position:long)</code>. In case of record: <code>(0:short)(record-type:byte)(cluster-id:short)(cluster-position:long)(record-version:int)(record-content:bytes)</code></td><td></td></tr>
  <tr><th>strings</th><td>4</td><td>N</td><td>Used for multiple text messages. The format is: <code>(length:int)[(Nth-string:string)]</code></td><td><code>00020005Hello0007World!</code></td></tr>
 </tbody>
</table>


# Record format


Documents are exchanged with the server component in a proprietary format (as a string) derived from JSON, but more compact. The string retrieved from the storage could be filled with spaces. This is due to the oversize feature if it is set. Just ignore the tailing spaces.

To know more about types look at [http://code.google.com/p/orient/wiki/Types Supported types].

These are the rules:
- Any string content must escape some characters:
- <code>" -&gt; \"</code>
- <code>\ -&gt; \\</code>
- The **class**, if present, is at the begin and must end with <code>@</code>. E.g. <code>Customer@</code>
- Each **Field** must be present with its name and value separated by <code>:</code>. E.g.<code>name:"Barack"</code>
- **Fields** must be separated by <code>,</code>. E.g. <code>name:"Barack",surname:"Obama"</code>
- All **Strings** must be enclosed by <code>"</code> character. E.g. <code>city:"Rome"</code>
- All **Binary** content (like byte[must be encoded in Base64 and enclosed by underscore <code>_</code> character. E.g. <code>buffer:_AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGx_</code>. Since v1.0rc7
- *Numbers* (integer, long, short, byte, floats, double) are formatted as strings as ouput by the Java toString() method. No thousands separator must be used. The decimal separator is always <code>.</code> Starting from version 0.9.25, if the type is not integer, a suffix is used to distinguish the right type when unmarshalled: b=byte, s=short, l=long, f=float, d=double, c=BigDecimal (since 1.0rc8). E.g. <code>salary:120.3f</code> or <code>code:124b</code>.
- Output of [http://docs.oracle.com/javase/6/docs/api/java/lang/Float.html#toString(float) Floats](]))
- Output of [Doubles](http://docs.oracle.com/javase/6/docs/api/java/lang/Double.html#toString(double))
- Output of [BigDecimal](http://docs.oracle.com/javase/6/docs/api/java/math/BigDecimal.html#toPlainString())

- **Booleans** are expressed as <code>true</code> and <code>false</code> always in lower-case. They are recognized as boolean since the text has no double quote as is the case with strings
- **Dates** must be in the POSIX format (also called UNIX format: http://en.wikipedia.org/wiki/Unix_time). Are always stored as longs but end with:
- the 't' character when it's DATETIME type (default in schema-less mode when a Date object is used). Datetime handles the maximum precision up to milliseconds. E.g. <code>lastUpdate:1296279468000t</code> is read as 2011-01-29 05:37:48
- the 'a' character when it's DATE type. Date handles up to day as precision. E.g. <code>lastUpdate:1306281600000a</code> is read as 2011-05-25 00:00:00 (Available since 1.0rc2)
- **[[Record Id|Concepts#recordid]]** (link) must be prefixed by <code>#</code>. A Record Id always has the format <code>&lt;cluster-id&gt;:&lt;cluster-position&gt;</code>. E.g. <code>location:#3:2</code>
- **Embedded** documents are enclosed by parenthesis <code>(</code> and <code>)</code> characters. E.g. <code>(name:"rules")</code>. *Note: before SVN revision 2007 (0.9.24-snapshot) only <code>*</code> characters were used to begin and end the embedded document.*
- **Collections** (array, list and sets) must be enclosed by <code>[and <code>](</code>)</code> characters. E.g.<code>[<code>[#10:3,#10:4](1,2,3]</code>,)</code> and <code>[There is a special case when use LINKSET type reported in detail in [#Special_use_of_LINKSET_types Special use of LINKSET types]((name:"Luca")]</code>.) section.
- **Maps** (as a collection of entries with key/value) must be enclosed in <code>{</code> and <code></code>} characters. E.g. <code>rules:{"database":2,"database.cluster.internal":2</code>} (NB. to set a value part of a key/value pair, set it to the text "null", without quotation marks. Eg. <code>rules:{"database_name":"fred","database_alias":null</code>})
- **Null** fields have an empty value part of the field. E.g. <code>salary_cloned:,salary:</code>

{{{[Simple example (line breaks introduced so it's visible on this page):
```java
    Profile@nick:"ThePresident",follows:[],followers:[#10:5,#10:6],name:"Barack",surname:"Obama",
    location:#3:2,invitedBy:,salary_cloned:,salary:120.3f
```

Complex example used in schema (line breaks introduced so it's visible on this page):
```java
    name:"ORole",id:0,defaultClusterId:3,clusterIds:[3],properties:[(name:"mode",type:17,offset:0,
    mandatory:false,notNull:false,min:,max:,linkedClass:,
    linkedType:,index:),(name:"rules",type:12,offset:1,mandatory:false,notNull:false,min:,
    max:,linkedClass:,linkedType:17,index:)]
```

Other example of ORole that uses a map (line breaks introduced so it's visible on this page):
```java
    ORole@name:"reader",inheritedRole:,mode:0,rules:{"database":2,"database.cluster.internal":2,"database.cluster.orole":2,"database.cluster.ouser":2,
    "database.class.*":2,"database.cluster.*":2,"database.query":2,"database.command":2,
    "database.hook.record":2}
```

# Request

Each request has own format depending of the operation requested. The operation requested is indicated in the first byte:
- *1 byte* for the operation. See [#Operation_types Operation types](<class>@][,][<field-name>:<field-value>]*}}}) for the list
- **4 bytes** for the [Session-Id](#Session-Id) number as Integer
- **N bytes** = message content based on the operation type
## Operation types

<table>
  <tr><th>Command</th><th>Value as byte</th><td>**Require authentication?**</td><th>Description</th><td>Can asynchronous? (no response)</td><td>Since</td></tr>
  <tr><td>SHUTDOWN</td><td>1</td><td>Server (CONNECT operation)</td><td>Shut down the server</td><td>no</td><td></td></tr>
  <tr><td>CONNECT</td><td>2</td><td></td><td>First operation to access to server commands</td><td>no</td><td></td></tr>
  <tr><td>DB_OPEN</td><td>3</td><td></td><td>First operation to access to the database</td><td>no</td><td></td></tr>
  <tr><td>DB_CREATE</td><td>4</td><td>Server (CONNECT operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>DB_CLOSE</td><td>5</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>DB_EXIST</td><td>6</td><td>Server (CONNECT operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>DB_DELETE</td><td>7</td><td>Server (CONNECT operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>DB_SIZE</td><td>8</td><td>Database (DB_OPEN operation)</td><td>Returns the database size in bytes</td><td>no</td><td>0.9.25</td></tr>
  <tr><td>DB_COUNTRECORDS</td><td>9</td><td>Database (DB_OPEN operation)</td><td>Returns the total number of records in the database</td><td>no</td><td>0.9.25</td></tr>
  <tr><td>DATACLUSTER_ADD</td><td>10</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>DATACLUSTER_REMOVE</td><td>11</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>DATACLUSTER_COUNT</td><td>12</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>DATACLUSTER_DATARANGE</td><td>13</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>DATASEGMENT_ADD</td><td>20</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>DATASEGMENT_REMOVE</td><td>21</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>RECORD_LOAD</td><td>30</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>RECORD_CREATE</td><td>31</td><td>Database (DB_OPEN operation)</td><td></td><td>yes</td><td></td></tr>
  <tr><td>RECORD_UPDATE</td><td>32</td><td>Database (DB_OPEN operation)</td><td></td><td>yes</td><td></td></tr>
  <tr><td>RECORD_DELETE</td><td>33</td><td>Database (DB_OPEN operation)</td><td></td><td>yes</td><td></td></tr>
  <tr><td>COUNT</td><td>40</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>COMMAND</td><td>41</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>TX_COMMIT</td><td>60</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>CONFIG_GET</td><td>70</td><td>Server (CONNECT operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>CONFIG_SET</td><td>71</td><td>Server (CONNECT operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>CONFIG_LIST</td><td>72</td><td>Server (CONNECT operation)</td><td></td><td>no</td><td></td></tr>
  <tr><td>DB_RELOAD</td><td>73</td><td>Database (DB_OPEN operation)</td><td></td><td>no</td><td></td></tr>
</table>

# Response

Every request has a response unless the command supports the asynchronous mode (look at the table above).
- **1 byte**: Success status of the request if succeeded or failed (0=OK, 1=ERROR)
- **4 bytes**: [Session-Id](#Session-Id) (Integer)
- **N bytes**: Message content depending on the operation requested

## Statuses

Every time the client sends a request, and the command is not in asynchronous mode (look at the table above), client must read the one-byte response status that indicates OK or ERROR. The rest of response bytes depends on this first byte.
```java
     * OK                     = 0;
     * ERROR                  = 1;
```


**OK response bytes are depends for every request type. ERROR response bytes sequence described below.**

## Errors

The format is: <code>[The pairs {{{exception-class</code> and <code>exception-message</code> continue while the following byte is 1. A 0 in this position indicates that no more data follows.

E.g. (parentheses are used here just to separate fields to make this easier to read: they are not present in the server response):
```java
    (1)(com.orientechnologies.orient.core.exception.OStorageException)(Can't open the storage 'demo')(0)
```

Example of 2 depth-levels exception:
d32d0e78292ee88fa0dfad13c5617836

# Operations

This section explains the *request* and *response* messages of all suported operations.
## SHUTDOWN

Shut down the server. Requires "shutdown" permission to be set in *orientdb-server-config.xml* file.

```java
    Request:  (user-name:string)(user-password:string)
    Response: empty
```
Typically the credentials are those of the OrientDB server administrator. This is not the same as the *admin* user for individual databases.
## CONNECT

This is the first operation requested by the client when it needs to work with the server instance. It returns the session id of the client.

```java
    Request:  (driver-name:string)(driver-version:string)(protocol-version:short)(client-id:string)(user-name:string)(user-password:string)
    Response: (session-id:int)
```
Where:
- client's *driver-name* as string. Example: "OrientDB Java client"
- client's *driver-version* as string. Example: "1.0rc8-SNAPSHOT"
- client's *protocol-version* as short. Example: 7
- client's *client-id* as string. Can be null for clients. In clustered  configuration is the distributed node ID as TCP host+port. Example: "10.10.10.10:2480"
- *user-name* as string. Example: "root"
- *user-password* as string. Example: "kdsjkkasjad"
Typically the credentials are those of the OrientDB server administrator. This is not the same as the *admin* user for individual databases. It returns the [#Session-Id Session-Id]((1)(exception-class:string)(exception-message:string)]*(0)}}}) to being reused for all the next calls.
## DB_OPEN

This is the first operation the client should call. It opens a database on the remote OrientDB Server. Returns the [Session-Id](#Session-Id) to being reused for all the next calls and the list of configured [[clusters|Concepts#cluster]].

```java
    Request:  (driver-name:string)(driver-version:string)(protocol-version:short)(client-id:string)(database-name:string)(database-type:string)(user-name:string)(user-password:string)
    Response: (session-id:int)(num-of-clusters:short)[(cluster-name:string)(cluster-id:short)(cluster-type:string)(cluster-dataSegmentId:short)](cluster-config:bytes)
```
Where:
- client's **driver-name** as string. Example: "OrientDB Java client"
- client's **driver-version** as string. Example: "1.0rc8-SNAPSHOT"
- client's **protocol-version** as short. Example: 7
- client's **client-id** as string. Can be null for clients. In clustered  configuration is the distributed node ID as TCP host+port. Example: "10.10.10.10:2480"
- **database-name** as string. Example: "demo"
- **database-type** as string, can be 'document' or 'graph' (since version 8). Example: "document"
- **user-name** as string. Example: "admin"
- **user-password** as string. Example: "admin"
- **cluster-config** is always null unless you're running in a server clustered configuration.
## DB_CREATE

Creates a database in the remote OrientDB server instance

```java
    Request:  (database-name:string)(database-type:string)(storage-type:string)
    Response: empty
```
Where:
- **database-name** as string. Example: "demo"
- **database-type** as string, can be 'document' or 'graph' (since version 8). Example: "document"
- **storage-type** can be one of the [[supported types|Concepts#database_url]]:
- local, as a persistent database
- memory, as a volatile database
  NB. It doesn't make sense to use "remote" in this context
## DB_CLOSE

Closes the database and the network connection to the OrientDB Server instance. No return is expected. The socket is also closed.

```java
    Request:  empty
    Response: no response, the socket is just closed at server side
```
## DB_EXIST

Asks if a database exists in the OrientDB Server instance. It returns true (non-zero) or false (zero).

```xml
    Request:  (database-name:string) <-- before 1.0rc1 this was empty
    Response: (result:byte)
```
## DB_RELOAD

Reloads database information. Available since 1.0rc4.

```java
    Request:  empty
    Response:(num-of-clusters:short)[(cluster-name:string)(cluster-id:short)(cluster-type:string)(cluster-dataSegmentId:short)]
```
## DB_DELETE

Removes a database from the OrientDB Server instance. It returns nothing if the database has been deleted or throws a OStorageException if the database doesn't exists.

```java
    Request:  (database-name:string)
    Response: empty
```
## DB_SIZE

Asks for the size of a database in the OrientDB Server instance.

```java
    Request:  empty
    Response: (size:long)
```
## DB_COUNTRECORDS

Asks for the number of records in a database in the OrientDB Server instance.

```java
    Request:  empty
    Response: (count:long)
```
## DATACLUSTER_ADD

Add a new data cluster.
```java
    Request:  (type:string)(name:string)(location:string)(datasegment-name:string)
```
In all cases:
```java
    Response: (new-cluster:short)
```
Where: type is one of "PHYSICAL" or "MEMORY".
## DATACLUSTER_REMOVE

Remove a cluster.
```java
    Request:  (cluster-number:short)
    Response: (delete-on-clientside:byte)
```

Where:
- **delete-on-clientside** can be 1 if the cluster has been successfully removed and the client has to remove too, otherwise 0

## DATACLUSTER_COUNT

Returns the number of records in one or more clusters.
```java
    Request:  (cluster-count:short)(cluster-number:short)*(count-tombstones:byte)
    Response: (records-in-clusters:long)
```
Where:
- **cluster-count** the number of requested clusters
- **cluster-number** the cluster id of each single cluster
- **count-tombstones** the flag which indicates whether deleted records should be taken in account. It is applicable for autosharded storage only, otherwise it is ignored. 
- **records-in-clusters** is the total number of records found in the requested clusters

### Example

Request the record count for clusters 5, 6 and 7. Note the "03" at the beginning to tell you're passing 3 cluster ids (as short each). 1,000 as long (8 bytes) is the answer.
```java
    Request:  03050607
    Response: 00001000
```

## DATACLUSTER_DATARANGE

Returns the range of record ids for a cluster.
```java
    Request:  (cluster-number:short)
    Response: (begin:long)(end:long)
```
### Example

Request the range for cluster 7. The range 0-1,000 is returned in the response as 2 longs (8 bytes each).
```java
    Request:  07
    Response: 0000000000001000
```

## DATASEGMENT_ADD

Add a new data segment.
```java
    Request:  (name:string)(location:string)
```
In all cases:
```java
    Response: (new-datasegment-id:int)
```

## DATASEGMENT_REMOVE

Drop a data segment.
```java
    Request:  (name:string)
```
In all cases:
```java
    Response: (succeeded:boolean)
```
Where:
- **succeeded**, is true if the data segment has been removed, otherwise false

## RECORD_LOAD

Load a record by [[RecordID|Concepts#recordid]], according to a [[fetch plan|Fetching-Strategies]]

```java
    Request:  (cluster-id:short)(cluster-position:long)(fetch-plan:string)(ignore-cache:byte)(load-tombstones:byte)
    Response: [(payload-status:byte)[(record-content:bytes)(record-version:int)(record-type:byte)]*]+
```
Where:
- **fetch-plan**, the [[fetch plan|Fetching-Strategies]] to use or an empty string
- **ignore-cache**, tells if the cache must be ignored: 1 = ignore the cache, 0 = not ignore. since protocol v.9 (introduced in release 1.0rc9)
- **load-tombstones**, the flag which indicates whether information about deleted record should be loaded. The flag is applied only to autosharded storage and ignored otherwise.
- **payload-status** can be:
- 0: no records remain to be fetched
- 1: a record is returned as resultset
- 2: a record is returned as pre-fetched to be loaded in client's cache only. It's not part of the result set but the client knows that it's available for later access. This value is not currently used.
- **record-type** is
- 'b': raw bytes
- 'f': flat data
- 'd': document

## RECORD_CREATE

Create a new record. Returns the position in the cluster of the new record. New records can have version > 0 (since v1.0) in case the RID has been recycled.

```java
    Request:  (datasegment-id:int)(cluster-id:short)(record-content:bytes)(record-type:byte)(mode:byte)
    Response: (cluster-position:long)(record-version:int)
```
Where:
- **datasegment-id** the segment id to store the data (since version 10 - 1.0-SNAPSHOT). -1 Means default one.
- **record-type** is:
- 'b': raw bytes
- 'f': flat data
- 'd': document

and **mode** is:
- 0 = synchronous (default mode waits for the answer)
- 1 = asynchronous (don't need an answer)

## RECORD_UPDATE

Update a record. Returns the new record's version.
```java
    Request:  (cluster-id:short)(cluster-position:long)(record-content:bytes)(record-version:int)(record-type:byte)(mode:byte)
    Response: (record-version:int)
```
Where **record-type** is:
- 'b': raw bytes
- 'f': flat data
- 'd': document

and **record-version** **policy** is:
- '-1': Document update, version increment, no version control.
- '-2': Document update, no version control nor increment.
- '-3': Used internal in transaction rollback (version decrement).
- '>-1': Standard document update (version control).

and **mode** is:
- 0 = synchronous (default mode waits for the answer)
- 1 = asynchronous (don't need an answer)

## RECORD_DELETE

Delete a record by its [[RecordID|Concepts#recordid]]. During the optimistic transaction the record will be deleted only if the versions match. Returns true if has been deleted otherwise false.

```java
    Request:  (cluster-id:short)(cluster-position:long)(record-version:int)(mode:byte)
    Response: (payload-status:byte)
```

Where:
- **mode** is:
- 0 = synchronous (default mode waits for the answer)
- 1 = asynchronous (don't need an answer)
- **payload-status** returns the number of records deleted: 1 if the record has been successfully deleted, otherwise 0.
## COUNT

Returns the number of records contained in the requested cluster.
```java
    Request:  (cluster-name:string)
    Response: (record-count:long)
```
## COMMAND

Executes remote commands:

```java
    Request:  (mode:byte)(class-name:string)(command-payload)
    Response: [(payload-status:byte)[(content:?)]*]+
```
Where:
- **mode** can be 'a' for asynchronous mode and 's' for synchronous mode
- **class-name** is the class name of the command implementation. There are short form for the most common commands:
- **q** stands for query as idempotent command. It's like passing <code>com.orientechnologies.orient.core.sql.query.OSQLSynchQuery</code>
- **c** stands for command as non-idempotent command (insert, update, etc). It's like passing <code>com.orientechnologies.orient.core.sql.OCommandSQL</code>
- **s** stands for script. It's like passing <code>com.orientechnologies.orient.core.command.script.OCommandScript</code>. Script commands by using any supported server-side scripting like [Javascript command](http://code.google.com/p/orient/wiki/JavascriptCommand). Since v1.0.
- **any other values** is the class name. The command will be created via reflection using the default constructor and invoking the <code>fromStream()</code> method against it
- **command-payload** is the command's serialized payload (see below [SQL command payload](#SQL_command_payload))
- **payload-status** will be:
- 0: no records remain to be fetched
- 1: a record is returned as a resultset
- 2: a record is returned as pre-fetched to be loaded in client's cache only. It's not part of the result set but the client knows that it's available for later access.
- 'n', means null result
- 'r', means single record returned
- 'a', serialized result
- 'l', collection of records
- **content**, depends on the payload-status.

### SQL command payload

Payload is:
```java
    (text:string)(non-text-limit:int)[(fetchplan:string)](serialized-params:bytes)
```

- **text**: text of the query
- **non-text-limit** : Limit can be set in query's text, or here. This field had priority. Send -1 to use limit from query's text
- **fetchplan**: used only for select queries, otherwise empty
- **serialized-params**: used to parametrise query. Send 0:int to disable

### SQL Script command payload

Payload is:
```java
    (language:string)(text:string)(non-text-limit:int)[(fetchplan:string)](serialized-params:bytes)
```

- **language**: name of the language to use. The language must be recognized on the OrientDB Server. Usually is "Javascript" that it's bundled with the JVM
- **text** : the text containing the script to be executed
- **non-text-limit** : Limit can be set in query's text, or here. This field had priority. Send -1 to use limit from query's text
- **fetchplan**: used only for select queries, otherwise empty
- **serialized-params**: used to parametrise query. Send 0:int to disable


## TX_COMMIT

Commits a transaction. This operation flushes all the pending changes to the server side.
```xml
    Request:  (tx-id:int)(using-tx-log:byte)[(operation-type:byte)(cluster-id:short)(cluster-position:long)(record-type:byte)<record-content>]*(0-byte indicating end-of-records)
    Response: (created-record-count:int)[(client-specified-cluster-id:short)(client-specified-cluster-position:long)(created-cluster-id:short)(created-cluster-position:long)]*(updated-record-count:int)[(updated-cluster-id:short)(updated-cluster-position:long)(new-record-version:int)]*
```

Where:
- **tx-id** is the Transaction's Id
- **use-tx-log** tells if the server must use the Transaction Log to recover the transaction. 1 = true, 0 = false
- **operation-type** can be:
- 1, for **UPDATES**
- 2, for **DELETES**
- 3, for **CREATIONS**
- **record-content** depends on the operation type:
- For **UPDATED** (1): <code>(original-record-version:int)(record-content:bytes)</code>
- For **DELETED** (2): <code>(original-record-version:int)</code>
- For **CREATED** (3): <code>(record-content:bytes)</code>

This response contains two parts: a map of 'temporary' client-generated record ids to 'real' server-provided record ids for each CREATED record, and a  map of UPDATED record ids to update record-versions.

Look at [[Optimistic Transaction|Transactions#optimistic_transaction]] to know how temporary [[RecordID|Concepts#recordid]]s are managed.

# Special use of LINKSET types

Starting from 1.0rc8-SNAPSHOT OrientDB can transform collections of links from the classic mode:

{{{[to:

```
(ORIDs@pageSize:16,root:#2:6)
```

For more information look at the announcement of this new feature: https://groups.google.com/d/topic/orient-database/QF52JEwCuTM/discussion

In practice to optimize cases with many relationships/edges the collection is transformed in a mvrb-tree. This is because the embedded object. In that case the important thing is the link to the root node of the balanced tree.

You can disable this behaviour by setting 

*mvrbtree.ridBinaryThreshold* = -1

Where *mvrbtree.ridBinaryThreshold* is the threshold where OrientDB will use the tree instead of plain collection (as before). -1 means "hey, never use the new mode but leave all as before".

## Tree node binary structure

To improve performance this structure is managed in binary form. Below how is made:
b8c64fea51e84fc68a92c017a44f9f94

Where:
- *TREE SIZE* as signed integer (4 bytes) containing the size of the tree. Only the root node has this value updated, so to know the size of the collection you need to load the root node and get this field. other nodes can contain not updated values because upon rotation of pieces of the tree (made during tree rebalancing) the root can change and the old root will have the "old" size as dirty.
- *NODE SIZE* as signed integer (4 bytes) containing number of entries in this node. It's always <= to the page-size defined at the tree level and equals for all the nodes. By default page-size is 16 items
- *COLOR* as 1 byte containing 1=Black, 0=Red. To know more about the meaning of this look at [http://en.wikipedia.org/wiki/Red%E2%80%93black_tree Red-Black Trees](#10:3,#10:4,#10:5]}}})
- **PARENT RID** as [[RID|Concepts#recordid]] (10 bytes) of the parent node record
- **LEFT RID** as [[RID|Concepts#recordid]] (10 bytes) of the left node record
- **RIGHT RID** as [[RID|Concepts#recordid]] (10 bytes) of the right node record
- **RID LIST** as the list of [[RIDs|Concepts#recordid]] containing the references to the records. This is pre-allocated to the configured page-size. Since each [[RID|Concepts#recordid]] takes 10 bytes, a page-size of 16 means 16 x 10bytes = 160bytes

The size of the tree-node on disk (and memory) is fixed to avoid fragmentation. To compute it: 39 bytes + 10 * PAGE-SIZE bytes. For a page-size = 16 you'll have 39 + 160 = 199 bytes.

# History

## Version 13
To support upcoming auto-sharding support feature following changes were done

1. RECORD_LOAD flag to support ability to load tombstones was added.
2. DATACLUSTER_COUNT flag to support ability to count tombstones in cluster was added.

## Version 12

1. DB_OPEN returns the dataSegmentId foreach cluster

## Version 11

1. RECORD_CREATE always returns the record version. This was necessary because new records could have version > 0 to avoid MVCC problems on RID recycle

# Compatibility

Current release of OrientDB server supports older client versions.
- version 12: 100% compatible. 1.3-SNAPSHOT
- version 11: 100% compatible. 1.0-SNAPSHOT
- version 10: 100% compatible. 1.0rc9-SNAPSHOT
- version 9: 100% compatible. 1.0rc9-SNAPSHOT
- version 8: 100% compatible. 1.0rc9-SNAPSHOT
- version 7: 100% compatible. 1.0rc7-SNAPSHOT - 1.0rc8
- version 6: 100% compatible. Before 1.0rc7-SNAPSHOT
- < version 6: not compatible