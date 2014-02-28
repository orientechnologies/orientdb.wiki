[Previous (RecordID)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Record-ID) - [Next (Relationships)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Relationships)

Most NoSQL products have a custom query language. OrientDB, instead of inventing "Yet Another Query Language", started from plain SQL and extended it to support more complex concepts like Trees and Graphs. Why SQL? Because SQL is so already ubiquitous in the database developer world. Furthermore SQL is much more readable and concise than Map Reduce scripts.

To start, let's write a query that returns the same result as the previous `browse cluster ouser` and `browse class ouser`:
```sql
select from OUser
```

Starting from this simple query we can notice 2 interesting things:
- this query has no projections. This stands for "the entire record" like using the star (*)
- OUser is a class. By default queries are executed against classes

The target can also be:
- a **cluster**, by prefixing with "cluster:". Example: `select from cluster:OUser`
- one or more **Record IDs**, by using the [RecordID](Concepts#recordId) directly. For example: `select from #10:3` and `select from [#10:3, #10:3, #10:5]`
- an **index**, by prefixing with "index:". For example: `select value from index:dictionary where key = 'Jay'`

Like standard SQL, OrientDB supports WHERE conditions to filter the returning records by specifying one or more conditions. For example:
```sql
select from OUser where name like 'l%'
```

Returns all OUser records where the name starts with 'l'. For more information, look at all the supported operators and functions: [[SQL-Where]].

OrientDB also supports the `ORDER BY` clause to order the result set by one or more fields. For example:
```sql
select from Employee where city = 'Rome' order by surname asc, name asc
```

This will return all the Employees who live in Rome ordered by surname and name in ascending order. You can also use the `GROUP BY` clause to group results. For example:
```sql
select sum(salary) from Employee where age < 40 group by job
```
This returns the sum of the salaries of all the employees with age under 40 grouped by job type. To limit the result set you can use the `LIMIT` keyword. For example, to limit the result set to maximum of 20 items: 
```sql
select from Employee where gender = 'male' limit 20
```
Thanks to the SKIP keyword you can easily manage pagination. SKIP really skips records from the result set. To divide the result set in 3 pages you can do something like:
```sql
select from Employee where gender = 'male' limit 20
select from Employee where gender = 'male' skip 20 limit 20
select from Employee where gender = 'male' skip 40 limit 20
```
Now that we have the basic skills to execute queries, let's see how to manage relationships.

[Previous (RecordID)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Record-ID) - [Next (Relationships)](https://github.com/nuvolabase/orientdb/wiki/Tutorial:-Relationships)