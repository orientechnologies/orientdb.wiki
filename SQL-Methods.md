SQL Methods are all the methods bundled with OrientDB [SQL engine](SQL).

## Bundled functions

### Functions by category

### Functions by name

|       |       |       |       |       |       
|-------|-------|-------|-------|-------|
|[hash()](SQL-Methods#hash)|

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
