OrientDB supports 3 kinds of indexes:
- **SBTree**, the default one is durable and transactional
- **HashIndex**, works like a HashMap so it's faster on punctual lookup (select from xxx where salary = 1000)  and consumes less resources, but you cannot use it for range queries (select from xxx where salary between 1000 and 2000) and it's neither transactional nor durable yet (waiting for [Issue #1605](https://github.com/orientechnologies/orientdb/issues/1605))
- **MVRB-Tree**, is a proprietary algorithm (Open Sourced) with the best of **B+Tree** (the most used by RDBMS and NoSQL products) and **Red-Black Tree**. This means fast insertion and update and fast lookup. It's not durable but it's transactional.

|Index type|Durable|Transactional|Range queries|Best features|
|----------|-------|-------------|-------------|-------------|
|SBTree|**YES**|**YES**|**YES**|Good mix of all|
|HashIndex|not yet|not yet|no|Super fast lookup, very light on disk|
|MVRB-Tree|no|**YES**|**YES**|In some use cases could be faster than SBTree|

## SBTree index

This index is based on B-Tree index with several optimizations related to data insertion and range queries.
As any other tree based indexes they have log(N) complexity but base of this logarithm is about 500.

There is issue about replacement of B-Tree based index by COLA Tree based index to avoid slowdown introduced by random I/O operations https://github.com/orientechnologies/orientdb/issues/1756

## Hash index

Hash index allows to perform index read operations for 1 (one) I/O operation, and index write for 3 (three) I/O operations as maximum. Hash index algorithm is based on extendible hashing [Extendible Hashing](http://en.wikipedia.org/wiki/Extendible_hashing) algorithm. Hash index does not support range queries, but it's noticeable faster (about 2 times on 10M records) than SBTree index.

_NOTE: There is issue about enhancement of hash index to avoid slowdown introduced by random I/O operations using LSM Tree approaches https://github.com/orientechnologies/orientdb/issues/1757_

## Additional indexing structures
### Index RID Set

This implementation is a fork of SBTree index, but it has been adapted to store many index instances inside of single seperate file.