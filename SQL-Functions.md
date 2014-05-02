Functions can work in 2 ways based on the fact that receive 1 or more parameters:

## Aggregated mode

When only one parameter is passed. They aggregate the result in only one record. The classic example is the sum():
```sql
select sum(salary) from employee
```
This will always return 1 record with the sum of salary field.

## Inline mode

When two or more parameters are passed:
```sql
select sum(salary, extra, benefits) as total from employee
```
This will return the sum of the field "salary", "extra" and "benefits" as "total". In case you need to use a function as inline when you've only one parameter, then add a second one like "null":
```sql
SELECT first( out('friends').name, null ) as firstFriend FROM Profiles
```
In this case `first()` function doesn't aggregate everything in only one record, but returns one record per `Profile` where the `firstFriend` is the first item of the collection received as parameter.

## Bundled functions

### out()

Get the adjacent outgoing vertices starting from the current record as Vertex.

Syntax: ```out([<label-1>][,<label-n>]*)```

Available since: 1.4.0

#### Example

```sql
SELECT out() from V - SELECT out('Car','Moto') from Vehicle
```

### in()

Get the adjacent incoming vertices starting from the current record as Vertex.

Syntax: ```in([<label-1>][,<label-n>]*)```

Available since: 1.4.0

#### Example

```sql
SELECT in() from V - SELECT in('Car','Moto') from Vehicle
```

### both()

Get the adjacent outgoing and incoming vertices starting from the current record as Vertex.

Syntax: ```both([<label1>][,<label-n>]*)```

Available since: 1.4.0

#### Example

Get all the incoming and outgoing vertices from vertex with rid #13:33:

```sql
SELECT both() from #13:33
```

Get all the incoming and outgoing vertices of type Car and Moto from vertex with rid #13:33:

```sql
SELECT both('Car','Moto') from Vehicle
```

### outE()

Get the adjacent outgoing edges starting from the current record as Vertex.

Syntax: ```outE([<label1>][,<label-n>]*)```

Available since: 1.4.0

#### Example

Get all the outgoing edges from all the vertices:
```sql
SELECT outE() from V
```

Get all the outgoing edges of type Car ad Moto from all the Vehicle vertices:
```sql
SELECT outE('Car','Moto') from Vehicle
```

Available since: 1.4.0

#### Example

### inE()

Get the adjacent incoming edges starting from the current record as Vertex.

Syntax: ```inE([<label1>][,<label-n>]*)```

#### Example

Get all the incoming edges from all the vertices:

```sql
SELECT inE() from V
```

Get all the incoming edges of type Car ad Moto from all the Vehicle vertices:
```sql
SELECT inE('Car','Moto') from Vehicle
```

### bothE()

Get the adjacent outgoing and incoming edges starting from the current record as Vertex.

Syntax: ```bothE([<label1>][,<label-n>]*)```


#### Example
Get both incoming and outgoingedges from all the vertices:
```sql
SELECT bothE() from V
```

Get both incoming and outgoing edges of type Car ad Moto from all the Vehicle vertices:
```sql
SELECT bothE('Car','Moto') from Vehicle
```

Available since: 1.4.0

#### Example

|outV()|Get outgoing vertices starting from the current record as Edge|SELECT outV() from E|1.4.0|

Available since: 1.4.0

#### Example

|inV()|Get incoming vertices starting from the current record as Edge|SELECT inV() from E|1.4.0|

Available since: 1.4.0

#### Example

|eval('&lt;expression&gt;')|Evaluates the expression between quotes (or double quotes)|SELECT eval('price * 120 / 100 - discount') as finalPrice from Order|1.4.0|

Available since: 1.4.0

#### Example

