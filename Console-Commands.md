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

# Console commands

To know all the commands supported by the Orient console open it and type **help** or **?**.

<table>
  <tr><th>Command</th><th>Description</th></tr>
  <tr><td>[[Console Command Alter Class|alter class]]</td><td>Changes the class schema</td></tr>
  <tr><td>[[Console Command Alter Class|alter cluster]]</td><td>Changes the cluster attributes</td></tr>
  <tr><td>[[Console Command Alter Class|alter database]]</td><td>Changes the database attributes</td></tr>
  <tr><td>[[Console Command Alter Property|alter property]]</td><td>Changes the class's property schema</td></tr>
  <tr><td>[[begin|Console-Command-Begin]]</td><td>Begins a new transaction</td></tr>
  <tr><td>[[browse class|Console-Command-Browse-Class]]</td><td>Browses all the records of a class</td></tr>
  <tr><td>[[browse cluster|Console-Command-Browse-Cluster]]</td><td>Browses all the records of a cluster</td></tr>
  <tr><td>[[Console Command Check Database|check database]]</td><td>Checks the database integrity</td></tr>
  <tr><td>[[classes|Console-Command-Classes]]</td><td>Displays all the configured classes</td></tr>
  <tr><td>[[Console Command Cluster Status|cluster status]]</td><td>Displays the status of distributed cluster of servers</td></tr>
  <tr><td>[[clusters|Console-Command-Clusters]]</td><td>Displays all the configured clusters</td></tr>
  <tr><td>[[commit|Console-Command-Commit]]</td><td>Commits an active transaction</td></tr>
  <tr><td>[[Console Command Compare Databases|compare database]]</td><td>Compare 2 databases</td></tr>
  <tr><td>[compact database](SQLCompactDatabase)</td><td>Compacts the database reducing the free holes</td></tr>
  <tr><td>[[config|Console-Command-Config]]</td><td>Displays the configuration where the opened database is located (local or remote)</td></tr>
  <tr><td>[[config get|Console-Command-Config-Get]]</td><td>Returns a configuration value</td></tr>
  <tr><td>[[config set|Console-Command-Config-Set]]</td><td>Set a configuration value</td></tr>
  <tr><td>[[connect|Console-Command-Connect]]</td><td>Connects to a database</td></tr>
  <tr><td>[[Console Command Copy Database|copy database]]</td><td>Copies a database to a remote server</td></tr>
  <tr><td>[[create cluster|Console-Command-Create-Cluster]]</td><td>Creates a new cluster inside a database</td></tr>
  <tr><td>[[create class|Console-Command-Create-Class]]</td><td>Creates a new class</td></tr>
  <tr><td>[[create cluster|Console-Command-Create-Cluster]]</td><td>Creates a new record cluster</td></tr>
  <tr><td>[[create database|Console-Command-Create-Db]]</td><td>Creates a new database</td></tr>
  <tr><td>[[Console Command Create Data Segment|create datasegment]]</td><td>Creates a new data-segment</td></tr>
  <tr><td>[[create edge|SQL-Create-Edge]]</td><td>Create a new edge connecting two vertices</td></tr>
  <tr><td>[[create index|SQL-Create-Index]]</td><td>Create a new index</td></tr>
  <tr><td>[[create link|SQL-Create-Link]]</td><td>Create a link reading a RDBMS JOIN</td></tr>
  <tr><td>[[create vertex|SQL-Create-Vertex]]</td><td>Create a new vertex</td></tr>
  <tr><td>[[declare intent|Console-Command-Declare-Intent]]</td><td>Declares an intent</td></tr>
  <tr><td>[[delete|Console-Command-Delete]]</td><td>Deletes a record from the database using the SQL syntax. To know more about the [[SQL syntax go here|SQL-Query]]</td></tr>
  <tr><td>[[dictionary keys|Console-Command-Dictionary-Keys]]</td><td>Displays all the keys in the database dictionary</td></tr>
  <tr><td>[[dictionary get|Console-Command-Dictionary-Get]]</td><td>Loookups for a record using the dictionary. If found set it as the current record</td></tr>
  <tr><td>[[dictionary put|Console-Command-Dictionary-Put]]</td><td>Inserts or modify an entry in the database dictionary. The entry is composed by key=String, value=record-id</td></tr>
  <tr><td>[[dictionary remove|Console-Command-Dictionary-Remove]]</td><td>Removes the association in the dictionary</td></tr>
  <tr><td>[[disconnect|Console-Command-Disconnect]]</td><td>Disconnects from the current database</td></tr>
  <tr><td>[[display record|Console-Command-Display-Record]]</td><td>Displays current record's attributes</td></tr>
  <tr><td>[[Console Command Display Raw Record|display raw record]]</td><td>Displays current record's raw format</td></tr>
  <tr><td>[[drop class|SQL-Drop-Class]]</td><td>Drop a class</td></tr>
  <tr><td>[drop cluster](SQLDropCluster)</td><td>Drop a cluster</td></tr>
  <tr><td>[[drop database|Console-Command-Drop-Db]]</td><td>Drop a database</td></tr>
  <tr><td>[[drop index|SQL-Drop-Index]]</td><td>Drop an index</td></tr>
  <tr><td>[[drop property|SQL-Drop-Property]]</td><td>Drop a property from a schema class</td></tr>
  <tr><td>[[explain|SQL-Explain]]</td><td>Explain a command by displaying the profiling values while executing it</td></tr>
  <tr><td>[[export database|Console-Command-Export]]</td><td>Exports a database</td></tr>
  <tr><td>[[export record|Console-Command-Export-Record]]</td><td>Exports a record in any of the supported format (i.e. json)</td></tr>
  <tr><td>[[find references|SQL-Find-References]]</td><td>Find the references to a record</td></tr>
  <tr><td>[[Console Freeze Database|freeze database]]</td><td>Freezes the database locking all the changes. Use this to raw backup. Once frozen it use the [[Console Release Database|release database]] to release it</td></tr>
  <tr><td>[[get|Console-Command-Get]]</td><td>Returns the value of a property</td></tr>
  <tr><td>[[grant|SQL-Grant]]</td><td>Grants a permission to a user</td></tr>
  <tr><td>[[import database|Console-Command-Import]]</td><td>Imports a database previously exported</td></tr>
  <tr><td>[[Console Command Indexes|Indexes]]</td><td>Displays information about indexes</td></tr>
  <tr><td>[[info|Console-Command-Info]]</td><td>Displays information about current status</td></tr>
  <tr><td>[[info class|Console-Command-Info-Class]]</td><td>Displays information about a class</td></tr>
  <tr><td>[[insert|Console-Command-Insert]]</td><td>Inserts a new record in the current database using the SQL syntax. To know more about the [[SQL syntax go here|SQL-Query]]</td></tr>
  <tr><td>[[js|Javascript-Command#via_console]]</td><td>Executes a Javascript in the console</td></tr>
  <tr><td>[[jss|Javascript-Command#via_console]]</td><td>Executes a Javascript in the server</td></tr>
  <tr><td>[[Console Command List Databases|list databases]]</td><td>List the available databases</td></tr>
  <tr><td>[[load record|Console-Command-Load-Record]]</td><td>Loads a record in memory and set it as the current one</td></tr>
  <tr><td>[[Profiler|Console-Command-Profiler]]</td><td>Controls the [[Profiler]]</td></tr>
  <tr><td>[[properties|Console-Command-Properties]]</td><td>Returns all the configured properties</td></tr>
  <tr><td>pwd</td><td>Display current path</td></tr>
  <tr><td>[[rebuild index|SQL-Rebuild-Index]]</td><td>Rebuild an index</td></tr>
  <tr><td>[[Console Release Database|release database]]</td><td>Releases a [[Console Freeze Database|frozed]] database</td></tr>
  <tr><td>[[reload record|Console-Command-Reload-Record]]</td><td>Reloads a record in memory and set it as the current one</td></tr>
  <tr><td>[[Console Command Reload Schema|reload schema]]</td><td>Reloads the schema</td></tr>
  <tr><td>[[rollback|Console-Command-Rollback]]</td><td>Rollbacks the active transaction started with [[begin|Console-Command-Begin]]</td></tr>
  <tr><td>[[select|Console-Command-Select]]</td><td>Executes a SQL query against the database and display the results. To know more about the [[SQL syntax go here|SQL-Query]]</td></tr>
  <tr><td>[[revoke|SQL-Revoke]]</td><td>Revokes a permission to a user</td></tr>
  <tr><td>[[set|Console-Command-Set]]</td><td>Changes the value of a property</td></tr>
  <tr><td>[[Console Command Sleep|sleep]]</td><td>Sleep for the time specified. Useful on scripts</td></tr>
  <tr><td>[[show holes|Console-Command-Show-Holes]]</td><td>Displays the database's holes</td></tr>
  <tr><td>[[traverse|SQL-Traverse]]</td><td>Traverse a graph of records</td></tr>
  <tr><td>[[Console Command Truncate Class|truncate class]]</td><td>Remove all the records of a class (by truncating all the underlying configured clusters)</td></tr>
  <tr><td>[[Console Command Truncate Cluster|truncate cluster]]</td><td>Remove all the records of a cluster</td></tr>
  <tr><td>[[Console Command Truncate Record|truncate record]]</td><td>Truncate a record you can't delete because it's corrupted</td></tr>
  <tr><td>[[update|Console-Command-Update]]</td><td>Updates a record in the current database using the SQL syntax. To know more about the [[SQL syntax go here|SQL-Query]]</td></tr>
  <tr><td>help</td><td>Prints this help</td></tr>
  <tr><td>exit</td><td>Closes the console</td></tr>
</table>

# Extend the console with custom command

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

Don't miss to contribute your command to the OrientDB community! ;-)
