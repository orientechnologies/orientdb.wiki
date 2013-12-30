[Previous (Run the server)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-server) - [Next (Classes)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Classes)

OrientDB provides a command line interface. It can be used to connect and work with the remote or local OrientDB servers.

You can start the command line interface by executing **console.sh** (or **console.bat** on Windows) which is located in "bin" directory:

    > cd bin
    > ./console.sh

You should now see a welcome message:

    OrientDB console v.1.6 www.orientechnologies.com
    Type 'help' to display all the commands supported.
    
    orientdb>

Type the "help" or "?" command to see all available console commands:

    orientdb> help
    
    AVAILABLE COMMANDS:
    
    * alter class <command-text>                                            Alter a class in the database schema
    * alter cluster <command-text>                                          Alters a cluster in the current database. The cluster can be physical or memory
    * alter database <command-text>                                         Alter a database property
    * alter property <command-text>                                         Alter a class property in the database schema
    * begin                                                                 Begins a transaction. All the changes will remain local
    * browse class <class-name>                                             Browse all records of a class
    * browse cluster <cluster-name>                                         Browse all records of a cluster
    * check database <options>                                              Check database integrity
    * classes                                                               Display all the configured classes
    * cluster status                                                        Displays the status of the cluster nodes
    * clusters                                                              Display all the configured clusters
    * commit                                                                Commits transaction changes to the database
    * compare databases <db1-url> <db2-url> <user-name> <user-password>     Compare two databases
    * config                                                                Return all the configuration values
    * config get <config-name>                                              Return the value of a configuration value
    * config set <config-name> <config-value>                               Change the value of a configuration value
    * connect <url> <user> <password>                                       Connect to a database or a remote Server instance
    * copy database <db-name> <db-user> <db-password> <server-name> <engine-name>Copy a database to a remote server
    * create class <command-text>                                           Create a class
    * create cluster <cluster-name> <cluster-type> <data-segment> <location> <position>Create a new cluster in the current database. The cluster can be physical or memory
    * create database <database-url> <user> <password> <storage-type> <db-type>Create a new database
    * create datasegment <datasegment-name> <datasegment-location>          Create a new data-segment in the current database.
    * create edge <command-text>                                            Create a new edge into the database
    * create index <command-text>                                           Create an index against a property
    * create link <command-text>                                            Create a link from a JOIN
    * create property <command-text>                                        Create a property
    * create vertex <command-text>                                          Create a new vertex into the database
    * declare intent <Intent name>                                          Declare an intent
    * delete <command-text>                                                 Delete records from the database
    * dictionary get <key>                                                  Loook up a record using the dictionary. If found, set it as the current record
    * dictionary keys                                                       Display all keys in the database dictionary
    * dictionary put <key> <record-id>                                      Insert or modify an entry in the database dictionary. The entry is comprised of key=String, value=record-id
    * dictionary remove <key>                                               Remove the association in the dictionary
    * disconnect                                                            Disconnect from the current database
    * display raw record <rid>                                              Display a record as raw bytes
    * display record <number>                                               Display current record attributes
    * drop class <command-text>                                             Remove a class from the schema
    * drop cluster <cluster-name>                                           Remove a cluster in the current database. The cluster can be physical or memory
    * drop database                                                         Delete the current database
    * drop database <database-url> <user> <password>                        Delete the specified database
    * drop index <command-text>                                             Remove an index
    * drop property <command-text>                                          Remove a property from a class
    * explain <command-text>                                                Explain how a command is executed profiling it
    * export database <options>                                             Export a database
    * export record <format> <options>                                      Export the current record in the requested format
    * export schema <output-file>                                           Export a database schema
    * find references <command-text>                                        Find all references the target record id @rid
    * freeze database                                                       Freeze database and flush on the disk
    * get <property-name>                                                   Return the value of a property
    * grant <text>                                                          Grant privileges to a role
    * import database <options>                                             Import a database into the current one
    * indexes                                                               Display all indexes
    * info                                                                  Display information about the database
    * info class <class-name>                                               Display the schema of a class
    * insert <command-text>                                                 Insert a new record into the database
    * js <text>                                                             Execute javascript commands in the console
    * jss <text>                                                            Execute javascript commands against a remote server
    * list databases                                                        List all the databases available on the connected server
    * load record <record-id>                                               Load a record in memory and set it as the current
    * load record <record-id> <fetch-plan>                                  Load a record in memory using passed fetch plan
    * profiler <profiler command>                                           Execute a command against the profiler
    * properties                                                            Return all configured properties
    * pwd                                                                   Display the current path
    * rebuild index <command-text>                                          Rebuild an index if it is automatic
    * release database                                                      Release database after freeze
    * reload record <record-id>                                             Reload a record and set it as the current one
    * reload record <record-id> <fetch-plan>                                Reloads a record using passed fetch plan
    * reload schema                                                         Reload the database schema
    * replication align <db-name> <server-name> <options>                   Align two databases in different servers
    * replication get conflicts <db-name>                                   Gets the replication conflicts for a database against a remote server
    * replication get journal <db-name> <server-name>                       Gets the replication journal for a database against a remote server
    * replication reset journal <db-name> <server-name>                     Resets the replication journal for a database against a remote server
    * revoke <text>                                                         Revoke privileges to a role
    * rollback                                                              Rolls back transaction changes to the previous state
    * select <query-text>                                                   Execute a query against the database and display the results
    * set <property-name> <property-value>                                  Change the value of a property
    * show holes                                                            Shows the holes in current storage
    * sleep                                                                 Sleep X milliseconds
    * traverse <query-text>                                                 Traverse records and display the results
    * truncate class <text>                                                 Truncate the class content in the current database
    * truncate cluster <text>                                               Truncate the cluster content in the current database
    * truncate record <text>                                                Truncate a record deleting it at low level
    * update <command-text>                                                 Update records in the database
    * help                                                                  Print this help
    * exit                                                                  Close the console

