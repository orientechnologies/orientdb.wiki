# OrientDB Server

<wiki:toc max_depth="4" />

# Introduction

OrientDB Server (DB-Server from now) is a multi-threaded Java application that listens to remote commands and executes them against the Orient databases. OrientDB Server supports both binary and HTTP protocols. The first one is used by the Orient native client and the Orient Console. The second one can be used by any languages since it's based on [HTTP RESTful API](OrientDB_REST). The HTTP protocol is used also by the [[OrientDB Studio application|OrientDB-Studio]].

# Start the server

To start the server execute the script bin/orient-db.sh (or bin/orient-db.bat in MS Windows systems). By default both interfaces are active: binary and http. If you want to disable one of these change the [Server configuration](#Configuration).

When the server starts try to acquire the port 2424 for the binary protocol and 2480 for the HTTP one. If some port is busy the next one will be taken until the port it's free. By default the range for binary protocol is 2424-2430 and 2480-2490 for the http one, but you can always change these settings in [Server configuration](#Configuration).

# Stop the server

To stop a running server just press CTRL+C in the open window that runs the Server instance or soft kill the process to be sure that the opened databases close softly. Soft kill in MS Windows systems can be done by closing the window. In Unix like systems a kill it's enought (Don't use kill -9 unless you want to force a hard shutdown).

# Connect to the server

## Console

The OrientDB distribution provides the [[Orient Console|Console-Commands]] tool as a console Java application that uses the binary protocol to work with the database.

## OrientDB Studio

Starting from the release 0.9.13 Orient comes with the [OrientDB Studio application](OrientDB_Studio), a client-side web app that uses the HTTP protocol to work with the database.

## Write your application

To start writing your first application with Orient you need to consider the language to use. If you plan to use Java you can use the [[native APIs|Java-API]]. For all the other languages you can use the [HTTP RESTful protocol](OrientDB_REST).

# Cluster

To know more about the usage of a configuration of multiple servers in cluster look at [[Clustering]].

# Configuration

## Default configuration

