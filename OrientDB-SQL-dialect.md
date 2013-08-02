OrientDB supports SQL as query language with some differences with the standard one.

## JOINs
The most important difference between a Graph Database and a Relational Database is the missing of JOINs to cross a relationship in favor of direct LINK.

For this reason the classic JOIN syntax is not supported. OrientDB has the "dot notation" that use the dot (.) to cross the links. Example 1:

    select *
    from Employee A, City B
    where A.city = B.id
    and B.name = 'Rome'

In OrientDB becomes:

    select * from Employee where city.name = 'Rome'

Much simpler, shorter and powerful! Imagine when you have multiple JOINs the OrientDB equivalent will be shorter yet. Example 2:

    select *
    from Employee A, City B, Country C,
    where A.city = B.id
    and B.country = C.id
    and C.name = 'Italy'

In OrientDB becomes:

    select * from Employee where city.country.name = 'Italy'

## DISTINCT
OrientDB supports DISTINCT not as keyword but as function, so if your query is:

    select DISTINCT name from City

You've to change in:

    select DISTINCT( name ) from City

