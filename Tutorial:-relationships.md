Previous : [[Tutorial: SQL Select]] - Next: [[Tutorial: Coming soon]]

The most important feature of a Graph Database is the management of Relationships. Many users comes to OrientDB from [MongoDB](http://www.mongodb.org) or other Document databases because the lack of an efficient support for relationships.

# Relational Model #
If you believed that the Relational DBMS was the best way to manage "Relations" you could change idea after have read this page.

Since everybody knows the Relational model (30+ years of dominance cover the developers of all the ages) let's look at how it manages relationships. We're going to use the relationships between Customer and Address tables.

## 1 to 1 relationship ##
The RDBMS stores in the Customer table the value of the target record to connect of Address table. This is a foreign key that points to the primary key of Address table: 

![RDBMS 1-to-1](http://www.orientdb.org/images/rdbms-1to1.jpg)

To retrieve the address connected to the customer "Luca" the query in a RDBMS would be:

    SELECT B.location FROM Customer A, Address B WHERE A.name = 'Luca' WHERE A.address = B.id

This is a **JOIN**! The JOIN is executed at run-time every time you retrieve a relationship.

## 1 to Many relationship ##

Since the RDBMS has no the concept of collection, you cannot put multiple foreign keys in the Customer table. So the way to manage a 1 to Many relationship is by moving the foreign key to the Address table. 

![RDBMS 1-to-N](http://www.orientdb.org/images/rdbms-1toN.jpg)

To extract all the addresses of Customer 'Luca' the query in a RDBMS would be:

    SELECT B.location FROM Customer A, Address B WHERE A.name = 'Luca' WHERE B.customer = A.id

## Many to Many relationship ##
![RDBMS Many-to-Many](http://www.orientdb.org/images/rdbms-NtoM.jpg)

## What's the problem? ##
![RDBMS JOIN](http://www.orientdb.org/images/rdbms-join.jpg)

## Use indexes ##
![RDBMS Indexes](http://www.orientdb.org/images/index-lookup.jpg)


Previous : [[Tutorial: SQL Select ]] - Next: [[Tutorial: Coming soon]]