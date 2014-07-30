## Commands by category
| CRUD     | Graph | Schema | Indexes | Security | Database | Utility |
|----------|-------|--------|---------|---------|-----------|---------|
| [[Select|SQL-Query]] | [[Create Vertex|SQL-Create-Vertex]] | [[Create Class|SQL-Create-Class]] | [[Create Index|SQL-Create-Index]]| [[Grant|SQL-Grant]] | [[Create Cluster|SQL-Create-Cluster]] | [[Create Link|SQL-Create-Link]] |
| [[Insert|SQL-Insert]] | [[Create Edge|SQL-Create-Edge]] |[[Alter Class|SQL-Alter-Class]] |[[Rebuild Index|SQL-Rebuild-Index]]  | [[Revoke|SQL-Revoke]] |[[Alter Cluster|SQL-Alter-Cluster]] |[[Find References|SQL-Find-References]] |
| [[Update|SQL-Update]] | [[Delete Vertex|SQL-Delete-Vertex]] |[[Drop Class|SQL-Drop-Class]] |[[Drop Index|SQL-Drop-Index]] | | [[Drop Cluster|SQL-Drop-Cluster]] | [[Explain|SQL-Explain]] |
| [[Delete|SQL-Delete]] | [[Delete Edge|SQL-Delete-Edge]] | [[Create Property|SQL-Create-Property]] | | | [[Alter Database|SQL-Alter-Database]]| |
| [[Traverse|SQL-Traverse]] | |  [[Alter Property|SQL-Alter-Property]] | | | [Create Database (console only)](Console Command Create Database) |
| [[Truncate Class|SQL-Truncate-Class]] | | [[Drop Property|SQL-Drop-Property]] | | | [Drop Database (console only)](Console Command Drop Database) |
| [[Truncate Cluster|SQL-Truncate-Cluster]] | | | | | [Create function](SQL-Create-Function) |
| [[Truncate Record|SQL-Truncate-Record]] |

## Commands by name

|  |  |  |  | 
|---|---|---|---|
|[[Alter Class|SQL-Alter-Class]]|[[Alter Cluster|SQL-Alter-Cluster]]|[[Alter Database|SQL-Alter-Database]]|[[Alter Property|SQL-Alter-Property]]|
| [[Create Class|SQL-Create-Class]]| [[Create Cluster|SQL-Create-Cluster]]| [Create Database (console only)](Console Command Create Database)|[[Create Edge|SQL-Create-Edge]]|
| [Create function](SQL-Create-Function)| [[Create Index|SQL-Create-Index]]| [[Create Link|SQL-Create-Link]]| [[Create Property|SQL-Create-Property]]|
| [[Create Vertex|SQL-Create-Vertex]]| [[Delete|SQL-Delete]]| [[Delete Edge|SQL-Delete-Edge]]| [[Delete Vertex|SQL-Delete-Vertex]] |
| [[Drop Class|SQL-Drop-Class]]| [[Drop Cluster|SQL-Drop-Cluster]]|[Drop Database (console only)](Console Command Drop Database)| [[Drop Index|SQL-Drop-Index]]| 
[[Drop Property|SQL-Drop-Property]]|[[Explain|SQL-Explain]]| [[Find References|SQL-Find-References]]| [[Grant|SQL-Grant]] |[[Insert|SQL-Insert]]|
| [[Rebuild Index|SQL-Rebuild-Index]]| [[Revoke|SQL-Revoke]]| [[Select|SQL-Query]]| [[Traverse|SQL-Traverse]]| 
| [[Truncate Class|SQL-Truncate-Class]]| [[Truncate Cluster|SQL-Truncate-Cluster]] | [[Truncate Record|SQL-Truncate-Record]]| [[Update|SQL-Update]] |

## Introduction

