[Previous (Clusters)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Clusters) - [Next (SQL Select)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-SQL-select)

Each record in OrientDB has its own self-assigned unique ID within the database, called [[Record ID|Concepts#wiki-RecordID]] or RID. It is composed of two parts:

    #<cluster-id>:<cluster-position>

- **cluster-id** is the id of the cluster. Each database can have a maximum of 32,767 clusters (2^15)
- **cluster-position** is the position of the record inside the cluster. Each cluster can handle up to 9,223,372,035,000,000,000 (2^63) records.

So the maximum size of a database is 2^78 records = 302,231,454,903,657,000,000,000 records. We have never tested such numbers because of the lack of hw resources, but we know for sure that there are OrientDB users that have databases with Billions of records.

A RID ([[Record ID|Concepts#wiki-RecordID]]) is the physical position of the record inside the database. This means that loading a record by its RID is blazingly fast, with response times close to be constant O(1) even if the database grows. This is huge in the BigData age!

To load a record directly via the console, use the [`load record`](Console-Command-Load-Record) command. Below, we load the record #12:4 of the "demo" database.

    orientdb> load record #12:4
    --------------------------------------------------
    ODocument - Class: Company   id: #12:4   v.8
    --------------------------------------------------
               addresses : [NOT LOADED: #19:159]
                  salary : 0.0                 
               employees : 100004              
                      id : 4                   
                    name : Microsoft4          
             initialized : false               
                 salary2 : 0.0                 
              checkpoint : true                
                 created : Sat Dec 29 23:13:49 CET 2012

The [`load record`](Console-Command-Load-Record) command returns some useful information about this record:
- It's a *document*. OrientDB supports different types of records, but this tutorials covers documents only
- The *class* is "Company"
- The current *version* is 8. OrientDB has a [MVCC system](Transactions#Optimistic-Transaction), but for now forget about it. Just know that every time you update a record, its version is incremented by 1
- We have different field types: "salary" and "salary2" are floats, "employees" and "id" are integers, "name" is a string, "initialized" and "checkpoint" are booleans, and "created" is a date-time
- The field "addresses" has been NOT LOADED and it's a LINK to another record #19:159. This is a [[relationship|Concepts#wiki-Relationships]] (explained later)!

[Previous (Clusters)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Clusters) - [Next (SQL Select)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-SQL-select)