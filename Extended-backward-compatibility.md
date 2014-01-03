## Warning! This page related to part that is not implemented yet

Onrush of OrientDb and ease of use is a key concepts of OrientDb

Basic approach to migration is [export](https://github.com/orientechnologies/orientdb/wiki/Console-Command-Export)-[import](https://github.com/orientechnologies/orientdb/wiki/Console-Command-Import) database. However this way may be time consuming and not transparent for db users.

To achieve better user experience OrientDb provides easier and more efficient way for migration to newer DB version. It consist of two steps:

1. Upgrading of OrientDb libraries. Replace jars in classpath with more recent version.
2. Upgrade binary storage structure. Run upgrade task (through console or API call). 

## Exceptions
It is really hard to maintain code base that supports binary formats of all times.

That's why OrientDb team may drop compatibility with major release before previous. It means you can migrate between any 2.x and 3.x releases, but not between 2.x and 4.x. So for example to upgrade from 1.5.1 to 3.2 you have to perform migration in 2 steps.

1. Upgrade to one of 2.x releases (e.g. 2.0)
2. Upgrade to 3.2

# Design
This section provides detailed description of approach that is used for implementation of points listed above.
The database has various persistence components, such as:
+ Index engines
+ Stream serializers
+ Data clusters
+ Write-ahead log


## Compatibility of binary storage structure
All components that works with binary representation has version. When binary structure is changed due to implementation of new feature or bug fixing, current implementation is copied to new class and version is incremented. Old classes are left untouchable. 
The version of component are stored to disk.

Before some data structure is loaded from disk version of component is read and corresponding implementation is chosen. We keep all implementations of component, so the system always able to pick necessary one.

## Upgrading binary storage structure

New migration task is created whenever binary structure of any db component is changed. This task can be executed for database upgrade to the last version.
Such incremental tasks are better then usage of standard approach to upgrade database structure by export/import. Firstly, it is much easier for user just run task when upgrade is needed. Secondly for minor upgrades it obviously will be much faster that exporting whole database and then import it back.

Migration tasks are placed in com.orientechnologies.migration package and implement OMigration interface.
OUpgradeExecutor is a component that pick migration tasks and execute them sequentially when upgrade task is performed.

Every migration task has timestamp that define order of task applying. Storage metadata also contains timestamp of the last applied migration. Thus OUpgradeExecutor is able to determine what migration tasks should be applied to specified storage.

## Keep code base clear

As mentioned earlier, it is really hard to maintain all variety of component implementations. That's why old classes may be dropped.
Every major release all migration tasks and old component implementation, which related to release before previous one, is dropped.