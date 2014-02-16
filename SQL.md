Although OrientDB is a NoSQL DBMS, it supports SQL as language to execute queries and commands. The choice was made for the main reason that most developers already know SQL and they feel more comfortable using something familiar at first. However there are few differences covered in [OrientDB SQL dialect](#orientdb-sql-dialect).

Many SQL commands share the [[WHERE conditions|SQL-Where]]. In these examples the SQL keywords are in uppercase but OrientDB ignore the case when parses.

Bear in mind that field names are case-sensitive. If you have a class <code>MyClass</code> with a field named <code>id</code>, then the SQL statement
```sql
SELECT FROM MyClass WHERE ID = 1
```
will always return an empty result set. For the class names, case sensitivity doesn't hold so you can write them in any case.

- [[SQL expression syntax|SQL-Where]] - [[Operators|SQL-Where#operators]] - [[Functions|SQL-Where#functions]]
- [[Select|SQL-Query]] used as command and for queries
- [[Traverse|SQL-Traverse]] to cross records by relationships
- [[Insert|SQL-Insert]] to insert new records
- [[Update|SQL-Update]] to update one or more records
- [[Delete|SQL-Delete]] to delete one or more records
- [[Create Vertex|SQL-Create-Vertex]] and [[Create Edge|SQL-Create-Edge]] to work with graphs
- [[Truncate Class|SQL-Truncate-Class]], [[Truncate Cluster|SQL-Truncate-Cluster]], [[Truncate Record|SQL-Truncate-Record]]
- [[Grant|SQL-Grant]] and [[Revoke|SQL-Revoke]]
- [[Create Class|SQL-Create-Class]], [[Alter Class|SQL-Alter-Class]], [Drop Class](SQLRemoveClass), [[Create Property|SQL-Create-Property]], [[Alter Property|SQL-Alter-Property]], [Drop Property](SQLRemoveProperty)
- [[Create Index|SQL-Create-Index]], [[Rebuild Index|SQL-Rebuild-Index]], [Drop Index](SQLRemoveIndex)
- [[Create Link|SQL-Create-Link]]
- [[Find References|SQL-Find-References]]
- [[Alter Database|SQL-Alter-Database]], [[Alter Cluster|SQL-Alter-Cluster]]
- [[Pagination]]
- [[Syntax|SQL-Syntax]]

## OrientDB SQL dialect

OrientDB supports SQL as query language with some differences with the standard one. We decided to avoid creating Yet-Another-Query-Language, but rather start from the famous SQL and apply some extensions to work with graphs. This is because all the developers already knows SQL.

If you want learn SQL use the many online courses like:
- [Online course Introduction to Databases by Jennifer Widom from Stanford university](https://class.coursera.org/db)
- [Introduction to SQL at W3 Schools](http://www.w3schools.com/sql/sql_intro.asp)
- [SQLCourse.com](http://www.sqlcourse2.com/intro2.html)
- [YouTube chanel Basic SQL Training by Joey Blue](http://www.youtube.com/playlist?list=PLD20298E653A970F8)

Or order any book like [those](http://www.amazon.com/s/ref=nb_sb_noss/189-0251150-4407173?url=search-alias%3Daps&field-keywords=sql)

## JOINs
The most important difference between a Graph Database and a Relational Database is the missing of JOINs to cross a relationship in favor of direct LINK.

For this reason the classic JOIN syntax is not supported. OrientDB has the "dot notation" that use the dot (.) to cross the links. Example 1:
```sql
select *
from Employee A, City B
where A.city = B.id
and B.name = 'Rome'
```
In OrientDB becomes:
```sql
select * from Employee where city.name = 'Rome'
```
Much simpler, shorter and powerful! Imagine when you have multiple JOINs the OrientDB equivalent will be shorter yet. Example 2:
```sql
select *
from Employee A, City B, Country C,
where A.city = B.id
and B.country = C.id
and C.name = 'Italy'
```
In OrientDB becomes:
```sql
select * from Employee where city.country.name = 'Italy'
```

## Projections
In SQL projections are mandatory and you can use the star character (*) to include all the fields. OrientDB supports also the absence of any projections. This means you want the entire record. Example:
```sql
select * from Customer
```
In OrientDB works also as:
```sql
select from Customer
```

## DISTINCT
OrientDB supports DISTINCT not as keyword but as function, so if your query is:
```sql
select DISTINCT name from City
```
You've to change in:
```sql
select DISTINCT(name) from City
```

## HAVING

OrientDB has not HAVING keyword, but with a nested query it's easy to get the same result. Example in standard SQL:
```SQL
select city, sum(salary) as salary
from Employee
group by city
having salary > 0
```

This group all the salaries by city extracting the result of aggregates with the total salary bigger than 1,000 dollars. In OrientDB the HAVING conditions go in the containing select:

```SQL
select (
    select city, sum(salary) as salary
    from Employee
    group by city
) where salary > 0
```

## Select from multiple target

OrientDB allows only one class (like table) as target, so if you want to select from 2 classes you've to execute 2 sub queries and join them with the UNION function:
```sql
select from E, V
```
In OrientDB is:
```sql
select expand( $c ) let $a = ( select from E ), $b = ( select from V ), $c = union( $a, $b )
```