Although OrientDB is a NoSQL DBMS, it supports using SQL to execute queries and commands. Most developers already know SQL and feel comfortable using something familiar. However there are few differences between the standard SQL syntax and that supported by Orient DB. This is covered in [OrientDB SQL dialect](#orientdb-sql-dialect).

Many SQL commands share the [[WHERE conditions|SQL-Where]]. Keywords and class names in OrientDB SQL are case insensitive. Field names and values are case sensitive. In these examples the keywords are in uppercase but this is not required.

For example, if you have a class `MyClass` with a field named `id`, then the following SQL statements are equivalent:
```sql
SELECT FROM MyClass WHERE id = 1
select from myclass where id = 1
```
The following is NOT equivalent.  Notice that the field name 'ID' is not the same as 'id'.
```sql
SELECT FROM MyClass WHERE ID = 1
```

## Automatic usage of indexes
OrientDB allow to execute queries against any field, indexed and not-indexed. The SQL engine automatically recognizes if any indexes can be used to speed up execution. You can also query directly any indexes by using index:<index-name> as target, example:

```sql
select from index:myIndex where key = 'Jay'
```

## Extra resources
- [[SQL expression syntax|SQL-Where]]
 - [[Where clause|SQL-Where]] 
 - [[Operators|SQL-Where#operators]]  
 - [[Functions|SQL-Where#functions]]
- [[Pagination]]
- [[Pivoting-With-Query|Pivoting-With-Query]]
- [[SQL batch|SQL-batch]]

## OrientDB SQL dialect

OrientDB supports SQL as query language with some differences compared with SQL. We decided to avoid creating Yet-Another-Query-Language, but rather to start from familiar SQL with extensions to work with graphs. This is because many developers already know SQL.

If you want learn SQL use the many online courses like:
- [Online course Introduction to Databases by Jennifer Widom from Stanford university](https://class.coursera.org/db)
- [Introduction to SQL at W3 Schools](http://www.w3schools.com/sql/sql_intro.asp)
- [SQLCourse.com](http://www.sqlcourse2.com/intro2.html)
- [YouTube channel Basic SQL Training by Joey Blue](http://www.youtube.com/playlist?list=PLD20298E653A970F8)

To know more, look to [[OrientDB SQL Syntax|SQL-Syntax]].

Or order any book like [these](http://www.amazon.com/s/ref=nb_sb_noss/189-0251150-4407173?url=search-alias%3Daps&field-keywords=sql)

## JOINs
The most important difference between a OrientDB and a Relational Database is that relationships are represented by `LINKS` instead of JOINs.

For this reason the classic JOIN syntax is not supported. OrientDB uses the "dot (`.`) notation" to navigate `LINKS`. Example 1 : In SQL you might create a join such as:
```sql
SELECT *
FROM Employee A, City B
WHERE A.city = B.id
AND B.name = 'Rome'
```
But in OrientDB it becomes:
```sql
SELECT * FROM Employee WHERE city.name = 'Rome'
```
This is much simpler, shorter and more powerful! If you use multiple JOINs SQL the OrientDB equivalent will be event shorter. Example 2:  In SQL you might create a join such as:
```sql
SELECT *
FROM Employee A, City B, Country C,
WHERE A.city = B.id
AND B.country = C.id
AND C.name = 'Italy'
```
But in OrientDB it becomes:
```sql
SELECT * FROM Employee WHERE city.country.name = 'Italy'
```

## Projections
In SQL projections are mandatory and you can use the star character `*` to include all of the fields. In OrientDB this type of projection is optional. Example: In SQL to select all of the columns of Customer you would write:
```sql
SELECT * FROM Customer
```
But in OrientDB the `*` is optional:
```sql
SELECT FROM Customer
```

## DISTINCT
In SQL, `DISTINCT` is a keyword but in OrientDB it is a function, so if your query is:
```sql
SELECT DISTINCT name FROM City
```
In OrientDB you would write:
```sql
SELECT DISTINCT(name) FROM City
```

## HAVING

OrientDB does not support the `HAVING` keyword, but with a nested query it's easy to obtain the same result. Example in SQL:
```SQL
SELECT city, sum(salary) AS salary
FROM Employee
GROUP BY city
HAVING salary > 1000
```

This groups all of the salaries by city and extracts the result of aggregates with the total salary greater than 1,000 dollars. In OrientDB the `HAVING` conditions go in a select statement in the predicate:

```SQL
SELECT (
    SELECT city, SUM(salary) AS salary
    FROM Employee
    GROUP BY city
) WHERE salary > 1000
```

## Select from multiple target

OrientDB allows only one class (classes are equivalent to tables in this discussion) as opposed to SQL which allows for many tables as the target.  If you want to select from 2 classes you have to execute 2 sub queries and join them with the `UNIONALL` function:
```sql
SELECT FROM E, V
```
In OrientDB you can accomplish this with a few variable definitions and by using the `expand` function to the union:
```sql
SELECT EXPAND( $c ) LET $a = ( SELECT FROM E ), $b = ( SELECT FROM V ), $c = UNIONALL( $a, $b )
```