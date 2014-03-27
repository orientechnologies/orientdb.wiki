**RidBag** is a data structure that manages multiple RIDs. It is a collection without order that could contain duplication. Actually the bag (or multi-set) is similar to set, but could hold several instances of the same object.

**RidBag** is designed to efficiently manage edges in graph database, however it could be used directly in document level. 

## Why it doesn't implement java java.util.Collection
The first goal of RidBag is to be able efficiently manage billions of entries. In the same time it should be possible to use such collection in the remote. The main restriction of such case is amount of data that should be sent over the network.

Some of the methods of `java.util.Collection` is really hard to efficiently implement for such case, when most of them are not required for relationship management.

#How it works
RidBag has 2 modes:
+ **Embedded** - has list-like representation and serialize its content right in document
+ **Tree-based** - uses external tree-based data structure to manages its content. Has some overhead over embedded one, but much more efficient for many records.

By default newly created RidBags are embedded and they are automatically converted to tree-based after reaching a threshold. 

#Configuration
RidBag could be configured with OGlobalConfiguration.



#Serialization
> NOTE: This topic is rather for contributors or driver developers. OrietnDB users don't have to care about its serialization
