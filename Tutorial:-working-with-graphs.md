[Previous (Relationships)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Relationships)     -      [[Next (Coming Soon)]]

We already met the [[Graph Model|Tutorial:-Document-and-graph-model#graph-model]] few pages ago. Now we've all the basic knowledge with work with OrientDB like a GraphDB!

### Create custom Vertex and Edge classes

OrientDB comes with a generic Vertex persistent class called "V" (OGraphVertex in the previous releases) and "E" (OGraphEdge in the past) for Edge. You can create a new Vertex with:

    insert into V set name = 'Jay'

In effects the GraphDB model works on top of the underlying Document model, so all the stuff learned until now (Records, Relationships, etc.) remains valid. But in order to simplify the management of the graph we've created special commands, so don't use anymore the SQL Insert command to create a new vertex but use the ad-hoc "create vertex" command:

    create vertex V set name = 'Jay'  

By using graph commands OrientDB takes care to maintain the graph always consistent. All the Graph commands are:
- **[[create vertex|SQL-Create-Vertex]]**
- **[[delete vertex|SQL-Delete-Vertex]]**
- **[[create edge|SQL-Create-Edge]]**
- **[[delete edge|SQL-Delete-Edge]]**

 

    create class Person extends V

    create class Restaurant extends V

    create class Eat extends E


[Previous (Relationships)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Relationships)     -      [[Next (Coming Soon)]]