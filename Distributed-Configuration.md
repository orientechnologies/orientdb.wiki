# orientdb-dserver-config.xml

## Database configuration

To enable the clustering between nodes, add and enable the **OHazelcastPlugin**. Below an example of configuration.

Example in **orientdb-cserver-config.xml** file:
```xml
    <orient-server>
      <handlers>
	<handler class="com.orientechnologies.orient.server.hazelcast.OHazelcastPlugin">
	  <parameters>
	    <!-- <parameter name="alias" value="europe1" /> -->
	    <parameter name="enabled" value="true" />
	    <parameter name="configuration.db.default" value="${ORIENTDB_HOME}/config/default-distributed-db-config.json" />
	    <parameter name="configuration.hazelcast" value="${ORIENTDB_HOME}/config/hazelcast.xml" />
	    <parameter name="alignment.startup" value="true" />
	    <parameter name="alignment.timer" value="120000" />
	    <parameter name="conflict.resolver.impl" value="com.orientechnologies.orient.server.distributed.conflict.ODefaultReplicationConflictResolver" />
	  </parameters>
	</handler>
      </handlers>
    </orient-server>
```
Where:
- **<code>&lt;enabled&gt;</code>** to enable or disable the plugin. Can be **<code>true</code>** or **<code>false</code>**
- **<code>&lt;alias&gt;</code>**, optionsl, is the node's alias. If the alias is not specified, then <code>&lt;ip-address&gt;:&lt;port&gt;</code> will be taken, i.e. **<code>192.168.0.100:2424</code>**. Use this to assign a name that makes sense like "europe1" to the first european node.
- **<code>&lt;configuration.db.default&gt;</code>** specifies the Hazelcast's default configuration file
- **<code>&lt;alignment.startup&gt;</code>** Tells if the server must start to align on startup
- **<code>&lt;alignment.timer&gt;</code>** Timer in ms to check the alignment status of cluster nodes
- **<code>&lt;conflict.resolver.impl&gt;</code>** Java class responsible to resolve conflicts against records updates on different clusters at the same time. Default is "com.orientechnologies.orient.server.distributed.conflict.ODefaultReplicationConflictResolver" but you can plug your own

## Node configuration

The configuration can be set per single node. Use '<code>**</code>' to specify default configuration. Each server node can configure the behavior for clusters and classes. Syntax:
```xml
    <node-id> : {
      'defaultCluster' : <default-cluster-id>|<default-cluster-name>,
      'clusters' : { },
      'classes' : { }
    }
```
Where:
- **<code>&lt;node-id&gt;</code>** is the node's id. If the alias is not specified, then <code>&lt;ip-address&gt;:&lt;port&gt;</code> will be taken, i.e. **<code>192.168.0.100:2424</code>**
- **<code>&lt;default-cluster-id&gt;</code>** is the cluster's id
- **<code>&lt;default-cluster-name&gt;</code>** is the cluster's name as string

## Record cluster configuration

The record cluster configuration specifies how to replicate a record cluster. Syntax:
```xml
    <node-id> : {
      'clusters' : {
        <cluster-name> : { 
          'synchronization' : true|false,
          'operations' : {
            <op-name> : { 'direction' : <direction>, 'mode' : <mode> },
          },
          'offlineMaxBuffer' : <offline-max-buffer>
        }
      }
    }
```
Where:
- **<code>&lt;cluster-name&gt;</code>** is the cluster's name as string
- **<code>&lt;op-name</code>** can be:
   - **<code>create</code>** for creation
   - **<code>read</code>** for read by other nodes
   - **<code>update</code>** for update
   - **<code>delete</code>** for deletion
- **<code>&lt;direction&gt;</code>** can be:
   - <code>**'in'**</code>: if the operation can be executed on incoming requests from other nodes
   - <code>**'out'**</code>: if the operation can be executed on outgoing requests against other nodes
   - <code>**'in-out'**</code>: for both above
- **<code>&lt;mode&gt;</code>** is the execution mode and can be:
   - **<code>synchronous</code>** when the requester (the client) waits until the execution is completed. This assure the data is physically persisted in multiple places when the client receives the ACK. In case of error a conflict will be created.
   - **<code>asynchronous</code>** to don't wait for the replication because will be executed in background. In case of error a conflict will be created.
   - **<code>fire_and_forget</code>** to don't wait for the replication because will be executed in background forgetting the result. In case of error a conflict will NOT be created.
- **<code>&lt;offline-max-buffer&gt;</code>** is the maximum size of log file before marking the cluster as unaligned and therefore requiring a manual synchronization

