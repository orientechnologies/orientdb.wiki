Installation needs you have downloaded OrientDB before. If you haven't an OrientDB distribution goto [[Download]]. If you already have a database created with OrientDB read the [[Upgrade]] page.

## Operating System

OrientDB runs on every operating system that has an implementation of Java Virtual Machine (JVM). These include:
- All Linux distributions, included for ARM (Raspberry Pi, etc)
- Mac OS X
- Microsoft Windows from 95/NT onward
- Sun Solaris
- HP-UX
- IBM AIX

## Java Runtime Environment

OrientDB requires Java SE 6 or superios to be installed in order to deploy the Server component. You can check which version of Java SE you have installed by typing "java -version" in a command shell (or a command prompt for Windows users):

```java
    > java -version
    
    java version "1.6.0_20"
    Java(TM) SE Runtime Environment (build 1.6.0_20-b02)
    Java HotSpot(TM) Client VM (build 16.3-b01, mixed mode, sharing)
```

## Install Regular distribution

OrientDB is distributed in both ZIP and TAR.GZ files. Both version can run on all the OSs, but usually Windows user prefer ZIP file, while Unix, Linux and MacOSX users prefer the .TAR.GZ distribution. You can download the latest version at the [[Download Page|Download]]. To install, just extract the contents of the downloaded archive into a folder on your computer.

