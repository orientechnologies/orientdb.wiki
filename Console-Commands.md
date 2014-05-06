The OrientDB Console is a Java Application made to work against OrientDB databases and Server instances.

## Interactive mode

This is the default mode. Just launch the console by executing the script **bin/console.sh** (or **bin/console.bat** in MS Windows systems). Assure to have execution permission on it.

Once started the console is ready to accepts commands.
```
OrientDB console v.1.1.0 (build 11200) www.orientechnologies.com
Type 'help' to display all the commands supported.

orientdb>
```

To know all the supported commands look to [commands](#Console_Commands).

## Batch mode

To execute commands in batch mode run the **bin/console.sh** (or **bin/console.bat** in MS Windows systems) script passing all the commands separated with semicolon ";". Example:

```
> console.bat "connect remote:localhost/demo;select * from profile"
```

Or call the console script passing the name of the file in text format containing the list of commands to execute. Commands must be separated with semicolon ";". Example:

    orientdb> console.bat commands.txt

In batch mode you can ignore errors to let the script to continue the execution by setting the "ignoreErrors" variable to true:

    orientdb> set ignoreErrors true

## Console commands

To know all the commands supported by the Orient console open it and type **help** or **?**.

|Command|Description|
|-------|-----------|
|[[alter class|sql alter class]]|Changes the class schema|
|[[alter class|sql alter cluster]]|Changes the cluster attributes|
|[[alter class|sql alter database]]|Changes the database attributes|
|[[alter property|sql alter property]]|Changes the class's property schema|
|[[begin|Console-Command-Begin]]|Begins a new transaction|
|[[browse class|Console-Command-Browse-Class]]|Browses all the records of a class|
|[[browse cluster|Console-Command-Browse-Cluster]]|Browses all the records of a cluster|
|[[check database](Console-Command-Check-Database)|Checks the database integrity|
|[classes](Console-Command-Classes)|Displays all the configured classes|
|[cluster status](Console Command Cluster Status)|Displays the status of distributed cluster of servers|
|[clusters](Console-Command-Clusters)|Displays all the configured clusters|
|[[commit|Console-Command-Commit]]|Commits an active transaction|
|[[Console Command Compare Databases|compare database]]|Compare 2 databases|
|[compact database](SQLCompactDatabase)|Compacts the database reducing the free holes|
|[[config|Console-Command-Config]]|Displays the configuration where the opened database is located (local or remote)|
|[[config get|Console-Command-Config-Get]]|Returns a configuration value|
|[[config set|Console-Command-Config-Set]]|Set a configuration value|
|[[connect|Console-Command-Connect]]|Connects to a database|
|[[Console Command Copy Database|copy database]]|Copies a database to a remote server|
|[[create cluster|Console-Command-Create-Cluster]]|Creates a new cluster inside a database|
|[[create class|Console-Command-Create-Class]]|Creates a new class|
|[[create cluster|Console-Command-Create-Cluster]]|Creates a new record cluster|
|[[create database|Console-Command-Create-Db]]|Creates a new database|
|[[Console Command Create Data Segment|create datasegment]]|Creates a new data-segment|
|[[create edge|SQL-Create-Edge]]|Create a new edge connecting two vertices|
|[[create index|SQL-Create-Index]]|Create a new index|
|[[create link|SQL-Create-Link]]|Create a link reading a RDBMS JOIN|
|[[create vertex|SQL-Create-Vertex]]|Create a new vertex|
|[[declare intent|Console-Command-Declare-Intent]]|Declares an intent|
|[[delete|Console-Command-Delete]]|Deletes a record from the database using the SQL syntax. To know more about the [[SQL syntax go here|SQL-Query]]|
|[[dictionary keys|Console-Command-Dictionary-Keys]]|Displays all the keys in the database dictionary|
|[[dictionary get|Console-Command-Dictionary-Get]]|Loookups for a record using the dictionary. If found set it as the current record|
|[[dictionary put|Console-Command-Dictionary-Put]]|Inserts or modify an entry in the database dictionary. The entry is composed by key=String, value=record-id|
|[[dictionary remove|Console-Command-Dictionary-Remove]]|Removes the association in the dictionary|
|[[disconnect|Console-Command-Disconnect]]|Disconnects from the current database|
|[[display record|Console-Command-Display-Record]]|Displays current record's attributes|
|[[Console Command Display Raw Record|display raw record]]|Displays current record's raw format|
|[[drop class|SQL-Drop-Class]]|Drop a class|
|[drop cluster](SQLDropCluster)|Drop a cluster|
|[[drop database|Console-Command-Drop-Db]]|Drop a database|
|[[drop index|SQL-Drop-Index]]|Drop an index|
|[[drop property|SQL-Drop-Property]]|Drop a property from a schema class|
|[[explain|SQL-Explain]]|Explain a command by displaying the profiling values while executing it|
|[[export database|Console-Command-Export]]|Exports a database|
|[[export record|Console-Command-Export-Record]]|Exports a record in any of the supported format (i.e. json)|
|[[find references|SQL-Find-References]]|Find the references to a record|
|[[Console Freeze Database|freeze database]]|Freezes the database locking all the changes. Use this to raw backup. Once frozen it use the [[Console Release Database|release database]] to release it|
|[[get|Console-Command-Get]]|Returns the value of a property|
|[[grant|SQL-Grant]]|Grants a permission to a user|
|[[import database|Console-Command-Import]]|Imports a database previously exported|
|[[Console Command Indexes|Indexes]]|Displays information about indexes|
|[[info|Console-Command-Info]]|Displays information about current status|
|[[info class|Console-Command-Info-Class]]|Displays information about a class|
|[[insert|Console-Command-Insert]]|Inserts a new record in the current database using the SQL syntax. To know more about the [[SQL syntax go here|SQL-Query]]|
|[[js|Javascript-Command#via_console]]|Executes a Javascript in the console|
|[[jss|Javascript-Command#via_console]]|Executes a Javascript in the server|
|[[Console Command List Databases|list databases]]|List the available databases|
|[[load record|Console-Command-Load-Record]]|Loads a record in memory and set it as the current one|
|[[Profiler|Console-Command-Profiler]]|Controls the [[Profiler]]|
|[[properties|Console-Command-Properties]]|Returns all the configured properties|
|pwd|Display current path|
|[[rebuild index|SQL-Rebuild-Index]]|Rebuild an index|
|[[Console Release Database|release database]]|Releases a [[Console Freeze Database|frozed]] database|
|[[reload record|Console-Command-Reload-Record]]|Reloads a record in memory and set it as the current one|
|[[Console Command Reload Schema|reload schema]]|Reloads the schema|
|[[rollback|Console-Command-Rollback]]|Rollbacks the active transaction started with [[begin|Console-Command-Begin]]|
|[[select|Console-Command-Select]]|Executes a SQL query against the database and display the results. To know more about the [[SQL syntax go here|SQL-Query]]|
|[[revoke|SQL-Revoke]]|Revokes a permission to a user|
|[[set|Console-Command-Set]]|Changes the value of a property|
|[[Console Command Sleep|sleep]]|Sleep for the time specified. Useful on scripts|
|[[show holes|Console-Command-Show-Holes]]|Displays the database's holes|
|[[traverse|SQL-Traverse]]|Traverse a graph of records|
|[[Console Command Truncate Class|truncate class]]|Remove all the records of a class (by truncating all the underlying configured clusters)|
|[[Console Command Truncate Cluster|truncate cluster]]|Remove all the records of a cluster|
|[[Console Command Truncate Record|truncate record]]|Truncate a record you can't delete because it's corrupted|
|[[update|Console-Command-Update]]|Updates a record in the current database using the SQL syntax. To know more about the [[SQL syntax go here|SQL-Query]]|
|help|Prints this help|
|exit|Closes the console|

## Extend the console with custom command

Edit the [OConsoleDatabaseApp](http://www.google.com/codesearch#Q2eMNvxgD0M/trunk/tools/src/main/java/com/orientechnologies/orient/console/OConsoleDatabaseApp.java&q=oconsoleda%20package:http://orient%5C.googlecode%5C.com) class and add a new method. There's an auto discovering system that put the new method between the available commands. To provide a description of the command use the annotations (look below). The command name must follow the Java code convention where to separate works just use the Camel-case.

So, for example, if you want to create the brand new "move cluster" command:

```java
@ConsoleCommand(description = "Move the physical location of cluster files")
public void moveCluster(
  @ConsoleParameter(name = "cluster-name", description = "The name or the id of the cluster to remove") String iClusterName,
  @ConsoleParameter(name = "target-path", description = "path of the new position where to move the cluster files") String iNewPath ) {
   
  checkCurrentDatabase(); // THE DB MUST BE OPENED
    
  System.out.println("Moving cluster '" + iClusterName + "' to path " + iNewPath + "...");
}
```
If you type:

    orientdb> help

Your new command will appear. And now try:

```
orientdb> move cluster foo /temp
    
Moving cluster 'foo' to path /temp...
```

Don't miss to contribute your command to the [OrientDB Community](https://groups.google.com/forum/#!forum/orient-database)! ;-)