**RidBag** is a data structure that manages multiple RIDs. It is a collection without an order that could contain duplication. Actually the bag (or multi-set) is similar to set, but could hold several instances of the same object.

**RidBag** is designed to efficiently manage edges in graph database, however it could be used directly in document level. 

## Why it doesn't implement java java.util.Collection
The first goal of RidBag is to be able efficiently manage billions of entries. In the same time it should be possible to use such collection in the remote. The main restriction of such case is amount of data that should be sent over the network.

Some of the methods of `java.util.Collection` is really hard to efficiently implement for such case, when most of them are not required for relationship management.

#How it works
RidBag has 2 modes:
+ **Embedded** - has list-like representation and serialize its content right in document
+ **Tree-based** - uses external tree-based data structure to manages its content. Has some overhead over embedded one, but much more efficient for many records.

By default newly created RidBags are embedded and they are automatically converted to tree-based after reaching a threshold. 
The automatic conversion in opposite direction is disabled by default due to an issues in remote mode. However you can use it if you are using OrientDB embedded and don't use remote connections. 

The conversion is **always** done on server and never on client. Firstly it allows to avoid a lot of issues related to simultaneous conversions. Secondly it allows to simplify the clients.

#Configuration
RidBag could be configured with OGlobalConfiguration.
+ `RID_BAG_EMBEDDED_TO_SBTREEBONSAI_THRESHOLD` (`ridBag.embeddedToSbtreeBonsaiThreshold`) - The threshold of LINKBAG conversion to sbtree-based implementation. _Default value: 80_.
+ `RID_BAG_SBTREEBONSAI_TO_EMBEDDED_THRESHOLD` (`ridBag.sbtreeBonsaiToEmbeddedToThreshold`) - The threshold of LINKBAG conversion to embedded implementation. _Disabled by default_.

#Interaction with remote clients
> NOTE: This topic is rather for contributors or driver developers. OrientDB users don't have to care about bag internals.

As been said rid bag could be represented in two ways: _embedded_ and _tree-based_. The first implementation serializes its entries right into stream of its owner. The second one serializes only a special pointer to an external data structure.

In the same time the server could automatically convert the bag from embedded to tree-based during save/commit. So client should be aware of such conversion because it can hold an instance of rid bag. 

To "listen" for such changes client should assign a temporary collection id to bag.

The flow of save/commit commands:
```
             Client                                                         Server
               |                                                              |
               V                                                              |
          /---------\      Record content [that contain bag with uuid]        | 
         |           |------------------------------------------------------->|
         |   Send    |                                                        | Convert to tree
         |  command  |                                                        | and save to disk
         | to server |   Response with changes (A new collection pointer)     | 
         |           |<-------------------------------------------------------/
          \---------/        the target of new identity assignment  
               |                  identified by temporary id
               |
               V
 /-----------------------------\
 | Update a collection pointer |
 | to be able perform actions  |
 | with remote tree            | 
 \-----------------------------/
```


#Serialization.
> NOTE: This topic is rather for contributors or driver developers. OrietnDB users don't have to care about bag serialization

The bag is serialized in a binary format. If it is serialized into document by CSV serializer it's encoded with base64.

The format is following:
```
(config:byte)[(temp_id:uuid:optional)](content)
```
The first byte is reserved for configuration. The bits of config byte define the further structure of binary stream:
1. 1st: 1 if bag is embedded. 0 if tree-based.
2. 2nd: 1 if uuid is assigned, 0 otherwise. Used to prevent storing of UUID to disk.

If bag is embedded content has following 
```
(size:int32)(link:rid)*
```

If bag is tree based it doesn't serialize the content it serialize just a **collection pointer** that points where the tree structure is saved:
```
(fileId:long)(pageIndex:long)(pageOffset:int)(size:int)(changesSize:int)[(changes)]
```
The cached size value is also saved to stream. It don't have to be recalculated in most cases.

The _changes_ part is used by client to send changes to server. In all other cases _changesSize_ is 0
Changes structure is the following:
```
[(link:rid)(changeType:byte)(value:int)]*
```
changes could be 2 types:
- **Diff** - value defines how the number of entries is changed for specific link.
- **Absolute** - sets the number of entries of specified link. The number defined by value field. 
