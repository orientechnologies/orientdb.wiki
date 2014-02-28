[Previous (Document and graph model)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Document-and-graph-model)   -   [Next (Run the server)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-server)

OrientDB is available in 2 editions:
- **Community Edition** or the foundation. This edition is released as an open source project under the [Apache 2 license](http://www.apache.org/licenses/LICENSE-2.0.html). This license allows free usage even for commercial purposes.
- **[Enterprise Edition](http://www.orientechnologies.com/enterprise.htm)**. This version is released with a commercial license. It is built on Community Edition, but provides Enterprise class features like Query Profiling, Server Monitor, Metric Analyzer, Configurable Alerts, and much more. To learn more look at [Enterprise Edition](http://www.orientechnologies.com/enterprise.htm).

This tutorial refers to the last version of both editions: 1.6.

Both editions run on every operating system which has an implementation of Java Virtual Machine (JVM), for example:

 - All Linux distributions, including ARM (Raspberry Pi, etc.)
 - Mac OS X
 - Microsoft Windows from 95/NT or later
 - Solaris
 - HP-UX
 - IBM AIX

Therefore the only requirement for using OrientDB is to have installed [Java 1.6 or higher](http://www.java.com/en/download/). 

### Download binaries
The easiest and fastest way to start using OrientDB is to download binaries from the official web site [orientdb.org](http://www.orientdb.org/download.htm). Both distributions are platform independent and come in a compressed file which can be unpacked and used on your target system such as Windows, Mac OS X, Linux, Solaris, etc.

### Compile your own Community Edition
Alternatively, you can clone the Community Edition project from [GitHub](https://github.com/orientechnologies/orientdb) and compile it. This allows you access to the latest functionality. To build the Community Edition, you must first install [the Apache Ant tool](http://ant.apache.org/bindownload.cgi) and follow these steps:

    > git clone git@github.com:orientechnologies/orientdb.git
    > cd orientdb
    > ant clean install

After the compilation, all the binaries are placed under `../releases` directory.

### Change permissions
The Mac OS X, Linux, and UNIX based operating systems typically require you to change the permissions to execute scripts. The following command will apply the necessary permissions for these scripts in `bin` directory of the OrientDB distribution:

    > chmod 755 bin/*.sh
    > chmod -R 777 config

### Update Configuration
You will need to edit the configuration file (`./config/orientdb-server-config.xml`). Near line 90 will be a block for users, `<users></users>`. For starters, lets add a super-user called "admin". Insert the following line inside the users tags:

```xml
<user resources="*" password="admin" name="admin"/>
```

This will create a new user with the username and password set to "admin".

### Run the Server
There are two ways to run the server. If you are in the terminal, change directory to the `bin` directory:

    > cd bin

The quickest way is to run:

    > ./server.sh

However, the best way is to edit the `./bin/orientdb.sh` file. Near lines 5 and 6 there are two variables, `ORIENTDB_DIR` and `ORIENTDB_USER`. Update with your current OrientDB directory (where you moved the folder from `_releases_`, the dir you are currently in) and the user to run. Then you can run:

    > ./orientdb.sh start

OrientDB is now running successfully!!

### Stop the Server
If you are running `./server.sh`, you will have to force quit by pressing `ctrl+c`. If you are running `./orientdb.sh`, you can run:

    > ./orientdb.sh stop


### Application Servers 
To learn more about how to install OrientDB on specific environment please follow the guide below:
- [Install on JBoss AS](http://team.ops4j.org/wiki/display/ORIENT/Installation+on+JBoss+AS)
- [Install on GlassFish](http://team.ops4j.org/wiki/display/ORIENT/Installation+on+GlassFish)

### Other resources
- [Install on Ubuntu 12.04 VPS](https://www.digitalocean.com/community/articles/how-to-install-and-use-orientdb-on-an-ubuntu-12-04-vps)


[Previous (Document and graph model)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Document-and-graph-model)   -   [Next (Run the server)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-server)