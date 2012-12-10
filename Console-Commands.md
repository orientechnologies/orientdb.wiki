# Console command list

# Introduction

<wiki:toc max_depth="4" />

The OrientDB Console is a Java Application made to work against OrientDB databases and Server instances.

## Interactive mode

This is the default mode. Just launch the console by executing the script **bin/console.sh** (or **bin/console.bat** in MS Windows systems). Assure to have execution permission on it.

Once started the console is ready to accepts commands.
    OrientDB console v.1.1.0 (build 11200) www.orientechnologies.com
    Type 'help' to display all the commands supported.
    
    orientdb>

To know all the supported commands look to [commands](#Console_Commands).

## Batch mode

To execute commands in batch mode run the **bin/console.sh** (or **bin/console.bat** in MS Windows systems) script passing all the commands separated with semicolon ";". Example:

    > console.bat "connect remote:localhost/demo;select * from profile"

Or call the console script passing the name of the file in text format containing the list of commands to execute. Commands must be separated with semicolon ";". Example:

    > console.bat commands.txt


# Console commands

To know all the commands supported by the Orient console open it and type **help** or **?**.

<table>
  <tr><td>**Command**</td><td>**Description**</td></tr>
  <tr><td>[[Console Command Alter Class|alter class]]</td><td>Changes the class schema</td></tr>
  <tr><td>[[Console Command Alter Class|alter cluster]]</td><td>Changes the cluster attributes</td></tr>
  <tr><td>[[Console Command Alter Class|alter database]]</td><td>Changes the database attributes</td></tr>
  <tr><td>[[Console Command Alter Property|alter property]]</td><td>Changes the class's property schema</td></tr>
  <tr><td>[[Console Command Begin|begin]]</td><td>Begins a new transaction</td></tr>
  <tr><td>[[Console Command Browse Class|browse class]]</td><td>Browses all the records of a class</td></tr>
  <tr><td>[[Console Command Browse Cluster|browse cluster]]</td><td>Browses all the records of a cluster</td></tr>
  <tr><td>[[Console Command Check Database|check database]]</td><td>Checks the database integrity</td></tr>
  <tr><td>[[Console Command Classes|classes]]</td><td>Displays all the configured classes</td></tr>
  <tr><td>[[Console Command Cluster Status|cluster status]]</td><td>Displays the status of distributed cluster of servers</td></tr>
  <tr><td>[[Console Command Clusters|clusters]]</td><td>Displays all the configured clusters</td></tr>
  <tr><td>[[Console Command Commit|commit]]</td><td>Commits an active transaction</td></tr>
  <tr><td>[[Console Command Compare Databases|compare database]]</td><td>Compare 2 databases</td></tr>
  <tr><td>[compact database](SQLCompactDatabase)</td><td>Compacts the database reducing the free holes</td></tr>
  <tr><td>[[Console Command Config|config]]</td><td>Displays the configuration where the opened database is located (local or remote)</td></tr>
  <tr><td>[[Console Command Config Get|config get]]</td><td>Returns a configuration value</td></tr>
  <tr><td>[[Console Command Config Set|config set]]</td><td>Set a configuration value</td></tr>
  <tr><td>[[Console Command Connect|connect]]</td><td>Connects to a database</td></tr>
  <tr><td>[[Console Command Copy Database|copy database]]</td><td>Copies a database to a remote server</td></tr>
  <tr><td>[[Console Command Create Cluster|create cluster]]</td><td>Creates a new cluster inside a database</td></tr>
  <tr><td>[[Console Command Create Db|create class]]</td><td>Creates a new class</td></tr>
  <tr><td>[[Console Command Create Cluster|create cluster]]</td><td>Creates a new record cluster</td></tr>
  <tr><td>[[Console Command Create Db|create database]]</td><td>Creates a new database</td></tr>
  <tr><td>[[Console Command Create Data Segment|create datasegment]]</td><td>Creates a new data-segment</td></tr>
  <tr><td>[create edge](SQLCreateEdge)</td><td>Create a new edge connecting two vertices</td></tr>
  <tr><td>[create index](SQLCreateIndex)</td><td>Create a new index</td></tr>
  <tr><td>[create link](SQLCreateLink)</td><td>Create a link reading a RDBMS JOIN</td></tr>
  <tr><td>[create vertex](SQLCreateVertex)</td><td>Create a new vertex</td></tr>
  <tr><td>[[Console Command Declare Intent|declare intent]]</td><td>Declares an intent</td></tr>
  <tr><td>[[Console Command Delete|delete]]</td><td>Deletes a record from the database using the SQL syntax. To know more about the [SQL syntax go here](SQLQuery)</td></tr>
  <tr><td>[[Console Command Dictionary Keys|dictionary keys]]</td><td>Displays all the keys in the database dictionary</td></tr>
  <tr><td>[[Console Command Dictionary Get|dictionary get]]</td><td>Loookups for a record using the dictionary. If found set it as the current record</td></tr>
  <tr><td>[[Console Command Dictionary Put|dictionary put]]</td><td>Inserts or modify an entry in the database dictionary. The entry is composed by key=String, value=record-id</td></tr>
  <tr><td>[[Console Command Dictionary Remove|dictionary remove]]</td><td>Removes the association in the dictionary</td></tr>
  <tr><td>[[Console Command Disconnect|disconnect]]</td><td>Disconnects from the current database</td></tr>
  <tr><td>[[Console Command Display Record|display record]]</td><td>Displays current record's attributes</td></tr>
  <tr><td>[[Console Command Display Raw Record|display raw record]]</td><td>Displays current record's raw format</td></tr>
  <tr><td>[drop class](SQLDropClass)</td><td>Drop a class</td></tr>
  <tr><td>[drop cluster](SQLDropCluster)</td><td>Drop a cluster</td></tr>
  <tr><td>[[Console Command Drop Db|drop database]]</td><td>Drop a database</td></tr>
  <tr><td>[drop index](SQLDropIndex)</td><td>Drop an index</td></tr>
  <tr><td>[drop property](SQLDropProperty)</td><td>Drop a property from a schema class</td></tr>
  <tr><td>[explain](SQLExplain)</td><td>Explain a command by displaying the profiling values while executing it</td></tr>
  <tr><td>[[Console Command Export|export database]]</td><td>Exports a database</td></tr>
  <tr><td>[[Console Command Export Record|export record]]</td><td>Exports a record in any of the supported format (i.e. json)</td></tr>
  <tr><td>[find references](SQLFindReferences)</td><td>Find the references to a record</td></tr>
  <tr><td>[[Console Freeze Database|freeze database]]</td><td>Freezes the database locking all the changes. Use this to raw backup. Once frozen it use the [[Console Release Database|release database]] to release it</td></tr>
  <tr><td>[[Console Command Get|get]]</td><td>Returns the value of a property</td></tr>
  <tr><td>[grant](SQLGrant)</td><td>Grants a permission to a user</td></tr>
  <tr><td>[[Console Command Import|import database]]</td><td>Imports a database previously exported</td></tr>
  <tr><td>[[Console Command Indexes|indexes]]</td><td>Displays information about indexes</td></tr>
  <tr><td>[[Console Command Info|info]]</td><td>Displays information about current status</td></tr>
  <tr><td>[[Console Command Info Class|info class]]</td><td>Displays information about a class</td></tr>
  <tr><td>[[Console Command Insert|insert]]</td><td>Inserts a new record in the current database using the SQL syntax. To know more about the [SQL syntax go here](SQLQuery)</td></tr>
  <tr><td>[js](JavascriptCommand#Via_console)</td><td>Executes a Javascript in the console</td></tr>
  <tr><td>[jss](JavascriptCommand#Via_console)</td><td>Executes a Javascript in the server</td></tr>
  <tr><td>[[Console Command List Databases|list databases]]</td><td>List the available databases</td></tr>
  <tr><td>[[Console Command Load Record|load record]]</td><td>Loads a record in memory and set it as the current one</td></tr>
  <tr><td>[[Console Command Profiler|profiler]]</td><td>Controls the [[Profiler]]</td></tr>
  <tr><td>[[Console Command Properties|properties]]</td><td>Returns all the configured properties</td></tr>
  <tr><td>pwd</td><td>Display current path</td></tr>
  <tr><td>[rebuild index](SQLRebuildIndex)</td><td>Rebuild an index</td></tr>
  <tr><td>[[Console Release Database|release database]]</td><td>Releases a [[Console Freeze Database|frozed]] database</td></tr>
  <tr><td>[[Console Command Reload Record|reload record]]</td><td>Reloads a record in memory and set it as the current one</td></tr>
  <tr><td>[[Console Command Reload Schema|reload schema]]</td><td>Reloads the schema</td></tr>
  <tr><td>[[Console Command Rollback|rollback]]</td><td>Rollbacks the active transaction started with [[Console Command Begin|begin]]</td></tr>
  <tr><td>[[Console Command Select|select]]</td><td>Executes a SQL query against the database and display the results. To know more about the [SQL syntax go here](SQLQuery)</td></tr>
  <tr><td>[revoke](SQLRevoke)</td><td>Revokes a permission to a user</td></tr>
  <tr><td>[[Console Command Set|set]]</td><td>Changes the value of a property</td></tr>
  <tr><td>[[Console Command Sleep|sleep]]</td><td>Sleep for the time specified. Useful on scripts</td></tr>
  <tr><td>[[Console Command Show Holes|show holes]]</td><td>Displays the database's holes</td></tr>
  <tr><td>[traverse](SQLTraverse)</td><td>Traverse a graph of records</td></tr>
  <tr><td>[[Console Command Truncate Class|truncate class]]</td><td>Remove all the records of a class (by truncating all the underlying configured clusters)</td></tr>
  <tr><td>[[Console Command Truncate Cluster|truncate cluster]]</td><td>Remove all the records of a cluster</td></tr>
  <tr><td>[[Console Command Truncate Record|truncate record]]</td><td>Truncate a record you can't delete because it's corrupted</td></tr>
  <tr><td>[[Console Command Update|update]]</td><td>Updates a record in the current database using the SQL syntax. To know more about the [SQL syntax go here](SQLQuery)</td></tr>
  <tr><td>help</td><td>Prints this help</td></tr>
  <tr><td>exit</td><td>Closes the console</td></tr>
</table>

# Extend the console with custom command

Edit the [OConsoleDatabaseApp](http://www.google.com/codesearch#Q2eMNvxgD0M/trunk/tools/src/main/java/com/orientechnologies/orient/console/OConsoleDatabaseApp.java&q=oconsoleda%20package:http://orient%5C.googlecode%5C.com) class and add a new method. There's an auto discovering system that put the new method between the available commands. To provide a description of the command use the annotations (look below). The command name must follow the Java code convention where to separate works just use the Camel-case.

So, for example, if you want to create the brand new "move cluster" command:
    @ConsoleCommand(description = "Move the physical location of cluster files")
    public void moveCluster(
      @ConsoleParameter(name = "cluster-name", description = "The name or the id of the cluster to remove") String iClusterName,
      @ConsoleParameter(name = "target-path", description = "path of the new position where to move the cluster files") String iNewPath ) {
    
      checkCurrentDatabase(); // THE DB MUST BE OPENED
    
      System.out.println("Moving cluster '" + iClusterName + "' to path " + iNewPath + "...");
    }
If you type:
    > console
    > help
Your new command will appear. And now try:
    > move cluster foo /temp
    
    Moving cluster 'foo' to path /temp...

Don't miss to contribute your command to the OrientDB community! ;-)