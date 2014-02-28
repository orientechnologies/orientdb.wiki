[Previous (Run the console)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-console) - [Next (Clusters)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Clusters)

We prefer to introduce OrientDB from the basic concepts by analyzing the Document Database API because it is closer to the Relational DBMS concepts. These basic concepts are shared between all of OrientDB's APIs: Document, Object, and Graph.

As with the relational DBMS, in OrientDB we have the concept of [records](Concepts#record) as an element of storage. There are different types of [records](Concepts#record), but over the next examples we always use the [document](Concepts#document) type. A [document](Concepts#document) is composed of attributes and can belong to one [class](Concepts#class). From now on, we will also refer to the attributes with the terms "fields" and "properties".

The concept of [class](Concepts#class) is well known to those who program using object-oriented languages. Classes are also used in OrientDB as a type of data model according to certain rules. To learn more about Classes in general, look at [Wikipedia](http://en.wikipedia.org/wiki/Class_in_object-oriented_programming).

To list all the configured classes, type the [`classes`](Console-Command-Classes) command in the console:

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

To create a new class, use the [`create class`](SQL-Create-Class) command:

    orientdb> create class Student
    
    Class created successfully. Total classes in database now: 92

OrientDB allows us to work in schema-less mode, without defining properties. But properties are mandatory if you define indexes or constraints. To create a new property, use the [`create property`](SQL-Create-Property) command. An example of creating three properties against the `Student` class is shown below:

    orientdb> create property Student.name string
    
    Property created successfully with id=1
    
    orientdb> create property Student.surname string
    
    Property created successfully with id=2
    
    orientdb> create property Student.birthDate date
    
    Property created successfully with id=3

To display the class `Student` use the [`info class`](Console-Command-Info-Class) command:

    orientdb> info class Student
    
    Class................: Student
    Default cluster......: student (id=96)
    Supported cluster ids: [96]
    Properties:
    -------------------------------+-------------+-------------------------------+-----------+----------+----------+-----------+-----------+
     NAME                          | TYPE        | LINKED TYPE/CLASS             | MANDATORY | READONLY | NOT NULL |    MIN    |    MAX    |
    -------------------------------+-------------+-------------------------------+-----------+----------+----------+-----------+-----------+
     birthDate                     | DATE        | null                          | false     | false    | false    |           |           |
     name                          | STRING      | null                          | false     | false    | false    |           |           |
     surname                       | STRING      | null                          | false     | false    | false    |           |           |
    -------------------------------+-------------+-------------------------------+-----------+----------+----------+-----------+-----------+

To add a constraint use the [`alter class`](SQL-Alter-Class) command. For example, let's specify that the `name` field should be at least 3 characters:

    orientdb> alter property Student.name min 3
    
    Property updated successfully

To see all the records in a class use the [`browse class`](Console-Command-Browse-Class) command:

    > browse class OUser

In this case, we are listing all of the users of the database.  This is not particularly secure, and you should probably [further deepen the OrientDB security system](Security), but for now `OUser` is a class like any other. For each query, the console always shows us the number of the records in the result set and the [record's ID](Concepts#RecordID).

    ---+---------+--------------------+--------------------+--------------------+--------------------
      #| RID     |name                |password            |status              |roles               
    ---+---------+--------------------+--------------------+--------------------+--------------------
      0|     #5:0|admin               |{SHA-256}8C6976E5B5410415BDE908BD4DEE15DFB167A9C873FC4BB8A81F6F2AB448A918|ACTIVE              |[1]                 
      1|     #5:1|reader              |{SHA-256}3D0941964AA3EBDCB00CCEF58B1BB399F9F898465E9886D5AEC7F31090A0FB30|ACTIVE              |[1]                 
      2|     #5:2|writer              |{SHA-256}B93006774CBDD4B299389A03AC3D88C3A76B460D538795BC12718011A909FBA5|ACTIVE              |[1]                 
    ---+---------+--------------------+--------------------+--------------------+--------------------

The first column is a number used as an identifier to display the record's detail. To show the first record in detail, it is necessary to use the [`display record`](Console-Command-Display-Record) command with the number of the record, in this case 0:

    orientdb> display record 0
    --------------------------------------------------
    ODocument - Class: OUser   id: #5:0   v.0
    --------------------------------------------------
                    name : admin               
                password : {SHA-256}8C6976E5B5410415BDE908BD4DEE15DFB167A9C873FC4BB8A81F6F2AB448A918
                  status : ACTIVE              
                   roles : [#4:0=#4:0] 
        
@TODO: List of field types with explanations or link to it (e.g. it's not clear after reading this page what is the binary data type)

[Previous (Run the console)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Run-the-console) - [Next (Clusters)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Clusters)