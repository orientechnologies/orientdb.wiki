[Previous (Relationships)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Relationships)     -      [[Next (Coming Soon)]]

We already met the [[Graph Model|Tutorial:-Document-and-graph-model#graph-model]] few pages ago. Now we've all the basic knowledge with work with OrientDB like a GraphDB!

### Create custom Vertex and Edge classes

OrientDB comes with a generic Vertex persistent class called "V" (OGraphVertex in the previous releases) and "E" (OGraphEdge in the past) for Edge. You can create a new Vertex with:

    insert into V set name = 'Jay'

In effects the GraphDB model works on top of the underlying Document model, so all the stuff learned until now (Records, Relationships, etc.) remains valid. But in order to simplify the management of the graph we've created special commands, so don't use anymore the SQL Insert command to create a new vertex but use the ad-hoc "create vertex" command:

    create vertex V set name = 'Jay'  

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

    create class Person extends V
    create class Restaurant extends V

Now that the schema has been created let's populate the graph with some vertices:

    create vertex Person set name = 'Luca'
    create vertex Person set name = 'Jay'
    create vertex Person set name = 'Bill'
    create vertex Restaurant set name = 'Dante'

Before to connect them using edges let's go create a new Edge type:

    create class Eat extends E

This will represents the relationship from Person to Restaurant. The orientation is important when you create an edge because it gives the meaning of the relationship. If we want to model the edge at the opposite orientation, from Restaurant to Person, we would call the Edge class as "Attendeed" or something like that.



[Previous (Relationships)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Relationships)     -      [[Next (Coming Soon)]]