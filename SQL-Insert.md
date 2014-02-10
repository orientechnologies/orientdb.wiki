The **SQL Insert** command creates a new record into the database. Records can be schema-less.

## Syntax

```sql
INSERT INTO [class:]<class>|cluster:<cluster>|index:<index>
  [(<field>[,]*) VALUES (<expression>[,]*)[,]*]|[SET <field> = <expression>|<sub-command>[,]*]|CONTENT {<JSON>}
```

## Examples

### Insert a new record with name 'Jay' and surname 'Miner'

```java
    insert into Profile (name, surname) values ('Jay', 'Miner' )
```

```java
    insert into Profile SET name = 'Jay', surname = 'Miner'
```

### Insert a new record of type Profile but in a different cluster than the default one

```java
    insert into Profile cluster profile_recent (name, surname) values ('Jay', 'Miner' )
```

```java
    insert into Profile cluster profile_recent set name = 'Jay', surname = 'Miner'
```

### Insert several records at the same time

```java
    insert into Profile(name,surname) VALUES ('Jay','Miner'),('Frank','Hermier),('Emily','Saut')
```

### Insert a new record adding a relationship

```java
    insert into Employee (name, boss) values ('jack', #11:99 )
```

```java
    insert into Employee SET name = 'jack', boss = #11:99
```


### Insert a new record adding a collection of relationship

```java
    insert into Profile (name, friends) values ('Luca', [#10:3, #10:4] )
```

```java
    insert into Profile SET name = 'Luca', friends =  [#10:3, #10:4]
```

### Sub-selects

```java
    insert into Diver SET name = 'Luca', buddy = (select from Diver where name = 'Marko')
```

### Sub-inserts

```java
    insert into Diver SET name = 'Luca', buddy = (insert into Diver name = 'Marko')
```

### Insert in a different cluster

This inserts a new document in the cluster 'asiaemployee':
```java
    insert into cluster:asiaemployee (name) values ('Mattew')
```

But note that the document will have no class assigned. To create a document of a certain class but in a different cluster than the default one use:

```java
    insert into cluster:asiaemployee (@class, content) values('employee', 'Mattew')
```

That will insert the document of type 'employee' in the cluster 'asiaemployee'.

### Insert a new record adding an embedded document

```java
    insert into Profile (name, address) values ('Luca', { "@type" : "d", "street" : "Melrose Avenue", "@version" : 0 } )
```

To know more about other SQL commands look at [[SQL commands|SQL]].