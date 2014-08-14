This guide explain how to export a graph from Neo4j* and import it in OrientDB in 3 easy steps.

## 1) Download Neo4j Shell Tools plugin
In order to export the database in GraphML format, you need the additional [neo4j-shell-tools](https://github.com/jexp/neo4j-shell-tools) plugin:
- [Download it](http://dist.neo4j.org/jexp/shell/neo4j-shell-tools-2.0.zip)
- Extract the ZIP content inside Neo4j lib folder

## 2) Export the Neo4j graph to a file
Now launch the [Neo4j-Shell](http://docs.neo4j.org/chunked/stable/shell.html) tool located in "bin" directory and execute the following command:
```
export-graphml -o /tmp/out.graphml
```

Where `/tmp/out.graphml` is the location where to save the file in GraphML format.

Example:

```
$ bin/neo4j-shell
Welcome to the Neo4j Shell! Enter 'help' for a list of commands
NOTE: Remote Neo4j graph database service 'shell' at port 1337

neo4j-sh (0)$ export-graphml -o /tmp/out.graphml
Wrote to GraphML-file /tmp/out.graphml 0. 100%: nodes = 302 rels = 834 properties = 4221 time 59 sec total 59 sec
```

## 3) Import the database in OrientDB
To import the GraphML file into OrientDB follow the following steps:
- execute the Gremlin console located in `$ORIENTDB_HOME/bin`
- create a new graph with the command `g = new OrientGraph("plocal:/tmp/db/test");` specifying the path of your new OrientDB Graph Database, `/tmp/db/test` in this case
- execute the command `g.loadGraphML('/tmp/out.graphml');` where `/tmp/out.graphml` is the path of the exported file

Example:

```
$ cd $ORIENTDB_HOME/bin
$ ./gremlin.sh

         \,,,/
         (o o)
-----oOOo-(_)-oOOo-----
gremlin> g = new OrientGraph("plocal:/tmp/db/test");
==>orientgraph[plocal:/db/test]
gremlin> g.loadGraphML('/tmp/out.graphml');
==>null
gremlin> quit
```

The database has been imported. Now you can use OrientDB against your Neo4j's graph database.

-----
*Neo4j, is registered trademarks of Neo Technology Inc.
