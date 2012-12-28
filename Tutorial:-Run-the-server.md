Previous: [[Tutorial: Installation]]   -   Next: [[Tutorial: Run the console]]

After explaining the [meaning of NoSQL](Introduction-to-NoSQL) and motivations that have pushed developers and software companies to invest in these new products, we look forward to OrientDB: an open source project, released under the [Apache 2 license](http://www.apache.org/licenses/LICENSE-2.0.html), to ensure full freedom use, including commercial.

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

At this point let's start the server by execution the **server.sh** (or **server.bat** on Windows) under the bin directory:

    > cd bin
    > ./server.sh

This is the output of the OrientDB Server's console:

               .                                              
              .`        `                                     
              ,      `:.                                      
             `,`    ,:`                                       
             .,.   :,,                                        
             .,,  ,,,                                         
        .    .,.:::::  ````                                   
        ,`   .::,,,,::.,,,,,,`;;                      .:      
        `,.  ::,,,,,,,:.,,.`  `                       .:      
         ,,:,:,,,,,,,,::.   `        `         ``     .:      
          ,,:.,,,,,,,,,: `::, ,,   ::,::`   : :,::`  ::::     
           ,:,,,,,,,,,,::,:   ,,  :.    :   ::    :   .:      
            :,,,,,,,,,,:,::   ,,  :      :  :     :   .:      
      `     :,,,,,,,,,,:,::,  ,, .::::::::  :     :   .:      
      `,...,,:,,,,,,,,,: .:,. ,, ,,         :     :   .:      
        .,,,,::,,,,,,,:  `: , ,,  :     `   :     :   .:      
          ...,::,,,,::.. `:  .,,  :,    :   :     :   .:      
               ,::::,,,. `:   ,,   :::::    :     :   .:      
               ,,:` `,,.                                      
              ,,,    .,`                                      
             ,,.     `,                      S E R V E R        
           ``        `.                                       
                     ``                                       
                     `                                        
    
    2012-12-28 01:25:46:297 INFO Profiler is recording metrics with configuration: 0,0,0 [OJVMProfiler]
    2012-12-28 01:25:46:319 INFO Loading configuration from: /Users/luca/work/dev/nuvolabase/releases/orientdb-1.4.0-    SNAPSHOT/config/orientdb-server-config.xml... [OServerConfigurationLoaderXml]
    2012-12-28 01:25:46:625 INFO OrientDB Server v1.4.0-SNAPSHOT (build 43) is starting up... [OServer]
    2012-12-28 01:25:47:142 INFO -> Loaded memory database 'temp' [OServer]
    2012-12-28 01:25:47:289 INFO Listening binary connections on 0.0.0.0:2424 [OServerNetworkListener]
    2012-12-28 01:25:47:290 INFO Listening http connections on 0.0.0.0:2480 [OServerNetworkListener]
    2012-12-28 01:25:47:314 INFO Mail plugin installed and active. Loaded 1 profile(s): [default] [OMailPlugin]
    2012-12-28 01:25:47:317 INFO OrientDB Server v1.4.0-SNAPSHOT is active. [OServer]

Previous: [[Tutorial: Installation]]   -    Next: [[Tutorial: Run the console]]