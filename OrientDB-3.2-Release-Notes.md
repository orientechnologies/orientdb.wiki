## Table of Contents

- 3.2.2 - 21 September 2021
- 3.2.1 - 8 September 2021
- 3.2.0 - 29 April 2021



## 3.2.2 - 21 September 2021

### Changes

#### Core

- Fix management of predicate security on DELETE
- Minor performance fix in listing on databases during subscribe on push notifications
- Minor fix in server users password reading
- Automatic renew token in distributed channel when close to expire
- Import: removed unused v3 approach and started using parser for brokenrids
- Fix Studio login

#### Distributed

- Removed distributed logging not needed anymore




## 3.2.1 - 8 September 2021

### Changes

#### Core

- Fix Nashorn js execution 
- Force Nashorn usage when GraalVM is disabled by config
- Many fixes to database import/export
- Refactor transaction index changes
- Reload schema after incremental restore
- Optimise predicate security checks on property validation
- Allow concurrent access to active queries stats
- Optimise OTxIndexChangesList and enable it for index tx management
- Allow binary connections without session token (disabled by default)
- Add security check on cached sequences
- Optimise record save
- Replaced micro tx with transaction in embedded noTx operations
- Removed micro transaction implementation not needed anymore
- Optimise views management
- Fix index space consumption
- Fix security checks on Class in remote
- Check that prevents restore of database in another version after crash was introduced
- Allow choice of storage cluster version via global config
- Fix StackOverflow error when adding the owner document to OTracked
- Fix OClassRemote.hashCode()
- Maximum allowed size of WAL segment has been increased.
- Fix issues #9658 #9562


#### SQL

- Fix ORDER BY with big LIMIT
- Implement DROP CLASS with parameter
- Enhance live queries to allow projections
- Implement exclude projections in SELECT
- Fix management of embedded objects on Live Query DELETE
- Fix UPDATE UPSERT with cluster as target
- Implement support for index chains in SQL with CONTAINSANY


#### HTTP

- Add Secure header to session cookie






## 3.2.0 - 29 April 2021

### Changes

See [What's New](https://orientdb.org/docs/3.2.x/release/3.2/What-is-new-in-OrientDB-3.2.html)
