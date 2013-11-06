[Previous (Document and graph model)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Document-and-graph-model) - [Next (Run the server)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-server)

OrientDB is available in 2 editions:
- **Community Edition**, the foundation, as open source project released with [Apache 2 license](http://www.apache.org/licenses/LICENSE-2.0.html) that allows free usage even for commercial purpose
- **[Enterprise Edition](http://www.orientechnologies.com/enterprise.htm)**, released with a commercial license, is built on Community Edition providing Enterprise class features like Query Profiling, Server Monitor, Metric Analyzer, Configurable Alerts and much more. To know more look at [Enterprise Edition](http://www.orientechnologies.com/enterprise.htm).

This tutorial refers to the last version of both editions: 1.6.

Both editions run on every operating system which has an implementation of Java Virtual Machine (JVM), for example:

 - All Linux distributions, including ARM (Raspberry Pi, etc.)
 - Mac OS X
 - Microsoft Windows from 95/NT onward
 - Solaris
 - HP-UX
 - IBM AIX

Therefore the only requirement for using OrientDB is to have installed [Java 1.6 or higher](http://www.java.com/en/download/). 

### Download binaries
The easiest and fastest way to start using OrientDB is to download binaries from the official web site [orientdb.org](http://www.orientdb.org/download.htm). Both distributions are platform independent and comes in a compressed file which can be unpacked and used on your target system such as Windows, Mac OS X, Linux, Solaris, etc.

### Compile your own the Community Edition
Alternatively you can clone the Community Edition project from [GitHub](https://github.com/orientechnologies/orientdb) and compile it if you want to use the most latest functionality. For this task you have to install the [Apache Ant tool](http://ant.apache.org/bindownload.cgi) and follow these steps:

    > git clone git://github.com/orientechnologies/orientdb.git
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