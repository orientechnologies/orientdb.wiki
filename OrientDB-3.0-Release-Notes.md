## Table of Contents


- 3.0.1 - 18 May 2018
- 3.0.0 - 9 April 2018
- 3.0.0-RC1 - 18 December 2017
- 3.0.0-M2
- 3.0.0-M1


## 3.0.1 - 18 May 2018

### Bugs Fixed

TODO



## 3.0.0 - 9 April 2018

### Bugs Fixed

See https://github.com/orientechnologies/orientdb/issues?q=is%3Aissue+milestone%3A3.0.0+is%3Aclosed

### Enhancements

- Lucene upgraded to v 7.3
- Geospatial module merged to base Lucene module and with the main distribution. The license is now compatible with Apache 2.0

## 3.0.0-RC2 - 27 February 2018


### Bugs Fixed

See https://github.com/orientechnologies/orientdb/issues?q=is%3Aissue+milestone%3A3.0.0-RC2+is%3Acloseda

### Enhancements

#### SQL
- execution plans are now cached for better performance

## 3.0.0-RC1 - 18 December 2017


### Bugs Fixed

See https://github.com/orientechnologies/orientdb/issues?q=is%3Aissue+milestone%3A3.0.0-RC1+is%3Acloseda


## 3.0.0-M2

28 July 2017

### Functionality Added or Changed

#### SQL

- Added [nested projections](http://orientdb.com/docs/3.0.x/sql/SQL-Projections.html#nested-projections) as a replacement of fetch plans

#### Lucene


- New search functions with runtime configuration of query analyzer and query parser behaviour - [Issue #7155](https://github.com/orientechnologies/orientdb/issues/7155)  
- New More like this - [Issue #7408](https://github.com/orientechnologies/orientdb/issues/7408)
- Text highlight with configurable tags - [Issue #5191](https://github.com/orientechnologies/orientdb/issues/5191)
- Boost on mutlifield searches cofigurable - [Issue #5191](https://github.com/orientechnologies/orientdb/issues/5198)
- Laziness of indexes: when idle the indexes are closed - [Issue #7555](https://github.com/orientechnologies/orientdb/issues/7555)

- _EE_ Cross class search function - [Issue #5069](https://github.com/orientechnologies/orientdb/issues/5069)

#### JDBC
- Migrated to new 3.0 API, improvement in field mapping - [Issue #7347](https://github.com/orientechnologies/orientdb/issues/7347)

#### DISTRIBUTED
- Distributed module is now enabled in v M2 (it was still disabled and under review in M1)

### Bugs Fixed
 
## 3.0.0-M1

For information about what is new and what has changed in OrientDB Release 3.0-M1, please check the [Release 3.0](http://orientdb.com/docs/3.0.x/release/3.0/) page in the OrientDB documentation.