### Connecting to server instance

Some console commands such as `list databases` or `create database` can be run as long as you are connected to a server instance (you do not have to be connected to a database). Other commands require you to be connected to a database. Before you can connect to a fresh server instance and fully control it, you need to know the [root password](Security#orientdb-server-security). The root password is located in "config/orientdb-server-config.xml" (just search for the **users** element). If you want to change it, modify the XML file and then restart the server. 

If you have the required credentials, you should now be able to connect using the following command:

    orientdb> connect remote:localhost root someUglyPassword
    Connecting to remote Server instance [remote:localhost] with user 'root'...OK

Next, you can (for example)  list databases using the command:

    orientdb> list databases

    Found 1 databases:

    * GratefulDeadConcerts (plocal)

To connect to another database we can again use the `connect` command from the console and specify server URL, username and password. By default each database has "admin" user with password "admin" ([change the default password](Security#work-with-users) on your real database). To connect to the *GratefulDeadConcerts* database on the local server do the following:

    orientdb> connect remote:localhost/GratefulDeadConcerts admin admin
    Connecting to database [remote:localhost/GratefulDeadConcerts] with user 'admin'...OK

Let's analyze the URL we have used: remote:localhost/GratefulDeadConcerts. The first part is the protocol, *remote* in this case, which means to contact the server using the TCP/IP protocol. *localhost* is the host name or the IP address where the server resides, in this case it is on the same machine. *GratefulDeadConcerts* is the name of the database with which we want to connect. 

OrientDB distribution comes with the bundled database **GratefulDeadConcerts** which represents the Graph of the [Grateful Dead's](http://en.wikipedia.org/wiki/Grateful_Dead) concerts. This database can be used by anyone to start exploring the features and characteristics of OrientDB.

For more detailed information about the commands see [console](Console-Commands) page.

[Previous (Run the server)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-server) - [Next (Classes)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Classes)