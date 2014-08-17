![image](http://www.orientdb.org/images/orientdb_logo_mid.png)

#OrientDB Manual - version 1.7.8

Welcome to **OrientDB** - the First Multi-Model Open Source [NoSQL](http://en.wikipedia.org/wiki/NoSQL) DBMS that brings together the power of graphs and the flexibility of documents into one scalable high-performance Operational database. OrientDB is sponsored by [Orient Technologies](http://www.orientechnologies.com).

**OrientDB** is an Open Source NoSQL DBMS with the features of both Document and Graph DBMSs. Written in Java, it is incredibly fast: it can store up to 150,000 records per second on common hardware. While being a [Document database] (http://en.wikipedia.org/wiki/Document_database), the relationships are managed as in [Graph Databases](http://en.wikipedia.org/wiki/Graph_database) with direct connections among records. You can traverse parts of or entire trees and graphs of records in a few milliseconds. Supports schema-less, schema-full and schema-mixed modes. Has a strong security profiling system based on users and roles and supports [SQL](SQL.md) amongst the query languages. Thanks to the [SQL](SQL.md) layer its query language is straightforward and easy to use for those skilled in the Relational world.

Take a look at some [Presentations] on OrientDB (https://github.com/orientechnologies/orientdb/wiki/Presentations)

## Is OrientDB a Relational DBMS?

No. OrientDB adheres to the [NoSQL](http://en.wikipedia.org/wiki/NoSQL) movement, even though it supports a subset of [SQL] in its query language. In this way, it's easy to start using OrientDB without having to learn a completely new query language. 

## Scalability: the database is the bottleneck of most of applications

The most common reason applications scale up badly is the database. OrientDB scales up very well on a single machine. A single server does the work of about 125 servers running MySQL. The transactional engine can run in distributed systems supporting up to 302,231,454,903,657 d billion (2^78) records for the maximum capacity of19,807,040,628,566,084 Terabytes of data distributed on multiple disks in multiple nodes.

## I can't believe it! Why is it so fast?

OrientDB was designed to be very fast. It inherits the best features and concepts from Object Databases, Graph DBMS and modern [NoSQL](http://en.wikipedia.org/wiki/NoSQL.md) engines.
Download the Benchmark PDF <a href="https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnx0b2t5b3RlY2hzdXp1bXVyYWxhYmVuZ3xneDoyMGRiOGFlM2Y2OGY5Mzhj">XGDBench: A Benchmarking Platform for Graph Stores in Exascale Clouds</a> by <a href="http://www.cs.titech.ac.jp/cs-home-e.html">Tokyo Institute of Technology</a> and <a href="http://www.research.ibm.com/labs/tokyo/">IBM Research</a>.

## How does it compare to the competition?

OrientDB is a Document-Graph DBMS, so you can compare it to other DocumentDB and GraphDB products. 

Document DBMS Comparison
If you already know MongoDB, take a look at [OrientDB vs MongoDB] (http://www.orientechnologies.com/orientdb-vs-mongodb/).

Graph DBMS Comparison
OrientDB is the first and only graph database to appear on Gartner’s Operational DBMS Magic Quadrant.  If you already know Neo4J, take a look at [OrientDB vs Neo4j] (http://www.orientechnologies.com/orientdb-vs-neo4j/).

See also:  [GraphDB comparison](https://github.com/orientechnologies/orientdb/wiki/GraphDB-Comparison) and [DocumentDB comparison](https://github.com/orientechnologies/orientdb/wiki/DocumentDB-Comparison).
Download the Benchmark PDF <a href="https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnx0b2t5b3RlY2hzdXp1bXVyYWxhYmVuZ3xneDoyMGRiOGFlM2Y2OGY5Mzhj">XGDBench: A Benchmarking Platform for Graph Stores in Exascale Clouds</a> by <a href="http://www.cs.titech.ac.jp/cs-home-e.html">Tokyo Institute of Technology</a> and <a href="http://www.research.ibm.com/labs/tokyo/">IBM Research</a>.

## Easy to install and use?

Yes. OrientDB is totally written in [Java](http://en.wikipedia.org/wiki/Java_%28programming_language%29) and can run on any platform without configuration and installation. The Full Server distribution is about 1Mb without the demo database. Do you develop with a language different than Java? No problem, take a look at the [Programming Language Binding](https://github.com/orientechnologies/orientdb/wiki/Programming-Language-Bindings).

## Professional Services

OrientDB is free for any use (Apache 2 license). If you are in production don't miss the [professional support service](http://orientechnologies.com/support.htm). For courses and training look at the [on-line course catalog](http://orientechnologies.com/training.htm).

## OrientDB Community

Start to learn about OrientDB from the [OrientDB Manual](http://orientechnologies.com/docs). For any questions visit the [OrientDB Community Group](http://www.orientdb.org/community-group.htm). Need help? Go to [Online Support](http://chat.stackoverflow.com/rooms/6625/orientdb). Do you want to hear about OrientDB at a conference or meetup? Take a look at [Events](https://github.com/orientechnologies/orientdb/wiki).

[![](http://mac.softpedia.com/base_img/softpedia_free_award_f.gif)](http://mac.softpedia.com/get/Developer-Tools/Orient.shtml)

[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/56a16d9c5e47a25019e0be3a52d8a366-"githalytics.com")](http://githalytics.com/orientechnologies/orientdb)

[![Bitdeli Badge](https://d2weczhvl823v0.cloudfront.net/orientechnologies/orientdb/trend.png)](https://bitdeli.com/free "Bitdeli Badge")

<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-28543690-2', 'orientechnologies.com');
  ga('send', 'pageview');

</script>


## Need Assistance? 

If you have any questions or need assistance with OrientDB, please let us know.  
Check out our [Get in Touch](Get-in-Touch.md) page for different ways of getting in touch with us.

<br>
<br>
<center>_Every effort has been made to ensure the accuracy of this manual. However, Orient Technologies, LTD. makes no warranties with respect to this documentation and disclaims any implied warranties of merchantability and fitness for a particular purpose. The information in this document is subject to change without notice._
</center>