The default cluster configuration is:
```json
    '*' : {
      'operations' : {
        'create' : { 'direction' : 'in-out', 'mode' : 'synchronous' },
        'read'   : { 'direction' : 'in' },
        'update' : { 'direction' : 'in-out', 'mode' : 'synchronous' },
        'delete' : { 'direction' : 'in-out', 'mode' : 'synchronous' }
      },
      'synchronization' : true, 
      'offlineMaxBuffer' : 1000000
    }
```

## Record class configuration

The record class configuration specifies how to replicate a class. Syntax:
```json
    <node-id> : {
      'classes' : {
        <class-name> : {
          'defaultCluster' : <default-cluster> }
        }
      }
    }
```
Where:
- **<code>&lt;class-name&gt;</code>** is the class's name as string
- **<code>&lt;default-cluster&gt;</code>** is the default cluster for the class.

## Real world example

```json
    {
      'servers' : {
    
        '*' : {
          'clusters' : {
            '*' : { 
              'synchronization' : true,
              'operations' : {
                'create' : { 'direction' : 'in-out', 'mode' : 'synchronous' },
                'read'   : { 'direction' : 'in',     'mode' : 'synchronous' },
                'update' : { 'direction' : 'in-out', 'mode' : 'synchronous' },
                'delete' : { 'direction' : 'in-out', 'mode' : 'synchronous' }
              }
            },
            'mode' : 'synch', 'offlineMaxBuffer' : 1000000 },
            'internal' : { 'synchronization' : false },
            'index' : { 'synchronization' : false }
          },
          'classes': {}
        },
    
        'china' : {
          'defaultCluster' : 2,
          'clusters' : {
            'customer-china' : {
              'operations' : {
                'create' : { 'direction' : 'out', 'mode' : 'asynchronous' }
              }
            },
            'invoice-china' : {
              'operations' : {
                'create' : { 'direction' : 'out', 'mode' : 'asynchronous' }
              }
            },
          },
          'classes' : {
            'customer' : { 'defaultCluster' : 'customer-china' },
            'invoice' : { 'defaultCluster' : 'invoice-china' }
          },
        },
    
        'europe' : {
          'defaultCluster' : 'default-2',
          'clusters' : {
            'customer-europe' : {
              'operations' : {
                'create' : { 'direction' : 'out', 'mode' : 'asynchronous' }
              }
            },
            'invoice-europe' : {
              'operations' : {
                'create' : { 'direction' : 'out', 'mode' : 'asynchronous' }
              }
            },
          },
          'classes' : {
            'customer' : { 'defaultCluster' : 'customer-europe' },
            'invoice' : { 'defaultCluster' : 'invoice-europe' }
          }
        }
      }
    }
```

## Distributed 2nd Level cache

To enable the 2nd level cache using the distributed intra-JVM cache, set the <code>cache.level2.impl</code> parameter to <code>com.orientechnologies.orient.server.hazelcast.OHazelcastCache</code>.

Note that this will slow down massive insertion but will improve query and lookup operations.

Example in **orientdb-cserver-config.xml** file:
```xml
    ...
    <properties>
      <!-- Uses the Hazelcast distributed cache as 2nd level cache -->
      <entry name="cache.level2.impl" value="com.orientechnologies.orient.server.hazelcast.OHazelcastCache" />
    </properties>
```

# Hazelcast configuration

A OrientDB cluster is composed by two or multiple servers that are the **nodes** of the cluster. All the server nodes that want to be part of the same cluster must to define the same group. By default "orientdb" is the group name. Look at the <code>hazelcast.xml</code> file below:
```xml
    <group>
      <name>orientdb</name>
      <password>orientdb</password>
    </group>
```
*NOTE: Change the name and password of the group to prevent external nodes from joining it!*

# Misc

## Load balancing

The simplest and most powerful way to achieve load balancing seems to use some hidden (to some) properties of DNS. The trick is to create a TXT record listing the servers.

The format is:
```
v=opf<version> (s=<hostname[:<port>]> )*
```

Example of TXT record for domain **test.nuvolabase.com**:
```
v=opf1 s=s1.nuvolabase.com s=s2.nuvolabase.com:3434
```

In this way if you open a database against the URL <code>remote:test.nuvolabase.com/demo</code> the OrientDB client library will try to connect to the address **s1.nuvolabase.com** port 2424. If the connection fails, then the next address **s2.nuvolabase.com** port 3434 is tried.