The Where condition is shared among many SQL commands.

# Syntax

`[<item>] <operator> <item>`

# Items

And `item` can be:


|**What**|**Description**|**Example**|**Available since**|
|--------|---------------|-----------|-------------------|
|field|Document field|where *price* > 1000000|0.9.1|
|field[&lt;indexes&gt;](&lt;item&gt;])|Document field part. To know more about field part look at the full syntax: [[Document_Field_Part|Document-Field-Part]]|where tags[name='Hi'] or tags[0-3] IN ('Hello') and employees IS NOT NULL|1.0rc5|
|record attribute|Record attribute name with @ as prefix|where *@class* = 'Profile'|0.9.21|
|column|The number of the column. Useful in Column Database|where *column(1)* > 300|0.9.1|
|any()|Represents any field of the Document. The condition is true if ANY of the fields matches the condition|where *any()* like 'L%'|0.9.10|
|all()|Represents all the fields of the Document. The condition is true if ALL the fields match the condition|where *all()* is null|0.9.10|
|[#Functions function](name='Linus'])|Any [function](#Functions) between the defined|where distance(x, y, 52.20472, 0.14056 ) <= 30|0.9.25|
|[$variable](#Variables)|Context variable prefixed with $|where $depth <= 3|1.2.0|


## Record attributes


|Name|Description|Example|Available since|
|--------|---------------|-----------|-------------------|
|@this|returns the record it self|select **@this.toJSON()** from Account|0.9.25|
|@rid|returns the [[RecordID|Concepts#recordid]] in the form &lt;cluster:position&gt;. It's null for embedded records. *NOTE: using @rid in where condition slow down queries. Much better to use the [[RecordID|Concepts#recordid]] as target. Example: change this: select from Profile where @rid = #10:44 with this: select from #10:44 *|**@rid** = #11:0|0.9.21|
|@class|returns Class name only for record of type Schema Aware. It's null for the others|**@class** = 'Profile'|0.9.21|
|@version|returns the record version as integer. Version starts from 0. Can't be null|**@version** > 0|0.9.21|
|@size|returns the record size in bytes|**@size** > 1024|0.9.21|
|@type|returns the record type between: 'document', 'column', 'flat', 'bytes'|**@type** = 'flat'|0.9.21|

# Operators

## Conditional Operators

|Apply to|Operator|Description|Example|Available since|
|--------|---------------|-----------|-------------------|----|
|any|=|Equals to|name **=** 'Luke'|0.9.1|
|string|like|Similar to equals, but allow the wildcard '%' that means 'any'|name **like** 'Luk%'|0.9.1|
|any|<|Less than|age **<** 40|0.9.1|
|any|<=|Less than or equal to|age **<=** 40|0.9.1|
|any|>|Greater than|age **>** 40|0.9.1|
|any|>=|Greater than or equal to|age **>=** 40|0.9.1|
|any|<>|Not equals (same of !=)|age **<>** 40|0.9.1|
|any|BETWEEN|The value is between a range. It's equivalent to &lt;field&gt; &gt;= &lt;from-value&gt; AND &lt;field&gt; &lt;= &lt;to-value&gt;|price BETWEEN 10 and 30|1.0rc2|
|any|IS|Used to test if a value is NULL|children **is** null|0.9.6|
|record, string (as class name)|INSTANCEOF|Used to check if the record extends a class|@this **instanceof** 'Customer' or @class **instanceof** 'Provider'|1.0rc8|
|collection|IN|contains any of the elements listed|name **in** ['European','Asiatic']||
|collection|CONTAINS|true if the collection contains at least one element that satisfy the next condition. Condition can be a single item: in this case the behaviour is like the IN operator|children **contains** (name = 'Luke') - map.values() **contains** (name = 'Luke')|0.9.7|
|collection|CONTAINSALL|true if all the elements of the collection satisfy the next condition|children *containsAll* (name = 'Luke')|0.9.7|
|map|CONTAINSKEY|true if the map contains at least one key equals to the requested. You can also use map.keys() CONTAINS in place of it|connections *containsKey* 'Luke'|0.9.22|
|map|CONTAINSVALUE|true if the map contains at least one value equals to the requested. You can also use map.values() CONTAINS in place of it|connections *containsValue* 10:3|0.9.22|
|string|CONTAINSTEXT|used with 89cd72a14eb5493801e99a43c5034685. Current limitation is that it must be the unique condition of a query|text *containsText* 'jay'|0.9.22|
|string|MATCHES|Matches the string using a [http://www.regular-expressions.info/ Regular Expression]|text matches '\b[A-Z0-9.%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}\b'|0.9.6|
|any|TRAVERSE[(&lt;minDepth&gt; [,&lt;maxDepth&gt; [,&lt;fields&gt;]]|*This function was born before the SQL Traverse statement and today it's pretty limited. Look at [[Traversing graphs|Java-Traverse]] to know more about traversing in better ways.* <br>true if traversing the declared field(s) at the level from &lt;minDepth&gt; to &lt;maxDepth&gt; matches the condition. A minDepth = 0 means the root node, maxDepth = -1 means no limit: traverse all the graph recursively. If &lt;minDepth&gt; and &lt;maxDepth&gt; are not used, then (0, -1) will be taken. If &lt;fields&gt; is not passed, than any() will be used.|select from profile where any() **traverse(0,7,'followers,followings')** ( address.city.name = 'Rome' )|0.9.10 and 0.9.24 for &lt;fields&gt; parameter|


## Logical Operators


|Operator|Description|Example|Available since|
|--------|---------------|-----------|-------------------|
|AND|true if both the conditions are true|name = 'Luke' **and** surname like 'Sky%'|0.9.1|
|OR|true if at least one of the condition is true|name = 'Luke' **or** surname like 'Sky%'|0.9.1|
|NOT|true if the condition is false|**not** name = 'Luke'|Not supported yet|


## Mathematics Operators


|Apply to|Operator       |Description|Example            |Available since|
|--------|---------------|-----------|-------------------|---------------|
|Numbers|+|Plus|age + 34|1.0rc7|
|Numbers|-|Minus|salary - 34|1.0rc7|
|Numbers|\*|Multiply|factor \* 1.3|1.0rc7|
|Numbers|/|Divide|total / 12|1.0rc7|
|Numbers|%|Mod|total % 3|1.0rc7|

Starting from v1.4 OrientDB supports the `eval()` function to execute complex operations. Example:
```sql
select eval( "amount * 120 / 100 - discount" ) as finalPrice from Order
```

## Field Operators

These operators apply directly to the fields. They are beyond the SQL standard but you can use it in your queries. You can concatenate N operators in sequence. *Note: operators are case-insensitive.*


|Apply to|Operator|Description|Example|Available since|
|--------|---------------|-----------|-------------------|----|
|document, map, list, array|[an item from a multi-value object like a map, a list, an array or a document. For document and maps the item must be a string, for lists and arrays the index as number|select from Profile where contacts[phone](&lt;string&gt;]|Get).left(3) = '+39'|1.0rc5|
|string|.append('&lt;string&gt;')|Appends a string to another one|select name.**append(' ')**.**append(surname)** from Profile|1.0rc1|
|string, short, int, long|.asBoolean()|Transforms the field into a Boolean type. If the origin type is a string, then "true" and "false" is checked. If it's a number then 1 means TRUE while 0 means FALSE|online.**asBoolean()** = true|0.9.15|
|string, long|.asDate()|Transforms the field into a Date type|time.**asDate()** -> time is stored as long type measuring milliseconds since a particular day|0.9.14|
|string, long|.asDateTime()|Transforms the field into a Date type but parsing also the time information|time.**asDateTime()** < '01-01-2010 00:00:00' -> time is stored as long type measuring milliseconds since a particular day. Returns all the records where time is before the year 2010|0.9.14|
|any|.asFloat()|Transforms the field into a float type|ray.**asFloat()** > 3.14|0.9.14|
|any|.asInteger()|Transforms the field into an integer type|value.left(3).**asInteger()** -> Converts the first 3 chars of 'value' field in an integer|0.9.14|
|any|.asString()|Transforms the field into a string type|salary.**asString()**.indexof('.') > -1 -> True if the salary has decimal|0.9.14|
|string|.charAt(&lt;pos&gt;)|returns the character of the original string contained in the position 'pos'. 'pos' starts from 0 to string length -1|name.**charAt( 0 )** = 'L'|0.9.7|
|any|.format('&lt;frmt&gt;')|returns the value formatted using the common "printf" syntax. For the complete reference goto [Java Formatter JavaDoc](http://java.sun.com/j2se/1.5.0/docs/api/java/util/Formatter.html#syntax). (Available since v0.9.5)|salary.**format("%04d")** -> formats a number with 4 digits filling with 0|0.9.8|
|string|.indexOf('&lt;string&gt;' [&lt;begin&gt; ](,)) |returns the position of the &lt;string&gt; inside the item. It returns -1 if no occurrences are found|name.**indexOf( 'street' )** > -1|0.9.10|
|maps|.keys()|Returns the map's keys as a separate set. Useful to use in conjunction with CONTAINS and CONTAINSALL operators|map.**keys()** CONTAINS 'Luke'|1.0rc1|
|string|.left(&lt;len&gt;)|returns a substring of the original cutting from the begin and getting 'len' characters.|name.**left( 4 )** = 'Luke'|0.9.7|
|string|.length()|returns the length of the string. If the string is null 0 will be returned|name.**length()** > 0|0.9.7|
|string|.prefix('&lt;string&gt;')|Prefixes a string to another one|select name.**prefix('Mr. ')** from Profile|1.0rc1|
|string|.right(&lt;len&gt;)|returns a substring of the original cutting from the end of the string 'len' characters.|name.**right( 2 )** = 'ke'|0.9.7|
|collection|.size()|returns the size of the collection|children.**size()** > 0|0.9.7|
|string|.subString(&lt;begin&gt; [&lt;len&gt;](,) )|returns a substring of the original cutting from 'begin' and getting 'len' characters. 'begin' starts from 0 to string length -1|name.**substring( 0,1 )** = 'L'|0.9.7|
|string|.trim()|returns the original string removing white spaces from the begin and the end|name.**trim()** == 'luke'|0.9.7|
|record|.toJSON()|returns the record in JSON format|select @this.**toJson()** as json from Profile|0.9.8|
|string|.toUpperCase()|returns the string in upper case|name.**toUpperCase()** == 'LUKE'|0.9.7|
|string|.toLowerCase()|returns the string in lower case|name.**toLowerCase()** == 'luke'|0.9.7|
|maps|.values()|Returns the map's values as a separate collection. Useful to use in conjunction with CONTAINS and CONTAINSALL operators|map.**values()** CONTAINSALL ( name is not null)|1.0rc1|
|string|.normalize( [<form>] [,<pattern-matching>] )|form can be NDF, NFD, NFKC, NFKD. Default is NDF. pattern-matching if not defined is "\\p{InCombiningDiacriticalMarks}+". For more information look at <a href="http://www.unicode.org/reports/tr15/tr15-23.html">Unicode Standard</a>|name.normalize() and name.normalize('NFD')|1.4.0|



# Functions

Since v.1.3.0 any [[database function|Functions]] can be called in SQL Select and Traverse statements. Many functions can work in 2 ways based on the fact that receive 1 or more parameters:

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


|Name    |Description    |Example    |Available since    |
|--------|---------------|-----------|-------------------|
|out([&lt;field&#124;value&gt;][,&lt;field&#124;value&gt;]*)|Get the adjacent outgoing vertices starting from the current record as Vertex|SELECT out() from V - SELECT out('Car','Moto') from Vehicle|1.4.0|
|in([&lt;field&#124;value&gt;][,&lt;field&#124;value&gt;]*)|Get the adjacent incoming vertices starting from the current record as Vertex|SELECT in() from V - SELECT in('Car','Moto') from Vehicle|1.4.0|
|both([&lt;field&#124;value&gt;][,&lt;field&#124;value&gt;]*)|Get the adjacent outgoing and incoming vertices starting from the current record as Vertex|SELECT both() from V - SELECT both('Car','Moto') from Vehicle|1.4.0|
|outE([&lt;field&#124;value&gt;][,&lt;field&#124;value&gt;]*)|Get the adjacent outgoing edges starting from the current record as Vertex|SELECT outE() from V - SELECT outE('Car','Moto') from Vehicle|1.4.0|
|inE([&lt;field&#124;value&gt;][,&lt;field&#124;value&gt;]*)|Get the adjacent incoming edges starting from the current record as Vertex|SELECT inE() from V - SELECT inE('Car','Moto') from Vehicle|1.4.0|
|bothE([&lt;field&#124;value&gt;][,&lt;field&#124;value&gt;]*)|Get the adjacent outgoing and incoming edges starting from the current record as Vertex|SELECT bothE() from V - SELECT bothE('Car','Moto') from Vehicle|1.4.0|
|outV()|Get outgoing vertices starting from the current record as Edge|SELECT outV() from E|1.4.0|
|inV()|Get incoming vertices starting from the current record as Edge|SELECT inV() from E|1.4.0|
|eval('&lt;expression&gt;')|Evaluates the expression between quotes (or double quotes)|SELECT eval('price * 120 / 100 - discount') as finalPrice from Order|1.4.0|
|coalesce(&lt;field&#124;value&gt;)|the first field/value not null parameter. if no field/value is not null, returns null|SELECT coalesce(amount, amount2, amount3) from Account|1.3.0|
|ifnull(&lt;field&#124;value&gt;, &lt;return_value_if_null&gt; [,&lt;return_value_if_not_null&gt;](,&lt;field&#124;value&gt;]*)|Returns the passed field/value (or optional parameter return_value_if_not_null). If field/value is not null, otherwise it returns return_value_if_null|SELECT ifnull(salary, 0) from Account|1.3.0|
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

# Variables

OrientDB supports variables managed in the context of the command/query. By default some variables are created. Below the table with the available variables:


|Name    |Description    |Command(s) |Since|
|--------|---------------|-----------|-----|
|$parent|Get the parent context from a sub-query. Example: select from V let $type = ( traverse * from $parent.$current.children )|[SELECT](SQLSelect) and [TRAVERSE](SQL-Traverse)|1.2.0|
|$current|Current record to use in sub-queries to refer from the parent's variable|[SELECT](SQLSelect) and [TRAVERSE](SQL-Traverse)|1.2.0|
|$depth|The current depth of nesting|[[TRAVERSE|SQL-Traverse]]|1.1.0|
|$path|The string representation of the current path. Example:  #6:0.in.#5:0#.out. You can also display it with -> select $path from (traverse * from V)|[[TRAVERSE|SQL-Traverse]]|1.1.0|
|$stack|The List of operation in the stack. Use it to access to the history of the traversal|[[TRAVERSE|SQL-Traverse]]|1.1.0|
|$history|The set of all the records traversed as a Set&lt;ORID&gt;|[[TRAVERSE|SQL-Traverse]]|1.1.0|


To set custom variable use the [LET](http://code.google.com/p/orient/wiki/SQLQuery#LET_block) keyword.