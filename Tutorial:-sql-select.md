Previous : [[Tutorial: Clusters]] - Next: [[Tutorial: SQL Select]]

Most of NoSQL products have custom query language. OrientDB, instead of inventing "Yet Another Query Language", started from plain SQL and extended it to support more complex concepts like Trees and Graphs. Why SQL? Because every single developer in the world already know SQL. Furthermore SQL is much more readable and concise than Map Reduce scripts.

To start let's write a query that returns the same result of the previous "browse cluster ouser" and "browse class ouser":

    > select from OUser



    > select from cluster:OUser


Previous : [[Tutorial: Clusters]] - Next: [[Tutorial: SQL Select]]