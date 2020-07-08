## Table of Contents

- 3.1.1 - 8 July 2020
- 3.1.0 - 1 June 2020
- 3.1.0-beta1 - 25 october 2019

## 3.1.1 - 8 July 2020

### Changes

#### Core

- Fix concurrency issues with security cache 
- Fix IMPORT from 3.0.x to 3.1.x
- Fix race usage of unique field in tx [issue #9281](https://github.com/orientechnologies/orientdb/issues/9281)
- Fix import so that only records which exist in database before import are over written.
- Broken files are detected in DWL during restore
- Out of bounds error was fixed in DWL
- Fix detection of memory cgroups
- Performance statistic monitoring was removed because were not completed and out of date [Issue #9169](https://github.com/orientechnologies/orientdb/issues/9169)
- Add implementation for automatic close for idle sockets
- remove use of ODocumentSerializable from global properties
- fixed wrong usage of mutable schema in place where immutable is available
- Fix binary version of config properties
- Fix StringIndexOutOfBoundsException 
- Fix data flush in background and system stuck
- Fix usage of ZFS
- In cache entries atomic fields replaced by atomic field updaters
- fixed global config dump issue introduced in 3.1

#### SQL

- Fix usage of `$matched` in MATCH statements
- Fix count(*) with LIMIT
- Added interval() function
- Improve TIMEOUT on SELECT


#### Lucene

- Fixed NPE when passing any "bad value" to spatial funcitons

#### Distributed

- add configuration for disable automatic creation of cluster when new node joins

## 3.1.0 - 1 June 2020

Official 3.1 release, see [What's New](https://orientdb.com/docs/3.1.x/release/3.1/What-is-new-in-OrientDB-3.1.html)

## 3.1.0-beta1 - 25 october 2019

### New features

#### Predicate Security

- predicate-based record-level security
- predicate-based property-level security

[http://orientdb.com/docs/3.1.x/security/Database-Security.html#predicate-security](http://orientdb.com/docs/3.1.x/security/Database-Security.html#predicate-security)




## 3.1.0-M3 - 2 July 2019

### New features

#### Enhanced db encryption

## 3.1.0-M2 - 5 October 2018

### New features

#### Materialized Views

#### Pessimistic Locking

#### Enhanced Sequences