|coalesce(&lt;field&#124;value&gt;)|the first field/value not null parameter. if no field/value is not null, returns null|SELECT coalesce(amount, amount2, amount3) from Account|1.3.0|

Available since: 1.4.0

#### Example

|ifnull(&lt;field&#124;value&gt;, &lt;return_value_if_null&gt; [,&lt;return_value_if_not_null&gt;](,&lt;field&#124;value&gt;]*)|Returns the passed field/value (or optional parameter return_value_if_not_null). If field/value is not null, otherwise it returns return_value_if_null|SELECT ifnull(salary, 0) from Account|1.3.0|

Available since: 1.4.0

#### Example

|expand(&lt;field&gt;)|Expands the collection in the field &lt;field&gt; and use it as result|select expand( addresses ) from Account. This replaces the flatten() now deprecated|1.4.0|

|flatten(&lt;field&gt;)|_Deprecated, use the EXPAND() instead_ Extracts the collection in the field &lt;field&gt; and use it as result|select flatten( addresses ) from Account|1.0rc1|

|first(&lt;field&gt;)|Retrieves only the first item of multi-value fields (arrays, collections and maps). For non multi-value types just returns the value|select first( addresses ) from Account|1.2.0|

|count(&lt;field&gt;&#124;\*)|Counts the records that match the query condition. If \* is not used as a field, then the record will be counted only if the field content is not null|select count(*) from Account|0.9.25|

|min(&lt;field&gt;)|Returns the minimum value|select min(salary) from Account|0.9.25|
|min(&lt;field&gt; [, &lt;field&gt;]*)|Returns the minimum value between all the values taken as argument|select min(salary1, salary2, salary3) from Account|0.9.25|

|max(&lt;field&gt;)|Returns the maximum value|select max(salary) from Account|0.9.25|
|max(&lt;field&gt; [, &lt;field&gt;]*)|Returns the maximum value between all the values taken as argument|select max(salary1, salary2, salary3) from Account|0.9.25|

|avg(&lt;field&gt;)|Returns the average value|select avg(salary) from Account|0.9.25|

|sum(&lt;field&gt;)|Returns the sum of all the values returned|select average(salary) from Account|0.9.25|

|date(```<date-as-string> [<format>] [,<timezone>]```)|Returns a date formatting a string. &lt;date-as-string&gt; is the date in string format, and &lt;format&gt; is the date format following these [rules](http://download.oracle.com/javase/1.4.2/docs/api/java/text/SimpleDateFormat.html). If no format is specified, then the default database format is used|select from Account where created <= date('2012-07-02', 'yyyy-MM-dd')|0.9.25|

|sysdate(```[<format>] [,<timezone>]```)|Returns the current date time|select sysdate('dd-MM-yyyy') from Account|0.9.25|

|format(&lt;format&gt;, &lt;arg1&gt; [the values using the [http://pubs.opengroup.org/onlinepubs/9699919799/functions/printf.html printf()](,&lt;argN&gt;]*)|Formats) and [String.format()](http://download.oracle.com/javase/1.5.0/docs/api/java/lang/String.html) conventions. Look [here for more information](http://download.oracle.com/javase/1.5.0/docs/api/java/util/Formatter.html#syntax).|select format("%d - Mr. %s %s (%s)", id, name, surname, address) from Account|0.9.25|

|dijkstra(&lt;sourceVertex&gt;, &lt;destinationVertex&gt;, &lt;weightEdgeFieldName&gt; [the cheapest path between two vertices using the [http://en.wikipedia.org/wiki/Dijkstra's_algorithm Dijkstra algorithm](,&lt;direction&gt;])|Returns) where the **weightEdgeFieldName** parameter is the field containing the weight. Direction can be OUT (default), IN or BOTH|select dijkstra($current, #8:10, 'weight') from V|1.3.0|

|shortestPath(&lt;sourceVertex&gt;, &lt;destinationVertex&gt;)|the shortest path between two vertices. Direction can be OUT (default), IN or BOTH|select shortestPath(#8:32, #8:10, 'BOTH')|1.3.0|

|distance()|Computes the distance between two points in the globe using the Haversine algorithm. Coordinates must be as degrees|where distance(x, y,52.20472, 0.14056 ) <= 30|0.9.25|

|distinct(&lt;field&gt;)|Retrieves only unique data entries depending on the field you have specified as argument. The main differences with standard SQL DISTINCT are that in OrientDB is a function with parenthesis and only one field can be specified|select distinct(name) from City|1.0rc2|

|union(&lt;field*&gt;)|Works as aggregate or inline. If only one argument is passed than aggregates, otherwise executes, and returns, a UNION of the collections received as parameters. Works also with no collection values|select union(friends) from profile &#124; select union(inEdges, outEdges) from OGraphVertex where label = 'test'|1.0rc2|

|intersect(&lt;field*&gt;)|Works as aggregate or inline. If only one argument is passed than aggregates, otherwise executes, and returns, the INTERSECTION of the collections received as parameters|select intersect(friends) from profile where jobTitle = 'programmer' &#124; select intersect(inEdges, outEdges) from OGraphVertex|1.0rc2|

|difference(&lt;field*&gt;)|Works as aggregate or inline. If only one argument is passed than aggregates, otherwise executes, and returns, the DIFFERENCE between the collections received as parameters|select difference(tags) from book &#124; select difference(inEdges, outEdges) from OGraphVertex|1.0rc2|

|set(&lt;field&gt;)|Add a value to a set. The first time the set is created. If &lt;value&gt; is a collection, then is merged with the set, otherwise &lt;value&gt; is added to the set|SELECT name, set(roles.name) as roles FROM OUser|1.2.0|

|list(&lt;field&gt;)|Add a value to a list. The first time the list is created. If &lt;value&gt; is a collection, then is merged with the list, otherwise &lt;value&gt; is added to the list|SELECT name, list(roles.name) as roles FROM OUser|1.2.0|

|map(&lt;field&gt;&#124;&lt;key&gt;,&lt;value&gt;&gt;)|Add a value to a map. The first time the map is created. If &lt;value&gt; is a map, then is merged with the map, otherwise the pair &lt;key&gt; and &lt;value&gt; is added to the map as new entry|SELECT map(name, roles.name) FROM OUser|1.2.0|


## Custom functions

The SQL engine can be extended with custom functions written with a Scripting language or via Java.

### Database's function

Look at the [[Functions]] page.

### Custom functions in Java

Before to use them in your queries you need to register:

```java
    // REGISTER 'BIGGER' FUNCTION WITH FIXED 2 PARAMETERS (MIN/MAX=2)
    OSQLEngine.getInstance().registerFunction("bigger", new OSQLFunctionAbstract("bigger", 2, 2) {
      public String getSyntax() {
        return "bigger(<first>, <second>)";
      }
    
      public Object execute(Object[] iParameters) {
        if (iParameters[0] == null || iParameters[1] == null)
          // CHECK BOTH EXPECTED PARAMETERS
          return null;
    
        if (!(iParameters[0] instanceof Number) || !(iParameters[1] instanceof Number))
          // EXCLUDE IT FROM THE RESULT SET
          return null;
    
        // USE DOUBLE TO AVOID LOSS OF PRECISION
        final double v1 = ((Number) iParameters[0]).doubleValue();
        final double v2 = ((Number) iParameters[1]).doubleValue();
    
        return Math.max(v1, v2);
      }
    
      public boolean aggregateResults() {
        return false;
      }
    });
```

Now you can execute it:

```xml
    List<ODocument> result = database.command(new OSQLSynchQuery<ODocument>("select from Account where bigger( salary, 10 ) > 10")).execute();
```
