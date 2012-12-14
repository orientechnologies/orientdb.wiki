# Installation guide for the Key/Value Server

# Key/Value Server Installation

[[Orient Key/Value Server|Key-Value-Server]] runs on top of every Operative Systems that supports the Java technology such as:
- Any Linux distribution
- Apple MacOSX
- Microsoft Windows 95, 98, NT, XP, Vista, Seven
- Sun Solaris
- HP-UX
- IBM Aix

[[Orient Key/Value Server|Key-Value-Server]] is distributed as ZIP file. You can obtain the latest version in the [Download Page](http://code.google.com/p/orient/downloads/list?can=2&q=kv+latest). To install it just extract the ZIP archive in a folder on your PC.

## Distribution

The [[Orient Key/Value Server|Key-Value-Server]] distribution is composed of the following folders:
<table><tbody>
  <tr><th>Folder</th><th>Description</th></tr>
  <tr><td> benchmarks </td><td> All you need to run some benchmarks </td></tr>
  <tr><td> bin </td><td> Scripts to execute Orient commands such as the server and the console </td></tr>
  <tr><td> config </td><td> Where resides the configuration files </td></tr>
  <tr><td> databases </td><td> Default place where to store databases </td></tr>
  <tr><td> lib </td><td> Java libraries </td></tr>
  <tr><td> www </td><td> Web site used with static pages and the web console </td></tr>
</tbody></table>

## Running

If you're using a Unix like Operative System execute always the script called `<command>.sh`, otherwise `<command>.bat` if you're using a Microsoft Windows operative system.

## Run the server

Now you've installed [[Orient Key/Value Server|Key-Value-Server]] in your system try to launch the single-node version by executing the script <code>bin/orient-kv.sh</code> (or <code>orient-kv.bat</code> in MS Windows systems). The output should be something like that:

```java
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
            ,,.     `,  K E Y - V A L U E   S E R V E R
          ``        `.
                    ``
                    `
    2010-04-19 08:13:17:499 CONF [OServerNetworkListener] Orient Database Server v0.9.8 is listening connections on 127.0.0.1:8020
```

This output confirm that the [[Orient Key/Value Server|Key-Value-Server]] is started correctly and is listening for connection at **localhost** address, port **8020**. To change this setting goto [[Configuration|Key-Value-Server#configuration]].

Now point your web browser to this address: <code>**http://localhost:8020**</code> and the welcome page should appears:

[[http://www.orientechnologies.com/images/orientkv-screenshoot-mid.png]]

Now insert some key and value in the POST form, click on SUBMIT and check that no errors are returned.

Now try to put the same key in the GET form and check if the result is the same entered. The welcome page works on the **petshop** database loaded by default. To remove it just remove the entry in the [[configuration file|Key-Value-Server#storages]].
