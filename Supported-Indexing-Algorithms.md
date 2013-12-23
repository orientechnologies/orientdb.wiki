
## SBTree index

This index is based on B-Tree index with several optimizations related to data insertion and range queries.
As any other tree based indexes they have log(N) complexity but base of this logarithm is about 500.

There is issue about replacement of B-Tree based index by COLA Tree based index to avoid slowdown introduced by random I/O operations https://github.com/orientechnologies/orientdb/issues/1756

## Hash index

Hash index allows to perform index read operations for 1 I/O operation, and index write for 3 I/O operations as maximum.
Hash index algorithm is based on extendible hashing [extendible hasing](http://en.wikipedia.org/wiki/Extendible_hashing) algorithm.
Hash index does not support range queries but noticeable faster (about 2 times on 10M records) than SBTree index.

There is issue about enhancement of hash index to avoid slowdown introduced by random I/O operations using LSM Tree aproaches https://github.com/orientechnologies/orientdb/issues/1757

## Index RID Set

Is sbtree index in nutshell but is changed to store many index instances inside of single file.