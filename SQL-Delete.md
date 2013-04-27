# SQL Delete

The **SQL Delete** command deletes one or more records from the database. The set of records involved are taken by the [[WHERE|SQL-Where]] clause.

_NOTE: Don't use SQL DELETE to remove Vertices or Edges but use the DELETE VERTEX and DELETE EDGE commands that assure the integrity of the graph._

## Syntax

```sql
DELETE FROM <Class>|cluster:<cluster>|index:<index> 
[<Condition>*](WHERE) 
[BY <Fields>* [ASC|DESC](ORDER)*] 
[<MaxRecords>](LIMIT)
```


The [[WHERE|SQL-Where]] clause is common to the other SQL commands.

## Examples

Delete all the records with surname equals to 'unknown' ignoring the case:

```java
    delete from Profile where surname.toLowerCase() = 'unknown'
```


To know more about other SQL commands look at [[SQL commands|SQL]].
