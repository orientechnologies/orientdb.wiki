SQL Methods are all the methods bundled with OrientDB [SQL engine](SQL).

## Bundled functions

### Functions by category



| Graph | Math  | Collections | Misc  |
|-------|-------|-------------|-------|
|[out()](SQL-Functions#out)|[eval()](SQL-Functions#eval)|[set()](SQL-Functions#set)|[date()](SQL-Functions#date)
|[in()](SQL-Functions#in)|[min()](SQL-Functions#min)|[map()](SQL-Functions#map)|[sysdate()](SQL-Functions#sysdate)
|[both()](SQL-Functions#both)|[max()](SQL-Functions#max)|[list()](SQL-Functions#list)|[format()](SQL-Functions#format)
|[outE()](SQL-Functions#outE)|[sum()](SQL-Functions#sum)|[difference()](SQL-Functions#difference)|[distance()](SQL-Functions#distance)
|[inE()](SQL-Functions#inE)||[first()](SQL-Functions#first)|[ifnull()](SQL-Functions#ifnull)
|[bothE()](SQL-Functions#bothE)||[intersect()](SQL-Functions#intersect)|[coalescence()](SQL-Functions#coalescence)
|[outV()](SQL-Functions#outV)|[avg()](SQL-Functions#avg)|[distinct()](SQL-Functions#distinct)|
|[inV()](SQL-Functions#inV)|[count()](SQL-Functions#count)|[expand()](SQL-Functions#expand)|
|[traversedElement()](SQL-Functions#traversedElement)||[union()](SQL-Functions#union)|
|[traversedVertex()](SQL-Functions#traversedVertex)||[flatten()](SQL-Functions#flatten)|
|[traversedEdge()](SQL-Functions#traversedEdge)||[last()](SQL-Functions#last)|
|[shortestPath()](SQL-Functions#shortestPath)|
|[dijkstra()](SQL-Functions#dijkstra)|

### Functions by name

|       |       |       |       |       |       
|-------|-------|-------|-------|-------|
|[avg()](SQL-Functions#avg)|[both()](SQL-Functions#both)|[bothE()](SQL-Functions#bothE)|[coalescence()](SQL-Functions#coalescence)|[count()](SQL-Functions#count)
|[date()](SQL-Functions#date)|[difference()](SQL-Functions#difference)|[dijkstra()](SQL-Functions#dijkstra)|[distance()](SQL-Functions#distance)|[distinct()](SQL-Functions#distinct)
|[eval()](SQL-Functions#eval)|[expand()](SQL-Functions#expand)|[format()](SQL-Functions#format)|[first()](SQL-Functions#first)|[flatten()](SQL-Functions#flatten)
|[ifnull()](SQL-Functions#ifnull)|[in()](SQL-Functions#in)|[inE()](SQL-Functions#inE)|[inV()](SQL-Functions#inV)|[intersect()](SQL-Functions#intersect)
|[list()](SQL-Functions#list)|[map()](SQL-Functions#map)|[min()](SQL-Functions#min)|[max()](SQL-Functions#max)|[out()](SQL-Functions#out)
|[outE()](SQL-Functions#outE)|[outV()](SQL-Functions#outV)|[set()](SQL-Functions#set)|[shortestPath()](SQL-Functions#shortestPath)|[sum()](SQL-Functions#sum)
|[sysdate()](SQL-Functions#sysdate)|[traversedElement()](SQL-Functions#traversedElement)|[traversedEdge()](SQL-Functions#traversedEdge)|[traversedVertex()](SQL-Functions#traversedVertex)|[union()](SQL-Functions#union)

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
