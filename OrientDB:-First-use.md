After explaining the [meaning of NoSQL](Introduction-to-NoSQL) and motivations that have pushed developers and software companies to invest in these new products, we look forward to OrientDB: an open source project, released under the [Apache 2 license](http://www.apache.org/licenses/LICENSE-2.0.html), to ensure full freedom use, including commercial.

# Install #
The only requirement for using this product is the installation of [Java 1.6 or higher](http://www.java.com/en/download/), regardless of operating system. 

## Download binaries ##
The fastest way is to download binaries from the official Web Site <orientdb.org>. The distribution is a compressed file to unpack in a local directory.

## Compile your own ##
Alternatively to the binaries you can clone the project from [GitHub](https://github.com/nuvolabase/orientdb) and compile it. For this task you have to install the [Apache Ant tool](http://ant.apache.org/bindownload.cgi). These are the steps:

> git clone git://github.com/nuvolabase/orientdb.git
> cd orientdb
> ant clean install

Ant wait for the compilation.

 At the end of the build you will get a distribution identical to that in binary format. The distribution is independent of the platform and the same ZIP file can be used on Windows, Mac OS X, Linux, Solaris, etc.

To install OrientDB need to unzip the ZIP file distribution to a directory on your PC. The Mac OS X, Linux and UNIX in general will have to change the permissions to execute scripts. Sh in the bin directory with the command:
> chmod u+x bin/*.sh
As we can see OrientDB is very lightweight: about 1 MB of executable and about 2 MB for the entire distribution net of the database "demo" that we find the default. There are no dependencies on third-party products or libraries, all you need is Java. At this point I start the server, throwing server.sh (server.bat on Windows), the following screen appears: