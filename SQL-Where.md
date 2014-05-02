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

All the [SQL functions are treated on a separate page](SQL-Functions).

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