This is the content of the default <b>config/orientdb-server.config</b> file contained in the distribution:
```xml
    <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <orient-server>
      <handlers>
        <handler class="com.orientechnologies.orient.server.handler.distributed.ODistributedServerManager">
          <parameters>
            <parameter name="name" value="default" />
            <parameter name="security.algorithm" value="Blowfish" />
            <parameter name="network.multicast.address" value="235.1.1.1" />
            <parameter name="network.multicast.port" value="2424" />
            <parameter name="network.multicast.heartbeat" value="10" />
            <parameter name="replication.conflictResolver.strategy" value="com.orientechnologies.orient.server.replication.conflict.ODefaultReplicationConflictResolver" />
            <parameter name="replication.conflictResolver.ignoreIfSameContent" value="true" />
            <parameter name="replication.conflictResolver.ignoreIfMergeOk" value="false" />
            <parameter name="replication.conflictResolver.latestAlwaysWin" value="false" />
          </parameters>
        </handler>
        <!-- AUTOMATIC BACKUP, TO TURN ON SET THE 'ENABLED' PARAMETER TO 'true' -->
        <handler class="com.orientechnologies.orient.server.handler.OAutomaticBackup">
          <parameters>
            <parameter name="enabled" value="false" />
            <parameter name="delay" value="4h" />
            <parameter name="target.directory" value="backup" />
            <parameter name="target.fileName" value="${DBNAME}-${DATE:yyyyMMddHHmmss}.json" /><!-- ${DBNAME} AND ${DATE:} VARIABLES ARE SUPPORTED -->
            <parameter name="db.include" value="" /><!-- DEFAULT: NO ONE, THAT MEANS ALL DATABASES. USE COMMA TO SEPARATE MULTIPLE DATABASE NAMES -->
            <parameter name="db.exclude" value="" /><!-- USE COMMA TO SEPARATE MULTIPLE DATABASE NAMES -->
          </parameters>
        </handler>
      </handlers>
      <network>
        <protocols>
          <!-- Default registered protocol. It reads commands using the HTTP protocol and write data locally -->
          <protocol implementation="com.orientechnologies.orient.server.network.protocol.binary.ONetworkProtocolBinary" name="binary" />
          <protocol implementation="com.orientechnologies.orient.server.network.protocol.http.ONetworkProtocolHttpDb" name="http" />
          <protocol implementation="com.orientechnologies.orient.server.network.protocol.distributed.ONetworkProtocolDistributed" name="distributed" />
        </protocols>
        <listeners>
          <listener protocol="distributed" port-range="2424-2430" ip-address="0.0.0.0" />
          <listener protocol="http" port-range="2480-2490" ip-address="127.0.0.1">
            <parameters>
              <!-- Connection's custom parameters. If not specified the global configuration will be taken -->
              <parameter name="network.http.charset" value="utf-8" />
            </parameters>
            <commands>
              <command
                pattern="GET|www GET|studio/ GET| GET|*.htm GET|*.html GET|*.xml GET|*.jpeg GET|*.jpg GET|*.png GET|*.gif GET|*.js GET|*.css GET|*.swf GET|*.ico GET|*.txt"
                implementation="com.orientechnologies.orient.server.network.protocol.http.command.get.OServerCommandGetStaticContent">
                <parameters>
                  <!-- Don't cache html resources in development mode -->
                  <entry name="http.cache:*.htm *.html" value="Cache-Control: no-cache, no-store, max-age=0, must-revalidate\r\nPragma: no-cache" />
                  <!-- Default caching -->
                  <entry name="http.cache:default" value="Cache-Control: max-age=120" />
                </parameters>
              </command>
            </commands>
          </listener>
        </listeners>
        <cluster>
        </cluster>
      </network>
      <storages>
        <!-- Default in-memory storage. Data are not saved permanently. -->
        <storage path="memory:temp" name="temp" userName="admin" userPassword="admin" loaded-at-startup="true" />
      </storages>
      <users>
      </users>
      <properties>
        <!-- Caches static contents. If enabled the files will be kept in memory the first time are loaded. Changes to the files will be taken on the next restart -->
        <entry name="server.cache.file.static" value="false" />
    
        <!-- Enable/Disable logging. Levels are: finer, fine, finest, info, warning -->
        <entry name="log.console.level" value="info" />
        <entry name="log.file.level" value="fine" />
      </properties>
    </orient-server>
```
## Disable distributed configuration

If you don't want to run multiple OrientDB server instances in cluster you can disable it by removing the [[Distributed Server Manager]] handler and change the default listen protocol from "distributed" in "binary".

