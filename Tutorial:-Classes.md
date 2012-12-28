Previous : [[Tutorial: Run the console]] - Next: [[Tutorial: Clusters]]

As with the relational DBMS, in OrientDB we have the concept of [records](Concepts#record) as an element of storage: there are different types of [records](Concepts#record), but over the next examples we always use the [document](Concepts#document). A [document](Concepts#document) is composed of attributes and can belong to one [class](Concepts#class). From now on we will refer to the attributes also with the term of fields and properties.

The concept of [class](Concepts#class) is well known to those who program using object-oriented languages ​​and also in OrientDB is a type of data modeled according to certain rules. To list all the configured classes, type the "classes" command in the console:

    orientdb> classes
    
    CLASSES:
    ----------------------------------------------+---------------------+-----------+
     NAME                                         | CLUSTERS            | RECORDS   |
    ----------------------------------------------+---------------------+-----------+
     AbstractPerson                               | -1                  |         0 |
     Account                                      | 11                  |      1126 |
     Actor                                        | 91                  |         3 |
     Address                                      | 19                  |       166 |
     Animal                                       | 17                  |         0 |
     ....                                         | ....                |      .... |
     Whiz                                         | 14                  |      1001 |
    ----------------------------------------------+---------------------+-----------+
     TOTAL                                                                    22775 |
    --------------------------------------------------------------------------------+

Previous : [[Tutorial: Run the console]] - Next: [[Tutorial: Clusters]]
