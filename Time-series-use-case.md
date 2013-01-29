Managing records related to historical information is pretty common. When you've millions of records indexes show their limitation because the cost to find the records is O(logN). This is also the main reason why Relational DBMS are so slow with huge database.

So when you've millions of record the best way to scale up linearly is avoid using indexes at all or as much as you can. But how to retrieve records in short time without indexes? Should OrientDB scan the entire database at every query? No. You should use the Graph properties of OrientDB. Let's look at a simple example where the domain are logs.

A typical log record has some information about the event and a date. Follows the Log record to use in our example. We're going to use the JSON format to simplify reading:

```json
    {
      "date" : 12293289328932,
      "priority" : "critical",
      "note" : "System reboot"
    }
```

Now let's create a tree (that is a directed, non cyclic graph) to group the Log records based on the granularity we need. Example:
```
    Year -> month (map) -> Month -> day (map) -> Day -> hour  (map) -> Hour
```
Where Year, Month, Day and Hour are vertex classes. Each Vertex links the other Vertices of smaller type. The links should be handled using a Map to make easier the writing of queries.

Create the classes:
```sql
    create class Year
    create property Year.month linkmap Month
    create class Month
    create property Month.day linkmap Day
    create class Day
    create property Day.hour linkmap Hour
    create class Hour
```

Example to retrieve the vertex relative to the date March 2012, 20th at 10am (2012/03/20 10:00:00):
```sql
    select month[3].day[20].hour[10].logs from Year where year = "2012"
```
If you need more granularity than the Hour you can go ahead until the Time unit you need:

    Hour -> minute (map) -> Minute -> second (map) -> Second

Now connect the record to the right Calendar vertex. If the usual way to retrieve Log records is by hour you could link the Log records in the Hour. Example:

    Year -> month (map) -> Month -> day (map) -> Day -> hour  (map) -> Hour -> log (set) -> Log

The "log" property connects the Time Unit to the Log records. So to retrieve all the log of March 2012, 20th at 10am:

    select flatten( month[3].day[20].hour[10].logs ) from Year where year = "2012"

That could be used as starting point to retrieve only a sub-set of logs that satisfy certain rules. Example:

```sql
    select from ( 
      select flatten( month[3].day[20].hour[10].logs ) from Year where year = "2012"
    ) where priority = 'critical'
```
Retrieve all the CRITICAL logs of March 2012, 20th at 10am.
