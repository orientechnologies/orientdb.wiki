[[Previous (Relationships)|Tutorial:-Relationships]]     -      [[Next - (Setup a distributed database)|Tutorial:-Setup-a-distributed-database]]


We already met the [[Graph Model|Tutorial:-Document-and-graph-model#graph-model]] a few pages ago. Now we've all the basic knowledge needed to work with OrientDB as a GraphDB! This requires the graph edition of OrientDB. Connect to the `GratefulDeadConcerts` database for experimentation that contains the concerts made by "[Grateful Dead](http://en.wikipedia.org/wiki/Grateful_Dead)" band.

### Create Vertexes and Edges

OrientDB comes with a generic Vertex persistent class called "V" (OGraphVertex in the previous releases) and "E" (OGraphEdge in the past) for Edge. You can create a new Vertex with:

    orientdb> insert into V set name = 'Jay'
    create record with RID #9:0

In effects the GraphDB model works on top of the underlying Document model, so all the stuff learned until now (Records, Relationships, etc.) remains valid. But in order to simplify the management of the graph we've created special commands, so don't use anymore the SQL Insert command to create a new vertex but use the ad-hoc "create vertex" command:

    orientdb> create vertex V set name = 'Jay'  
    create vertex with RID #9:1

By using graph commands OrientDB takes care to maintain the graph always consistent. All the Graph commands are:
- [[create vertex|SQL-Create-Vertex]]
- [[update vertex|SQL-Update-Vertex]]
- [[delete vertex|SQL-Delete-Vertex]]
- [[create edge|SQL-Create-Edge]]
- [[update edge|SQL-Update-Edge]]
- [[delete edge|SQL-Delete-Edge]]

### Create custom Vertices and Edges classes

Even though you can work with Vertices and Edges OrientDB provides the possibility to extends **V** and **E** classes. The pros of this approach are:
- better understanding about meaning of entities
- optional constraints at class level
- performance: better partitioning of entities
- object oriented inheritance among graph elements

So starting from now we will avoid using plain **V** and **E** but rather we will always create custom classes. Example of a graph to model a social network based on restaurants:

    orientdb> create class Person extends V
    orientdb> create class Restaurant extends V

Now that the schema has been created let's populate the graph with some vertices:

    orientdb> create vertex Person set name = 'Luca'
    create record with RID #11:0

    orientdb> create vertex Person set name = 'Bill'
    create record with RID #11:1

    orientdb> create vertex Person set name = 'Jay'
    create record with RID #11:2

    orientdb> create vertex Restaurant set name = 'Dante', type = 'Pizza'
    create record with RID #12:0

    orientdb> create vertex Restaurant set name = 'Charlie', type = 'French'
    create record with RID #12:1

Before to connect them using edges let's go create a new Edge type:

    orientdb> create class Eat extends E

This will represent the relationship from Person to Restaurant. The orientation is important when you create an edge because it gives the meaning of the relationship. If we want to model the edge at the opposite orientation, from Restaurant to Person, we would call the Edge class as "Attendeed" or something like that.

Now let's create a connection between "Luca" person and "Dante" restaurant:

    orientdb> create edge Eat from (select from Person where name = 'Luca') to (select from Restaurant where name = 'Dante')

If you know the [[RID|Concepts#recordid]] of vertices you can connect them with a shorter and faster command. Below we will connect "Bill" with the same "Dante" Restaurant and 'Jay' to 'Charlie' Restaurant:

    orientdb> create edge Eat from #11:1 to #12:0
    orientdb> create edge Eat from #11:2 to #12:1

Now that our small graph has been created let's play with queries. To cross edges we can use special graph functions like:
- out(), to retrieve the adjacent outgoing vertices
- in(), to retrieve the adjacent incoming vertices
- both(), to retrieve the adjacent incoming and outgoing vertices

To know all the people who eat in Dante restaurant (RID = #12:0) we can get Dante's record and then cross back traversing the incoming edges to discover the Person records connected:

    orientdb> select in() from Restaurant where name = 'Dante'

    +-------+----------------+
    | @RID  | in             |
    +-------+----------------+
    | #-2:1 | [#11:0, #11:1] |
    +-------+----------------+

Those are the RIDs of the Person instances connected. In these cases the **expand()** special function becomes very useful to transform the collection of vertices in the resultset by expanding it:

    orientdb> select expand( in() ) from Restaurant where name = 'Dante'

    +-------+-------------+-------------+---------+---------+
    | @RID  | @CLASS      | Name        | out_    | in_     |
    +-------+-------------+-------------+---------+---------+
    | #11:0 | Person      | Luca        | #12:0   |         |
    | #11:1 | Person      | Bill        | #12:0   |         |
    +-------+-------------+-------------+---------+---------+

Much better! Now let's create the new relationship "Friend" to connect people:

    orientdb> create class Friend extends E

And connect "Luca" with "Jay":

    orientdb> create edge Friend from #11:0 to #11:2

"Friend" relationship is one of these edge types where the orientation is not important: if "Luca" is a friend of "Jay" the opposite is usually true, so the orientation looses importance. To discover the Luca's friends we should use the **both()** function:

    orientdb> select expand( both('Friend') ) from Person where name = 'Luca'

    +-------+-------------+-------------+---------+---------+
    | @RID  | @CLASS      | Name        | out_    | in_     |
    +-------+-------------+-------------+---------+---------+
    | #11:2 | Person      | Jay        | #12:1   | #11:0   |
    +-------+-------------+-------------+---------+---------+

In this case I've passed the Edge's class "Friend" as argument of the **both()** function to cross only the relationships of kind "Friend" (so skip the "Eat" this time). Note also in the result set the relationship with "Luca" (RID = #11:0) is in the "in_" field.

Now let's make things more complicated. Get all the restaurants where Luca's friends go.

    orientdb> select expand( both('Friend').out('Eat') ) from Person where name = 'Luca'

    +-------+-------------+-------------+-------------+---------+---------+
    | @RID  | @CLASS      | Name        | Type        | out_    | in_     |
    +-------+-------------+-------------+-------------+---------+---------+
    | #12:1 | Restaurant  | Charlie     | French      |         | #11:2   |
    +-------+-------------+-------------+-------------+---------+---------+

Cool, isn't?

[[Previous (Relationships)|Tutorial:-Relationships]]     -      [[Next - (Setup a distributed database)|Tutorial:-Setup-a-distributed-database]]