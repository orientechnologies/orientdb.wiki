[Previous (Classes)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Classes) - [Next (Record ID)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Record-ID)

We talked about classes, which is a logical concept in OrientDB. Another important concept in OrientDB is clusters. Records (or documents/vertices) are stored in [clusters](Concepts#cluster).

###What is a cluster?

A [cluster](Concepts#cluster) is a place where a group of records are stored. Perhaps the best equivalent in the relational world would be a *Table*, but a cluster can store heterogeneous records (i.e., records of different type/structure). For example, we may decide to store all Customers and Providers together in the same cluster. We may also use multiple clusters for the same type. For example, we may decide to store "new Orders received today" in a separate cluster from the other Orders. 

By default, OrientDB will use one cluster per class. All the records of a class go in the same cluster which has the same name as the class.

Understanding the concepts of class and clusters allows you to take advantage of the power of clusters while you're designing your new database.

Even though the default strategy is that each class maps to one cluster, a class can rely on multiple clusters. This is because you can spawn records physically in multiple places. For example:

![Class-Custer](http://www.orientdb.org/images/class-clusters.png)

The class "Customer" relies on 2 clusters:
- *USA_customers*, containing all USA customers. This is the default one (notice the red star *)
- *China_customers*, containing all Chinese customers

The default cluster, in this case USA_customers, is used by default when the generic class "Customer" is used. Example:

![Class-Custer](http://www.orientdb.org/images/class-newrecord.png)

When querying the "Customer" class, all the involved clusters are scanned:

![Class-Custer](http://www.orientdb.org/images/class-query.png)

But if you know the location of a customer you're looking for, you can query *directly* the target cluster and avoid having to scan all the others:

![Class-Custer](http://www.orientdb.org/images/class-query-cluster.png)

The pros of using different physical places to store records are:
- faster queries against clusters because only a sub-set of all the class's clusters must be searched
- good partitioning allows you to reduce/remove the usage of indexes
- parallel queries if on multiple disks

There are three types of clusters:
- **Physical cluster** (or **local**), which is persistent because it writes directly to the file system. 
- **Memory Cluster** where everything is volatile, and therefore will be lost to the termination of the process, or the server if the database is remote

For most cases, the physical clusters are preferred because the database must be persistent. The good news is that by default OrientDB creates physical clusters, so for now don't worry too much about it.

To view all clusters, from the console run the [`clusters`](Console-Command-Clusters) command:

    orientdb> clusters

    CLUSTERS:
    ----------------------------------------------+------+---------------------+-----------+
     NAME                                         |  ID  | TYPE                | RECORDS   |
    ----------------------------------------------+------+---------------------+-----------+
     account                                      |    11| PHYSICAL            |      1107 |
     actor                                        |    91| PHYSICAL            |         3 |
     address                                      |    19| PHYSICAL            |       166 |
     animal                                       |    17| PHYSICAL            |         0 |
     animalrace                                   |    16| PHYSICAL            |         2 |
     ....                                         |  ....| ....                |      .... |
    ----------------------------------------------+------+---------------------+-----------+
     TOTAL                                                                           23481 |
    ---------------------------------------------------------------------------------------+

Since by default each class has own cluster, we can query the database's users by class or by cluster:

    orientdb> browse cluster OUser

    ---+---------+--------------------+--------------------+--------------------+--------------------
      #| RID     |name                |password            |status              |roles               
    ---+---------+--------------------+--------------------+--------------------+--------------------
      0|     #5:0|admin               |{SHA-256}8C6976E5B5410415BDE908BD4DEE15DFB167A9C873FC4BB8A81F6F2AB448A918|ACTIVE              |[1]                 
      1|     #5:1|reader              |{SHA-256}3D0941964AA3EBDCB00CCEF58B1BB399F9F898465E9886D5AEC7F31090A0FB30|ACTIVE              |[1]                 
      2|     #5:2|writer              |{SHA-256}B93006774CBDD4B299389A03AC3D88C3A76B460D538795BC12718011A909FBA5|ACTIVE              |[1]                 
    ---+---------+--------------------+--------------------+--------------------+--------------------

The result is identical to `browse class ouser` executed before.

[Previous (Classes)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Classes) - [Next (Record ID)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Record-ID)