Example of single server configuration:
```xml
    <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <orient-server>
     <handlers>
      <!-- AUTOMATIC BACKUP, TO TURN ON SET THE 'ENABLED' PARAMETER TO 'true' -->
      <handler class="com.orientechnologies.orient.server.handler.OAutomaticBackup">
       <parameters>
        <parameter name="enabled" value="false" />
        <parameter name="delay" value="4h" />
        <parameter name="target.directory" value="backup" />
        <parameter name="target.fileName" value="${DBNAME}-${DATE:yyyyMMddHHmmss}.json" /><!-- ${DBNAME} AND ${DATE:} VARIABLES ARE SUPPORTED -->
        <parameter name="db.include" value="" /><!-- DEFAULT: NO ONE, THAT MEANS ALL DATABASES. USE COMMA TO SEPARATE MULTIPLE DATABASE NAMES -->
        <parameter name="db.exclude" value="" /><!-- USE COMMA TO SEPARATE MULTIPLE DATABASE NAMES -->
       </parameters>
      </handler>
     </handlers>
     <network>
      <protocols>
       <!-- Default registered protocol. It reads commands using the HTTP protocol and write data locally -->
       <protocol implementation="com.orientechnologies.orient.server.network.protocol.binary.ONetworkProtocolBinary" name="binary" />
       <protocol implementation="com.orientechnologies.orient.server.network.protocol.http.ONetworkProtocolHttpDb" name="http" />
       <protocol implementation="com.orientechnologies.orient.server.network.protocol.distributed.ONetworkProtocolDistributed" name="distributed" />
      </protocols>
      <listeners>
       <listener protocol="binary" port-range="2424-2430" ip-address="0.0.0.0" />
       <listener protocol="http" port-range="2480-2490" ip-address="127.0.0.1">
        <parameters>
         <!-- Connection's custom parameters. If not specified the global configuration will be taken -->
         <parameter name="network.http.charset" value="utf-8" />
        </parameters>
        <commands>
         <command
          pattern="GET|www GET|studio/ GET| GET|*.htm GET|*.html GET|*.xml GET|*.jpeg GET|*.jpg GET|*.png GET|*.gif GET|*.js GET|*.css GET|*.swf GET|*.ico GET|*.txt"
          implementation="com.orientechnologies.orient.server.network.protocol.http.command.get.OServerCommandGetStaticContent">
          <parameters>
           <!-- Don't cache html resources in development mode -->
           <entry name="http.cache:*.htm *.html" value="Cache-Control: no-cache, no-store, max-age=0, must-revalidate\r\nPragma: no-cache" />
           <!-- Default caching -->
           <entry name="http.cache:default" value="Cache-Control: max-age=120" />
          </parameters>
         </command>
        </commands>
       </listener>
      </listeners>
      <cluster>
      </cluster>
     </network>
     <storages>
      <!-- Default in-memory storage. Data are not saved permanently. -->
      <storage path="memory:temp" name="temp" userName="admin" userPassword="admin" loaded-at-startup="true" />
     </storages>
     <users>
     </users>
     <properties>
      <!-- Caches static contents. If enabled the files will be kept in memory the first time are loaded. Changes to the files will be taken on the next restart -->
      <entry name="server.cache.file.static" value="false" />
    
      <!-- Enable/Disable logging. Levels are: finer, fine, finest, info, warning -->
      <entry name="log.console.level" value="info" />
      <entry name="log.file.level" value="fine" />
     </properties>
    </orient-server>
```

## Change the Server's database directory

By default OrientDB server manages the database under the directory "$ORIENTDB_HOME/databases" where $ORIENTDB_HOME is the OrientDB installation directory. By setting the configuration parameter <code>"server.database.path"</code> in server orientdb-server-config.xml you can specify a custom path. Example:
```xml
    <orient-server>
       ...
    	<properties>
    		<entry value="C:/temp/databases" name="server.database.path" />
    />
    	</properties>
    </orient-server>
```

Lvc@

## Plugins

Plug-ins (old name "Handler") are the way the OrientDB Server can be extended.

To write your own plug-in read below [Extend the server](Extend_the_server).

