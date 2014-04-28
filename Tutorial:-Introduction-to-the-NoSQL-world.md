[Previous (Quick-Start)](Quick-Start) - [Next (Document and graph model)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Document-and-graph-model)

In the last few years we have witnessed an explosion of several NoSQL solutions and products. The meaning of this word is probably best described by the following: it's not a campaign against the SQL language, but rather a movement to open the minds of developers (and others) to new possibilities beyond the classic relational approach to data persistence.

Alternatives to relational database management systems have existed for a long time, but they have been used primarily by niche markets such as telecommunications, medicine, CAD, etc. Today, the interest in these alternatives is increasing, and not surprisingly, many of the largest web companies like Google, Amazon, Facebook, Foursquare, and Twitter are using NoSQL based solutions.

So what are the reasons which drive many companies to leave the comfort of the well-understood relational world and solve their problems with a different approach? It can be summarized by several key areas: performance, scalability (often extreme), small footprint, productivity and schema flexibility. Most of these areas are also requirements of modern web applications. A few years ago, developers designed systems which could handle hundreds of concurrent users. Today, it is not uncommon to have a potential target of thousands or millions of users connected and served at the same time.

These assumptions have been taken into account on the application front by creating frameworks, introducing standards, or leveraging best practices. However, in the database world, the situation has remained more or less the same for over 30 years. From the 1970s until recently, relational DBMSs have played the leading role. The languages ​​have evolved as well as the methodologies, but the concept of data persistence and DBMS have remained mostly unchanged: tables, records and joins.

## NoSQL categories

NoSQL-based solutions in general provide a powerful, scalable, and flexible way to solve various kinds of situations and use cases which have previously been solved by relational databases. To clarify the NoSQL world, lets examine the most common categories:
- **Key / Value databases**: the model is reduced to a simple hash table which consists of key / value pairs. It is often easily distributed across multiple servers. The most famous products of this group include Redis, Dynamo, and Riak.
- **Column-oriented databases**: data are stored in sections of columns which offers more flexibility and easy aggregation. Facebook's Cassandra, BigTable from Google, and Amazon's SimpleDB are the examples which belongs to this group.
- **Document databases**: the data model consists of document collections where individual documents can have multiple fields, without necessarily defining a schema. The best known and used are MongoDB, CouchDB, and ArangoDB;
- **Graph databases**: the domain model consists of vertices interconnected by edges which creates a rich graph structure. Examples of this group are for example OrientDB, Neo4J, Sones and InfinityGraph.

Each of these categories has its own peculiarities and limitations. There is not a single solutions which is better than all the others, however certain types of databases are better at solving specific problems. This leads to the motto of NoSQL: choose the best tool for your specific case. In the following parts of this tutorial we will look closely at **OrientDB**, an open-source NoSQL product of new generation.

[Previous (Quick-Start)](Quick-Start) - [Next (Document and graph model)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Document-and-graph-model)
