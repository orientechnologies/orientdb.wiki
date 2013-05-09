[Previous (Document and graph model)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Document-and-graph-model) - [Next (Run the server)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-server)

OrientDB is an open source project with [Apache 2 license](http://www.apache.org/licenses/LICENSE-2.0.html) that allows free usage even for commercial purpose and runs on every operating system which has an implementation of Java Virtual Machine (JVM), for example:

 - All Linux distributions, including ARM (Raspberry Pi, etc.)
 - Mac OS X
 - Microsoft Windows from 95/NT onward
 - Solaris
 - HP-UX
 - IBM AIX

Therefore the only requirement for using OrientDB is to have installed [Java 1.6 or higher](http://www.java.com/en/download/). 

### OrientDB distributions

OrientDB comes in 2 different distributions:
- **Standard Edition** - containing the standalone (embedded) and the client/server libraries
- **Graph Edition** - standard edition + bundled [TinkerPop](http://www.tinkerpop.com) technologies to work with [Blueprints](https://github.com/tinkerpop/blueprints/wiki) and [Gremlin](https://github.com/tinkerpop/gremlin/wiki) language

Starting since release 1.4.x we always suggest to use the *Graph Edition* because supports a richer model with no penalty on performances (Before 1.4 the Document model was lighter).

### Download binaries
The easiest and fastest way to start using OrientDB is to download binaries from the official web site [orientdb.org](http://www.orientdb.org/download.htm). Both distributions are platform independent and comes in a compressed file which can be unpacked and used on your target system such as Windows, Mac OS X, Linux, Solaris, etc.

### Compile your own
Alternatively you can clone the project from [GitHub](https://github.com/nuvolabase/orientdb) and compile it if you want to use the most latest functionality. For this task you have to install the [Apache Ant tool](http://ant.apache.org/bindownload.cgi) and follow these steps:

    > git clone git://github.com/nuvolabase/orientdb.git
    > cd orientdb
    > ant clean install

After the compilation binaries will be placed under ../releases directory.

### Change permissions
The Mac OS X, Linux and UNIX base operation systems in general have to change the permissions to execute scripts. Following command will apply the necessary permissions for these scripts in "bin" directory of OrientDB distribution:

    > chmod u+x bin/*.sh

### Application Servers 
To know installation on specific environment please follow the guide below:
- [Install on JBoss AS](http://team.ops4j.org/wiki/display/ORIENT/Installation+on+JBoss+AS)
- [Install on GlassFish](http://team.ops4j.org/wiki/display/ORIENT/Installation+on+GlassFish)

[Previous (Document and graph model)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Document-and-graph-model) - [Next (Run the server)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-server)