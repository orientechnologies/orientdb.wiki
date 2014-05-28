OrientDB can be distributed across different servers and used in different ways to achieve the maximum of performance, scalability and robustness.

OrientDB uses the [Hazelcast Open Source project](http://www.hazelcast.com) to manage the clustering. Many of the references in this page are linked to the Hazelcast official documentation to get more information about such topic.

## Main topics
- how to manage [[Replication]] of databases
- how the requests are [[routed|Distributed-Routing]] in the cluster
- how to [[configuration the cluster|Distributed-Configuration]]

## How does it work?

### Joining a cluster

#### Auto discovering

At startup each Server Node sends an IP Multicast message in broadcast to discover if an existent cluster is available to join it. If available the Server Node will connect to it, otherwise creates a new cluster.

[[http://www.orientdb.org/images/cluster-autodiscovering.png]]

This is the default configuration contained in ```config/hazelcast.xml``` file. Below the multicast configuration fragment:

```xml
<hazelcast>
  <network>
    <port auto-increment="true">2434</port>
      <join>
        <multicast enabled="true">
          <multicast-group>235.1.1.1</multicast-group>
          <multicast-port>2434</multicast-port>
       </multicast>
     </join>
  </network>
</hazelcast>
```

If multicast is not available (typical on Cloud environments), you can use:
- [Direct IPs](http://www.hazelcast.org/docs/latest/manual/html-single/hazelcast-documentation.html#configuring-tcpip-cluster)
- [Amazon EC2 Discovering](http://www.hazelcast.org/docs/latest/manual/html-single/hazelcast-documentation.html#ec2-auto-discovery)

For more information look at [Hazelcast documentation about configuring network](http://www.hazelcast.org/docs/latest/manual/html-single/hazelcast-documentation.html#network-configuration).

#### Security

To join a cluster the Server Node has to configure the cluster group name and password in hazelcast.xml file. By default these information aren't encrypted. If you wan to encrypt all the distributed messages, configure it in hazelcast.xml file:

```xml
<hazelcast>
    ...
    <network>
        ...
        <!--
            Make sure to set enabled=true
            Make sure this configuration is exactly the same on
            all members
        -->
        <symmetric-encryption enabled="true">
            <!--
               encryption algorithm such as
               DES/ECB/PKCS5Padding,
               PBEWithMD5AndDES,
               Blowfish,
               DESede
            -->
            <algorithm>PBEWithMD5AndDES</algorithm>

            <!-- salt value to use when generating the secret key -->
            <salt>thesalt</salt>

            <!-- pass phrase to use when generating the secret key -->
            <password>thepass</password>

            <!-- iteration count to use when generating the secret key -->
            <iteration-count>19</iteration-count>
        </symmetric-encryption>
    </network>
    ...
</hazelcast>
```

All the nodes in the distributed cluster must have the same settings.

[[http://www.orientdb.org/images/cluster-security.png]]

For more information look at: [Hazelcast Encryption](http://www.hazelcast.org/docs/latest/manual/html-single/hazelcast-documentation.html#encryption).

#### Join to an existent cluster

You can have multiple OrientDB clusters in the same network, what identifies a cluster is it’s name that must be unique in the network. By default OrientDB uses "orientdb", but for security reasons change it to a different name and password. All the nodes in the distributed cluster must have the same settings.

```xml
<hazelcast>
  <group>
    <name>orientdb</name>
    <password>orientdb</password>
  </group>
</hazelcast>
```

In this case Server #2 joins the existent cluster.

[[http://www.orientdb.org/images/cluster-join.png]]

#### Multiple clusters

Multiple clusters can coexist in the same network. Clusters can't see each others because are isolated black boxes.

[[http://www.orientdb.org/images/cluster-multiple.png]]

#### Distribute the configuration to the clients

Every time a new Server Node joins or leaves the Cluster, the new Cluster configuration is broadcasted to all the connected clients. Everybody knows the cluster layout and who has a database!

[[http://www.orientdb.org/images/cluster-cfg.png]]

### Fail over management

#### When a node is unreachable

When a Server Node becomes unreachable (because it’s crashed, network problems, high load, etc.) the Cluster treats this event as if the Server Node left the cluster.

[[http://www.orientdb.org/images/cluster-crash.png]]

#### Automatic switch of servers

All the clients connected to the unreachable node will switch to another server transparently without raising errors to the Application User Application doesn’t know what is happening!

[[http://www.orientdb.org/images/cluster-clientswitch.png]]

#### Re-distribute the updated configuration again

After the Server #2 left the Cluster the updated configuration is sent again to all the connected clients.

[[http://www.orientdb.org/images/cluster-recfg.png]]

## Distributed transactions

Starting from v1.6, OrientDB supports distributed transactions. When a transaction is committed, all the updated records are sent across all the servers, so each server is responsible to commit the transaction. In case one or more nodes fail on commit, the quorum is checked. If the quorum has been respected, then the failing nodes are aligned to the winner nodes, otherwise all the nodes rollback the transaction.

What about the visibility during distributed transaction?

During the distributed transaction, in case of rollback, there could be an amount of time when the records appear changed before they are rollbacked.

## Further readings

Continue with:
- [[Replication]] of databases
- [[Distributed-Routing|Distributed-Routing]] in the cluster
- [[Distributed database configuration|Distributed-Configuration]]
