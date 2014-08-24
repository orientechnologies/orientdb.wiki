# Relationships

The most important feature of a **graph** database is the management of **relationships**. Many users come to OrientDB from [MongoDB](http://www.mongodb.org) or other document databases because they lack efficient support for relationships.

## Relational Model
The relational model (and RDBMS - relational database management systems) has long been thought to be the best way to handle relationships. This page suggests a fresh approach to this topic.

Although most database developers will be familiar with the relational model (given its 30+ years dominance spreading over generations of developers), let's review how relationships are managed. As an example, we will use the relationships between the Customer and Address tables.

### 1-to-1 relationship
RDBMSs store in the Customer table the value of the target record in the "address" column. This is a **foreign key** that points to the **primary key** of the Address table:

![RDBMS 1-to-1](http://www.orientdb.org/images/rdbms-1to1.jpg)

To retrieve the address pointed to by customer "Luca", the query in RDBMS would be:
```sql
SELECT B.location FROM Customer A, Address B WHERE A.name = 'Luca' AND A.address = B.id
```
This is a **JOIN**! A JOIN is executed at run-time every time you retrieve a relationship.

### 1-to-Many relationship

Since RDBMS have no concept of collections, the Customer table cannot have multiple foreign keys. The way to manage a 1-to-Many relationship is by moving the foreign key to the Address table.

![RDBMS 1-to-N](http://www.orientdb.org/images/rdbms-1toN.jpg)

To extract all addresses of Customer 'Luca', the query in RDBMS reads:
```sql
SELECT B.location FROM Customer A, Address B WHERE A.name = 'Luca' AND B.customer = A.id
```

### Many-to-Many relationship

The most complex case is the Many-to-Many relationship. To handle this type of association, RDBMSs need a separate, intermediary table that matches both Customer and Addresses in all required combinations. This results in a **double JOIN** per record at runtime;

![RDBMS Many-to-Many](http://www.orientdb.org/images/rdbms-NtoM.jpg)

To extract all addresses of Customer 'Luca's the query in RDBMS becomes:
```sql
SELECT B.location FROM Customer A, Address B, CustomerAddress C WHERE A.name = 'Luca' AND B.id = A.id AND B.address = C.id
```

### The problem with JOINS
With document and relational DBMS, the more data you have, the slower the database will be. Joins have a heavy runtime cost. Instead, OrientDB handles relationships as physical links to the records, assigned only once, when the edge is created O(1). Compare this to an RDBMS that “computes“ the relationship every single time you query a database O(LogN). With OrientDB, traversing speed is not affected by the database size. It is always constant, whether for one record or 100 billion records. This is critical in the age of Big Data.

Looking for an ID at runtime, every time you execute a query and foreach record it could be very very expensive! The first optimization is using indexes. Indexes speed up searches, but they slow down `INSERT`, `UPDATE` and `DELETE` operations.  Furthermore, they occupy substantial space on disk and in memory. And are we sure the lookup into an index is so fast? Let's try to understand how indexes work.

### Do indexes solve the problem with JOIN?
We have plenty of Indexing algorithms, but most of the DBMSs (Relational and NoSQL) use the [B+Tree](http://en.wikipedia.org/wiki/B%2B_tree). However, all balanced trees work in similar ways. This is how it would work when you're looking for "Luca": after only 5 hops the record has been found.

![RDBMS Indexes](http://www.orientdb.org/images/index-lookup.jpg)

But what if there were millions or billions of records? There would be many, many more hops. And this operation is executed at every JOIN per record! Think joining 4 tables with thousands of records: the number of JOINS could be in the millions!

## Relations in OrientDB
OrientDB doesn't use JOINs but rather uses LINKs. A LINK is a relationship managed by storing the target [RID](Tutorial:-Record-ID.md) into the source record. It's like storing a pointer between 2 objects in memory. When you have Invoice -> Customer, then you have a pointer to Customer inside Invoice as attribute. It's exactly the same. In this way it's like your database was in memory, a memory of several exabytes.

What about 1-to-N relationships? Well, it's handled as a collection of [RIDs](Tutorial:-Record-ID.md), like you would manage with objects in memory. OrientDB supports different kinds of relationships:
- **LINK**, to point to one record only
- **LINKSET**, to point to several records. Like Java Sets, the same RID cannot be contained more than once. Furthermore, pointers have no order
- **LINKLIST**, to point to several records. Like Java Lists, they are ordered and can contain duplicates
- **LINKMAP**, to point to several records with a key stored in the source record. The Map values are the RIDs. Works like the Java `Map<?,Record>`.
