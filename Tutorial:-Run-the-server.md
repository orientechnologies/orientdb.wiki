[Previous (Installation)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Installation) - [Next (Run the console)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-console)

Once the binary distribution of OrientDB is downloaded and unpacked we can the server by executing the **server.sh** (or **server.bat** on Windows) which is located in "bin" directory:

    > cd bin
    > ./server.sh

This is the output of the which you should be able to see after executing previous script:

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
    
    2012-12-28 01:25:46:319 INFO Loading configuration from: config/orientdb-server-config.xml... [OServerConfigurationLoaderXml]
    2012-12-28 01:25:46:625 INFO OrientDB Server v1.3.0 (build 43) is starting up... [OServer]
    2012-12-28 01:25:47:142 INFO -> Loaded memory database 'temp' [OServer]
    2012-12-28 01:25:47:289 INFO Listening binary connections on 0.0.0.0:2424 [OServerNetworkListener]
    2012-12-28 01:25:47:290 INFO Listening http connections on 0.0.0.0:2480 [OServerNetworkListener]
    2012-12-28 01:25:47:317 INFO OrientDB Server v1.3.0 is active. [OServer]

These log messages explain what happens when the server starts:

1. The server configuration is loaded from **config/orientdb-server-config.xml** file. To know more about this step look into [[DB server]]
2. By default a "temp" database is always loaded into memory. This is a volatile database which can be used to store temporary data
3. Binary connections are listened on port 2424 for all configured networks (0.0.0.0). If you want to change this configuration edit the **config/orientdb-server-config.xml** file and change port/ip settings
4. HTTP connections are listened on port 2480 for all configured networks (0.0.0.0). If you want to change this configuration edit the **config/orientdb-server-config.xml** file and change port/ip settings

OrientDB server listens, by default, on 2 different ports that are dedicated to binary and HTTP connections respectively:
- **binary** port is used by the console and clients/drivers which support the [network binary protocol](Network-Binary-Protocol)
- **HTTP** port is used by [OrientDB Studio web tool](OrientDB_Studio) and clients/drivers which support the [HTTP/REST protocol](OrientDB_REST) or tools like [CURL](http://en.wikipedia.org/wiki/CURL)

[Previous (Installation)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Installation) - [Next (Run the console)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-console)