SQL Methods are similar to functions but they apply to values. In Object Oriented paradigm they are called "methods", as functions related to a class. So what's the difference between a function and a method?

This is a SQL function:
```sql
select from sum( salary ) from employee
```

This is a SQL method:
```sql
select from salary.toJSON() from employee
```

As you can see the method is executed against a field/value. Methods can receive parameters, like functions. You can concatenate N operators in sequence. *Note: operators are case-insensitive.*


## Bundled functions

### Functions by category

### Functions by name
|       |       |       |       |       |       
|-------|-------|-------|-------|-------|
|[\[\]](SQL-Methods#[])|
|[append()](SQL-Methods#append)|
|[hash()](SQL-Methods#hash)|

### []
Execute an expression against the item. An item can be a multi-value object like a map, a list, an array or a document. For document and maps the item must be a string, for lists and arrays is the index as number.

#### Syntax
    [<expression>]

Applies to the following types:
- document,
- map,
- list,
- array

#### Examples
Get the item with key "phone" in a map:
```sql
select from Profile where contacts[phone].left(3) = '+39'
```

Get the first 10 tags of posts:
```sql
select from tags[0-9] from Posts
```

#### History
- 1.0rc5 First version
---

### append()
Appends a string to another one.

#### Syntax
    .append(<value>)

Applies to the following types:
- string

#### Examples

```sql
select name.append(' ').append(surname) from Employee
```

#### History
- 1.0rc1 First version
---

|string, short, int, long|.asBoolean()|Transforms the field into a Boolean type. If the origin type is a string, then "true" and "false" is checked. If it's a number then 1 means TRUE while 0 means FALSE|online.**asBoolean()** = true|0.9.15|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---

|string, long|.asDate()|Transforms the field into a Date type|time.**asDate()** -> time is stored as long type measuring milliseconds since a particular day|0.9.14|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---

|string, long|.asDateTime()|Transforms the field into a Date type but parsing also the time information|time.**asDateTime()** < '01-01-2010 00:00:00' -> time is stored as long type measuring milliseconds since a particular day. Returns all the records where time is before the year 2010|0.9.14|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|any|.asFloat()|Transforms the field into a float type|ray.**asFloat()** > 3.14|0.9.14|
|any|.asInteger()|Transforms the field into an integer type|value.left(3).**asInteger()** -> Converts the first 3 chars of 'value' field in an integer|0.9.14|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|any|.asString()|Transforms the field into a string type|salary.**asString()**.indexof('.') > -1 -> True if the salary has decimal|0.9.14|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|string|.charAt(&lt;pos&gt;)|returns the character of the original string contained in the position 'pos'. 'pos' starts from 0 to string length -1|name.**charAt( 0 )** = 'L'|0.9.7|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|any|.format('&lt;frmt&gt;')|returns the value formatted using the common "printf" syntax. For the complete reference goto [Java Formatter JavaDoc](http://java.sun.com/j2se/1.5.0/docs/api/java/util/Formatter.html#syntax). (Available since v0.9.5)|salary.**format("%04d")** -> formats a number with 4 digits filling with 0|0.9.8|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|string|.indexOf('&lt;string&gt;' [&lt;begin&gt; ](,)) |returns the position of the &lt;string&gt; inside the item. It returns -1 if no occurrences are found|name.**indexOf( 'street' )** > -1|0.9.10|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|maps|.keys()|Returns the map's keys as a separate set. Useful to use in conjunction with CONTAINS and CONTAINSALL operators|map.**keys()** CONTAINS 'Luke'|1.0rc1|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|string|.left(&lt;len&gt;)|returns a substring of the original cutting from the begin and getting 'len' characters.|name.**left( 4 )** = 'Luke'|0.9.7|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---

|string|.length()|returns the length of the string. If the string is null 0 will be returned|name.**length()** > 0|0.9.7|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|string|.prefix('&lt;string&gt;')|Prefixes a string to another one|select name.**prefix('Mr. ')** from Profile|1.0rc1|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|string|.right(&lt;len&gt;)|returns a substring of the original cutting from the end of the string 'len' characters.|name.**right( 2 )** = 'ke'|0.9.7|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|collection|.size()|returns the size of the collection|children.**size()** > 0|0.9.7|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|string|.subString(&lt;begin&gt; [&lt;len&gt;](,) )|returns a substring of the original cutting from 'begin' and getting 'len' characters. 'begin' starts from 0 to string length -1|name.**substring( 0,1 )** = 'L'|0.9.7|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---

|string|.trim()|returns the original string removing white spaces from the begin and the end|name.**trim()** == 'luke'|0.9.7|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|record|.toJSON()|returns the record in JSON format|select @this.**toJson()** as json from Profile|0.9.8|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|string|.toUpperCase()|returns the string in upper case|name.**toUpperCase()** == 'LUKE'|0.9.7|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|string|.toLowerCase()|returns the string in lower case|name.**toLowerCase()** == 'luke'|0.9.7|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


|maps|.values()|Returns the map's values as a separate collection. Useful to use in conjunction with CONTAINS and CONTAINSALL operators|map.**values()** CONTAINSALL ( name is not null)|1.0rc1|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---

|string|.normalize( [<form>] [,<pattern-matching>] )|form can be NDF, NFD, NFKC, NFKD. Default is NDF. pattern-matching if not defined is "\\p{InCombiningDiacriticalMarks}+". For more information look at <a href="http://www.unicode.org/reports/tr15/tr15-23.html">Unicode Standard</a>|name.normalize() and name.normalize('NFD')|1.4.0|

### 
#### Syntax
#### Examples
```sql

```
#### History
- 
---


### hash()

Returns the hash of the field. Supports all the algorithms available in the JVM.

Syntax: ```<value>.hash([<algorithm>])```

Available since: 1.7

#### Example

Get the SHA-512 of the field "password" in the class User:

```sql
SELECT password.hash('SHA-512') from User
```

---



### 
#### Syntax
#### Examples
```sql

```
#### History
- 