Available plugins:
- [[Automatic-Backup|Automatic-Backup]]
- [[EMail Plugin|Mail-Plugin]]
- [[JMX Plugin|JMX-Plugin]]
- [[Distributed-Server-Manager|Distributed-Server-Manager]]
- [[Server-side script interpreter|Javascript-Command#enable_server_side_scripting]]

## Protocols

Contains the list of protocols used by the [listeners section](#Listeners).
The protocols supported today are:
- **binary**: the Raw binary protocol used by OrientDB clients and console application.
- **http**: the HTTP RESTful protocol used by OrientDB Studio and direct raw access from any language and browsers.

## Listeners

You can configure multiple listeners by adding items under the <code>&lt;listeners&gt;</code> tag and selecting the ip-address and TCP/IP port to bind. The protocol used must be listed in the [protocols section](#Protocols). Listeners can be configured with single port or port range. If a range of ports is specified, then it will try to acquire the first port available. If no such port is available, then an error is thrown.
By default the Server configuration activates connections from both the protocols:
- **binary**: by default the binary connections are listened to the port range 2424-2430.
- **http**: by default the HTTP connections are listened to the port range 2480-2490.

## Storages

Contains the list of the static configured storages. When the server starts for each storages static configured storage enlisted check if exists. If exists opens it, otherwise creates it transparently.

By convention all the storages contained in the $ORIENT_HOME/databases are visible from the OrientDB Server instance without the need of configure them. So configure storages if:
- are located outside the default folder. You can use any environment variable in the path such the ORIENT_HOME that points to the Orient installation path if defined otherwise to the root directory where the Orient Server starts.
- want to create/open automatically a database when the server start ups

By default the **"temp"** database is always configured as in-memory storage useful to store volatile information.

Example of configuration:
```xml
      <storage name="mydb" path="local:C:/temp/databases/mydb"
               userName="admin" userPassword="admin"
               loaded-at-startup="true" />
```

To create a new database use the [CREATE DATABASE console command](http://code.google.com/p/orient/wiki/ConsoleCommandCreateDb) or create it dinamically using the [[Java-API|Java-API]].

## Users

Starting from v.0.9.15 OrientDB supports per-server users in order to protect sensible operations to the users. In facts the creation of a new database is a server operation as much as the retrieving of server statistics.

### Automatic password generation

When an OrientDB server starts for the first time, a new user called "root" will be generated and saved in the server configuration. This avoid security problems when, very often, the passwords remain the default ones.

### Resources

User based authentication checks if the logged user has the permission to access to the requested resource. "*" means access to all the resource. This is the typical setting for the user "root". Multiple resources must be separated by comma.

Example to let to the "root" user to access to all the server commands:

```xml
    <user name="root" resources="*" password="095F17F6488FF5416ED24E"/>
```

Example to let to the "guest" user to access only to the "info-server" command:

```xml
    <user name="guest" resources="info-server" password="3489438DKJDK4343UDH76"/>
```

Supported resources are:
- <code>info-server</code>, to obtain statistics about the server
- <code>database.create</code>, to create a new database
- <code>database.exists</code>, to check if a database exists
- <code>database.delete</code>, to delete an existent database
- <code>database.share</code>, to share a database to another OrientDB Server node
- <code>database.passthrough</code>, to access to the hosted databases without database's authentication
- <code>server.config.get</code>, to retrieve a configuration setting value
- <code>server.config.set</code>, to set a configuration setting value

## Create new user with some privileges

To configure a new user open the **config/orientdb-server-config.xml** file and add a new XML tag under the tag <code>&lt;users&gt;</code>:

```xml
    <users>
      <user name="MyUser" password="MyPassword" resources="database.exists"/>
      </users>
```

# Extend the server

To extend the server's features look at [[Extends the server|Extend-Server]].

# Debug the server

To debug the server configure your IDE to execute the class OServerMain:
```java
    com.orientechnologies.orient.server.OServerMain
```

Passing these parameters:
```java
    -server
    -Dorientdb.config.file=config/orientdb-server-config.xml
    -Dorientdb.www.path=src/site
    -DORIENTDB_HOME=url/local/orientdb/releases/orientdb-1.2.0-SNAPSHOT
    -Djava.util.logging.config.file=config/orientdb-server-log.properties
    -Dcache.level1.enabled=false
    -Dprofiler.enabled=true
```

Changing the ORIENTDB_HOME according to your path.

# Benchmarks

[[Benchmarks|Database-Benchmarks]].

# Roadmap

[Roadmap](http://code.google.com/p/orient/issues/list?can=2&q=db&colspec=ID+Type+Status+Priority+Milestone+Owner+Summary&cells=tiles).

[Roadmap wiki page](http://code.google.com/p/orient/wiki/Roadmap)

# History

[Change history](http://code.google.com/p/orient/source/browse/trunk/history-db.txt).
