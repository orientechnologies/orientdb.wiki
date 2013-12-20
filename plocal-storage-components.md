plocal storage consists of several components each of those components use disk data through **[disk cache](plocal-storage-disk-cache)** .

Bellow is list of plocal storage components and short description of each of them:

1.  Cluster. It uses files with extensions .cpm (map between record's cluster position and real physical position) and .pcl (contains cluster data).
2. Write ahead (operation) log - it uses files with extensions .wal (content of log) and .wmr (information of times when synchronization between storage cache and disk system was performed).
3. SBTree index - It uses files with extensions .sbt.
4. Hash index - It uses files with extensions .hit .him and .hib.
5. Container for values of single entry of not unique index (Index RID Set) - It uses files with extension .irs.
6. Map between file names and file ids (used internally) - it is single file which is called name_id_map.cm .

## Cluster

Cluster is logical piece of disk space where storage stores records data.
Each cluster is split by pages. Page is single atomic unit, which is used by cluster.
Each page contains system information and records data. System information includes "magic number" and  crc32 check sum of page content.
This information is used to check storage integrity after DB crash. To start integrity check run command "check database" from console.
Each cluster has 2 sub components those are: data file and map between physical position of record in data file and cluster position.
Map between data file and physical position is a list, each entry of this list is fixed size element which is pointer to the physical position of record in data file.
Because data file is paginated this pointer consist of 2 items : page index (long value) and position of record inside page (int value), so each record pointer consumes 12 bytes.
When new record inserted new pointer is added to the map (list) so index of this pointer becomes cluster position.
List is append only data structure so if you add new record it's cluster position will be unique and will not be reused.
When you delete record page index and record position are become -1. So record pointer is become record tombstone.
You can think about record id as about uuid. It is unique and never reused.

Usually when you delete records you lose very small amount of disk space. But if it is not acceptable for you can periodically do "offline compaction" by performing database export/import.
In such case records cluster positions will be changed (tombstones will be ignored during export) and lost space will be revoked.
Despite the fact that cluster positions are changed there is a map, in form of manual hash index, between old record ids and new record ids.
You can find all entries of this map by accessing manual index with name ___exportImportRIDMap .

More detail about cluster internal can be found here.

## Write ahead (operation) log.

Write ahead log is used to restore storage data after storage crash and to perform transaction rollback.
All operations on plocal components are logged in WAL(write ahead log) before they are performed on these components.
WAL is append only data structure, you can think about it as about list of records which contains information about operations performed on storage components.
WAL content is flushed to the disk every 1 second in background thread (flush interval can be changed in storage.wal.commitTimeout configuration property), also synchronous flush will be triggered if
amount of RAM consumed by WAL log records will exceed 65Mb (can be changed in storage.wal.cacheSize configuration property).

As result if database is crashed data changes were done during 1 second interval before crash will be lost, that is trade off between performance and durability.

It is recommended to store WAL records on separate from DB content disk in such  way data I/O operations will not be interrupted by WAL I/O operations.
It can be done using following configuration property - storage.wal.path, it contains path to the folder where storage WAL files will be placed.

Indexes can work with WAL in 2 modes ROLLBACK_ONLY(default mode) and FULL. In ROLLBACK_ONLY mode only data are needed to rollback tx are stored. 
WAL records can not be used to restore index content after crash, in such case indexes are rebuild. In FULL mode indexes can be restored after DB crash without rebuild.
You can set index durability mode using index.txMode configuration property.

More detail about WAL internals can be found here.

## SBTree index

This index is based on B-Tree index whith several optimizations related to data insertion and range queries.
As any other tree based indexes they have log(N) complexity but base of this logarithm is about 500.

There is issue about replacement of B-Tree based index by COLA Tree based index to avoid slowdown introduced by random I/O operations https://github.com/orientechnologies/orientdb/issues/1756

## Hash index

Hash index allows to perform index read operations for 1 I/O operation, and index write for 3 I/O operations as maximum.
Hash index algorithm is based on extendible hashing [extendible hasing](http://en.wikipedia.org/wiki/Extendible_hashing) algorithm.
Hash index does not support range queries but noticeable faster (about 2 times on 10M records) than SBTree index.

There is issue about enhancement of hash index to avoid slowdown introduced by random I/O operations using LSM Tree aproaches https://github.com/orientechnologies/orientdb/issues/1757

## Index RID Set

Is sbtree index in nutshell but is changed to store many index instances inside of single file.