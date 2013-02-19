[Previous (Introduction to the NoSQL world)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Introduction-to-the-NoSQL-world) - [Next (Run the server)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-server)

After explaining the [meaning of NoSQL](Tutorial: Introduction to the NoSQL world) and motivations that have pushed developers and software companies to invest in these new products, we look forward to OrientDB: an open source project, released under the [Apache 2 license](http://www.apache.org/licenses/LICENSE-2.0.html), to ensure full freedom use, including commercial.

# Install #
The only requirement for using this product is the installation of [Java 1.6 or higher](http://www.java.com/en/download/), regardless of operating system. 

OrientDB comes in 2 different distributions:
- **Classic Edition**, containing the Standalone (Embedded) and the Client/Server libraries
- **Graph Edition**, as above but with the [TinkerPop](http://www.tinkerpop.com) technologies bundled to work with [Blueprints](https://github.com/tinkerpop/blueprints/wiki) and [Gremlin](https://github.com/tinkerpop/gremlin/wiki) language.

This tutorial works with both the editions, so just pick one.

## Download binaries ##
The fastest way is to download binaries from the official Web Site <orientdb.org>. The distribution is a compressed file to unpack in a local directory. The distribution is independent of the platform and the same compressed .GZ file can be used on Windows, Mac OS X, Linux, Solaris, etc.

## Compile your own ##
Alternatively to the binaries you can clone the project from [GitHub](https://github.com/nuvolabase/orientdb) and compile it. For this task you have to install the [Apache Ant tool](http://ant.apache.org/bindownload.cgi). These are the steps:

    > git clone git://github.com/nuvolabase/orientdb.git
    > cd orientdb
    > ant clean install

And wait for the compilation. Binaries will be placed under ../releases directory.

## Change permissions ##
The Mac OS X, Linux and UNIX OS in general have to change the permissions to execute scripts. All the scripts are in the "bin" directory. Type the following command:

    > chmod u+x bin/*.sh

[Previous (Introduction to the NoSQL world)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Introduction-to-the-NoSQL-world) - [Next (Run the server)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-server)