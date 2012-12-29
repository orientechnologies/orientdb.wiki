Previous : [[Tutorial: Clusters]] - Next: [[Tutorial: SQL Select]]

Most of NoSQL products have custom query language. OrientDB, instead of inventing "Yet Another Query Language", started from plain SQL and extended it to support more complex concepts like Trees and Graphs. Why SQL? Because every single developer in the world already know SQL. Furthermore SQL is much more readable and concise than Map Reduce scripts.

To start let's write a query that returns the same result of the previous "browse cluster ouser" and "browse class ouser":

    > select from OUser

Starting from this simple query we can notice 2 interesting things:
- this query has no projection. This stands for "the entire record" like using the star (*)
- OUser is a class. By default queries are executed against classes

The target can also be:
- a **cluster**, by prefixing with "cluster:". Example: `select from cluster:OUser`
- one or more **Record IDs**, by using directly the [RecordID](Concepts#recordId). Example: `select from #10:3` and `select from [#10:3, #10:3, #10:5]`
- an **index**, by prefixing with "index:". Example: `select value from index:dictionary where key = 'Jay'`



Previous : [[Tutorial: Clusters]] - Next: [[Tutorial: SQL Select]]