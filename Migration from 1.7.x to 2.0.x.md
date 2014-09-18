# Migration from 1.7.x to 2.0

Databases created with release 1.7.x are compatible with 2.0, so you don't have to export/import the database like in the previous releases. However, to use the new binary protocol you have to export and reimport the database into a new one. This will boost up your database performance of about +20% against old database.

To export and reimport your database follow these steps:

1) Stop any OrientDB server running

2) Open a new shell (Linux/Mac) or a Command Prompt (Windows)

2) Export the database using the console. Move into the directory where you've installed OrientDB 2.0 and execute the following commands:

    > cd bin
    > ./console.sh (or bin/console.bat under Windows)
    orientdb> connect database plocal:/temp/mydb admin admin
    orientdb> export database /temp/mydb.json.gzip
    orientdb> disconnect
    orientdb> create database plocal:/temp/newdb
    orientdb> import database /temp/mydb.json.gzip

Now your new database is: /temp/newdb.