To know installation on specific environment please follow the guide below:
- [Install on UBUNTU](http://famvdploeg.com/blog/2013/01/setting-up-an-orientdb-server-on-ubuntu/)
- [Install on JBoss AS](http://team.ops4j.org/wiki/display/ORIENT/Installation+on+JBoss+AS)
- [Install on GlassFish](http://team.ops4j.org/wiki/display/ORIENT/Installation+on+GlassFish)
- [Install as service on Unix, Linux and MacOSX](Unix Service)
- [Install as service on Windows](Windows Service)

If you've a Linux/Unix/MacOSX system assure you have the rights to execute the commands located in the "bin" directory. Just follow these simple steps:

```
> cd bin
> chmod u+x *.sh
```

Now all the files with extension *.sh, like the server.sh and console.sh can be executed.

### Contents of the archive

The Orient distribution contains the following folders:
<table><tbody>
  <tr><th>Folder</th><th>Description</th></tr>
  <tr><td> benchmarks </td><td> Set of performance tests </td></tr>
  <tr><td> bin </td><td> Scripts to run Orient server and console </td></tr>
  <tr><td> config </td><td> Configuration files </td></tr>
  <tr><td> databases </td><td> Default place to store databases </td></tr>
  <tr><td> lib </td><td> Compiled Java archives with OrientDB </td></tr>
  <tr><td> log </td><td> Server log files </td></tr>
  <tr><td> plugins </td><td> Additional plugins like [Studio web tool](https://github.com/orientechnologies/orientdb-studio/wiki) and [Lucene Indexes](https://github.com/orientechnologies/orientdb-lucene/wiki) </td></tr>
  <tr><td> www </td><td> Web static contents </td></tr>
</tbody></table>

### Starting the server

To start OrientDB server, go to the `bin` folder and run script `server.sh` for Unix-like operating system, or `server.bat` for Windows. You may have to set the execute permission on the script file before running it.

### Running the console

Once Orient is installed on your system, you can open the console by double-clicking on **console** script or by executing it from a command shell. The output should be like this:
```
OrientDB console v.1.6.1 www.orientechnologies.com
Type 'help' to display all the commands supported.

orientdb>
```

Type **?** to show all the commands supported by the console. FOr ore information about them, go to [[Console Commands]]. By typing **?** command, output will be the following:

```
    orientdb> ?
    
    AVAILABLE COMMANDS:
    
    * create database     Create a new database
    * create cluster      Create a new cluster inside a database
    * create record       Create a new record
    * load record         Load a record in memory and set it as the current one
    * display record      Display current record's attributes
    * browse class        Browse all the records of a class
    * browse cluster      Browse all the records of a cluster
    * clusters            Display all the configured clusters
    * dictionary keys     Display all the keys in the database dictionary
    * dictionary get      Loookup for a record using the dictionary. If found, set it as the current record
    * dictionary put      Insert or modify an entry in the database dictionary. The entry is comprised by key=String, value=record-id
    * dictionary remove   Remove the association in the dictionary
    * export database     Export a database
    * export record       Export the current record in the requested format
    * get                 Return the value of a property
    * classes             Display all the configured classes
    * set                 Change the value of a property
    * connect             Connect to a database
    * properties          Return all the configured properties
    * info                Display information about current status
    * disconnect          Disconnect from the current database
    * select              Execute a query against the database and display the results
    * help                Print this help
    * exit                Close the console
```

You can now open the "GratefulDeadConcerts" database shipped with the OrientDB distribution by using the [[connect|Console-Command-Connect]] command:

```
orientdb> connect plocal:../databases/GratefulDeadConcerts admin admin
```

This will open the database located "locally" in your file system using the administrator account. For more information about the databases and the proper formats of URLs go [[here|Concepts#database]]. The output of the previous command should be the following:

```
orientdb> connect plocal:../databases/GratefulDeadConcerts admin admin
Connecting to database [plocal:../databases/GratefulDeadConcerts]...OK
```

Once connected, you may view the information about the database by typing [[info|Console-Command-Info]] command:

```
orientdb> info

Current database: GratefulDeadConcerts (url=plocal:../databases/GratefulDeadConcerts)

DATABASE PROPERTIES:
--------------------------------+----------------------------------------------------+
 NAME                           | VALUE                                              |
--------------------------------+----------------------------------------------------+
 Name                           | null                                               |
 Version                        | 6                                                  |
 Date format                    | yyyy-MM-dd                                         |
 Datetime format                | yyyy-MM-dd HH:mm:ss                                |
 Schema RID                     | #0:1                                               |
 Index Manager RID              | #0:2                                               |
 Dictionary RID                 | null                                               |
--------------------------------+----------------------------------------------------+

CLUSTERS:
----------------------------------------------+-------+---------------------+---------+-----------------+
 NAME                                         |   ID  | TYPE                | DATASEG | RECORDS         |
----------------------------------------------+-------+---------------------+---------+-----------------+
 default                                      |     3 | PHYSICAL            |      -1 |               0 |
 e                                            |    10 | PHYSICAL            |      -1 |               0 |
 followed_by                                  |    11 | PHYSICAL            |      -1 |            7047 |
 index                                        |     1 | PHYSICAL            |      -1 |               2 |
 internal                                     |     0 | PHYSICAL            |      -1 |               3 |
 manindex                                     |     2 | PHYSICAL            |      -1 |               1 |
 ofunction                                    |     7 | PHYSICAL            |      -1 |               0 |
 orids                                        |     6 | PHYSICAL            |      -1 |             428 |
 orole                                        |     4 | PHYSICAL            |      -1 |               3 |
 oschedule                                    |     8 | PHYSICAL            |      -1 |               0 |
 ouser                                        |     5 | PHYSICAL            |      -1 |               3 |
 sung_by                                      |    12 | PHYSICAL            |      -1 |               4 |
 v                                            |     9 | PHYSICAL            |      -1 |             809 |
 written_by                                   |    13 | PHYSICAL            |      -1 |               2 |
----------------------------------------------+-------+---------------------+---------+-----------------+
 TOTAL = 14                                                                 |         |            8302 |
----------------------------------------------------------------------------+---------+-----------------+

CLASSES:
----------------------------------------------+------------------------------------+------------+----------------+
 NAME                                         | SUPERCLASS                         | CLUSTERS   | RECORDS        |
----------------------------------------------+------------------------------------+------------+----------------+
 E                                            |                                    | 10         |           7053 |
 followed_by                                  | E                                  | 11         |           7047 |
 OFunction                                    |                                    | 7          |              0 |
 OIdentity                                    |                                    | -          |              6 |
 ORestricted                                  |                                    | -          |              0 |
 ORIDs                                        |                                    | 6          |            428 |
 ORole                                        | OIdentity                          | 4          |              3 |
 OSchedule                                    |                                    | 8          |              0 |
 OTriggered                                   |                                    | -          |              0 |
 OUser                                        | OIdentity                          | 5          |              3 |
 sung_by                                      | E                                  | 12         |              4 |
 V                                            |                                    | 9          |            809 |
 written_by                                   | E                                  | 13         |              2 |
----------------------------------------------+------------------------------------+------------+----------------+
 TOTAL = 13                                                                                                15355 |
----------------------------------------------+------------------------------------+------------+----------------+

INDEXES:
----------------------------------------------+------------+-----------------------+----------------+------------+
 NAME                                         | TYPE       |         CLASS         |     FIELDS     | RECORDS    |
----------------------------------------------+------------+-----------------------+----------------+------------+
 dictionary                                   | DICTIONARY |                       |                |          0 |
 ORole.name                                   | UNIQUE     | ORole                 | name           |          3 |
 OUser.name                                   | UNIQUE     | OUser                 | name           |          3 |
----------------------------------------------+------------+-----------------------+----------------+------------+
 TOTAL = 3                                                                                                     6 |
-----------------------------------------------------------------------------------------------------------------+
```

Now you have OrientDB installed at your machine and we suggest you to study the following pages of the manual to start integrating it with your applications:

- [[Learn how to develop your very first application with OrientDB|Java-API]]

- [[Get acquainted with the console|Console-Commands]]