Previous: [[Tutorials]]   -   Next: [[Java Tutorial: Dunno]]

Coming soon...

If you're only used to traditional RDBMS databases, you'll find that OrientDB is a very different beast: being it able to support a document mode, a graph mode, and an object-oriented mode different Java APIs are required. But there are some similarities too: in a roughly similar way to JDBC, a Blueprints API exists, made by Tinkerpop, which supports the basic operations on a graph database. There is an OrientDB "driver" (or, better, "adapter") which makes it possible to operate without having to deal with OrientDB classes, and the resulting code should be mainly portable.

In any case, if you need to tweak with the database configuration you need to directly use the OrientDB APIs.

### OrientDB Java APIs

TODO

### Tinkerpop Blueprints APIs

The first object you need is a `Graph` or a `TransationalGraph` (which supports transaction demarcation):

```
import com.tinkerpop.blueprints.TransactionalGraph;
import com.tinkerpop.blueprints.impls.orient.OrientGraph;

TransationalGraph graph = new OrientGraph("local:test", "username", "password");
// or TransationalGraph graph = new OrientGraph("remote:localhost/test", "username", "password");
```


Another possibility is to create the database connection with the OrientDB APIs (this would make it possible to call tuning APIs, for instance), and then "wrap" it into an `OrientGraph`:

```
import com.orientechnologies.orient.core.db.graph.OGraphDatabase;
import com.tinkerpop.blueprints.TransactionalGraph;
import com.tinkerpop.blueprints.impls.orient.OrientGraph;

OGraphDatabase odb = new OGraphDatabase("local:test").create();
TransationalGraph graph = new OrientGraph(odb);
```        


Previous: [[Tutorials]]   -   Next: [[Java Tutorial: Dunno]]
