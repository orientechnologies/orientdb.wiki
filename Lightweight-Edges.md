# Lightweight Edges

OrientDB supports **Lightweight Edges** from v1.4. **Lightweight Edges** are like regular edges, but they have no identity on database. Lightweight edges can be used only when:
- no properties are defined on edge
- 2 or more edges are created between the same vertices

By avoiding the creation of the underlying Document, **Lightweight Edges** have the same impact on speed and space as with Document LINKs, but with the additional bonus to have bidirectional connections. This means you can use the MOVE VERTEX command to refactor your graph with no broken LINKs.

## Regular Edge representation

```
+---------------------+    +---------------------+    +---------------------+  
|       Vertex        |    |        Edge         |    |       Vertex        |
|       #10:33        |    |       #17:11        |    |       #10:12        |
+---------------------+    +---------------------+    +---------------------+
|out_Friend: [#17:11] +--->|out: [#10:12]        |    |                     |
+---------------------+    |in: [#10:33]         |<---+in_Friend: [#17:11]  |
                           +---------------------+    +---------------------+
```

## Lightweight Edge representation

```
+---------------------+    +---------------------+
|       Vertex        |    |       Vertex        |
|       #10:33        |    |       #10:12        |
+---------------------+    +---------------------+
|out_Friend: [#10:12] |<-->|in_Friend: [#10:33]  |
+---------------------+    +---------------------+
```

Starting from OrientDB v2.0, **Lightweight Edges** are disabled by default with new databases. This is because having regular edges makes easier to act on edges from SQL. Many issues from beginner users were on **Lightweight Edges**. If you want to use **Lightweight Edges**, enable it via API:

```java
OrientGraph g = new OrientGraph("mygraph");
g.setUseLightweightEdges(true);
```

Or via [SQL](SQL-Alter-Database):

```sql
alter database custom useLightweightEdges=true
```

Changing `useLightweightEdges` setting to `true`, will not transform previous edges, but all new edges could be **Lightweight Edges** if they meet the requirements.
