# Comparison between GraphDB products

<wiki:toc max_depth="4" />
# Introduction

This is a comparison page between GraphDB projects. To know more about the comparison of DocumentDBs look at this [[comparison|DocumentDB-Comparison]].

We want to keep it always updated with the new products and more features in the matrix. If any information about any product is not updated or wrong, please change it if you've the permissions or send an email to any contributors with the link of the source of the right information.

# Feature matrix

<table>
  <tr><th>Feature</th><th>OrientDB</th><th>Neo4j</th><th>DEX</th><th>InfiniteGraph</th></tr>
  <tr><td>Release</td><td>1.0-SNAPSHOT</td><td>1.7M03</td><td>4.5.1</td><td>2.1</td></tr>
  <tr><td>Product Web Site</td><td>http://www.orientdb.org</td><td>http://www.neo4j.org</td><td>http://www.sparsity-technologies.com/dex</td><td>http://objectivity.com/INFINITEGRAPH</td></tr>
  <tr><td>License</td><td>[Open Source Apache 2](http://www.apache.org/licenses/LICENSE-2.0.html)</td><td>[Open Source GPL](http://www.gnu.org/licenses/gpl-3.0.html), [Open Source AGPL](http://www.gnu.org/licenses/agpl-3.0.html) and [Commercial](http://neotechnology.com/products/licensing-guide)</td><td>Commercial</td><td>[Commercial](http://objectivity.com/support)</td></tr>
  <tr><td>Query languages</td><td>[[Extended SQL|SQL]], [Gremlin](https://github.com/tinkerpop/gremlin/wiki)</td><td>[Cypher](http://docs.neo4j.org/chunked/1.4/cypher-query-lang.html) [Gremlin](https://github.com/tinkerpop/gremlin/wiki)</td><td>Not available, only via [API](http://www.sparsity-technologies.com/downloads/javadoc/overview-summary.html#query)</td><td>[Gremlin](https://github.com/tinkerpop/gremlin/wiki), Java API</td></tr>
  <tr><td>Transaction support</td><td>http://orientdb.org/images/ok.png  [ACID](http://en.wikipedia.org/wiki/ACID)</td><td>http://orientdb.org/images/ok.png  [ACID](http://en.wikipedia.org/wiki/ACID)</td><td>http://orientdb.org/images/no.png</td><td>http://orientdb.org/images/ok.png  [ACID](http://en.wikipedia.org/wiki/ACID)</td></tr>
  <tr><td>Protocols</td><td>Embedded via Java API, remote as [[Binary|Network-Binary-Protocol]] and [REST](OrientDB_REST)</td><td>Embedded via Java API and remote via REST</td><td>?</td><td>Embedded via Java API, Remote database access via TCP</td></tr>
  <tr><td>Replication</td><td>Multi-Master</td><td>Master-Slave</td><td>No</td><td>http://orientdb.org/images/no.png</td></tr>
  <tr><td>Custom types</td><td>http://orientdb.org/images/ok.png [[Supports custom types and polymorphism|Graph-Database-Raw#polymorphism_and_custom_types]]</td><td>http://orientdb.org/images/no.png</td><td>http://orientdb.org/images/no.png</td><td>http://orientdb.org/images/ok.png Supports custom types and polymorphism</td></tr>
  <tr><td>Self loops</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td></tr>
</table>


# Blueprints support

The products below all support the [TinkerPop Blueprints API](https://github.com/tinkerpop/blueprints/wiki/) at different level of compliance. Below the supported ones. As you can see OrientDB is the most compliant implementation of [TinkerPop](http://www.tinkerpop.com) Blueprints!
<table><tbody>
  <tr><th>Feature</th><th>OrientDB</th><th>Neo4j</th><th>DEX</th><th>InfiniteGraph</th></tr>
  <tr><td> Release </td><td> 1.0-SNAPSHOT </td><td> 1.7M03</td><td> 4.5.1 </td><td> 2.1 </td></tr>
  <tr><td>Product Web Site</td><td>http://www.orientdb.org</td><td>http://www.neo4j.org</td><td>http://www.sparsity-technologies.com/dex</td><td>http://objectivity.com/INFINITEGRAPH</td></tr>
  <tr><td>Implementation details</td><td>[OrientDB impl](https://github.com/tinkerpop/blueprints/wiki/OrientDB-Implementation)</td><td>[Neo4j impl](https://github.com/tinkerpop/blueprints/wiki/Neo4j-Implementation)</td><td>[DEX impl](https://github.com/tinkerpop/blueprints/wiki/Dex-Implementation)</td><td>[InfiniteGraph impl](https://github.com/tinkerpop/blueprints/wiki/InfiniteGraph-Implementation) [Known limitations](http://wiki.infinitegraph.com/2.1/w/index.php?title=Understanding_InfiniteGraph_Blueprints_Capabilities_and_Limitations)</td></tr>
  <tr><td>allowsDuplicateEdges</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
  <tr><td>allowsSelfLoops</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
  <tr><td>isPersistent</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
  <tr><td>supportsVertexIteration</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
  <tr><td>supportsEdgeIteration</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
  <tr><td>supportsVertexIndex</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/no.png</td><td>?</td></tr>
  <tr><td>supportsEdgeIndex</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/no.png</td><td>?</td></tr>
  <tr><td>ignoresSuppliedIds</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
  <tr><td>supportsTransactions</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/no.png</td><td>?</td></tr>
  <tr><td>allowSerializableObjectProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/no.png</td><td>http://orientdb.org/images/no.png</td><td>?</td></tr>
  <tr><td>allowBooleanProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
  <tr><td>allowDoubleProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
  <tr><td>allowFloatProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
  <tr><td>allowIntegerProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
  <tr><td>allowPrimitiveArrayProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/no.png</td><td>?</td></tr>
  <tr><td>allowUniformListProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/no.png</td><td>?</td></tr>
  <tr><td>allowMixedListProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/no.png</td><td>http://orientdb.org/images/no.png</td><td>?</td></tr>
  <tr><td>allowLongProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/no.png</td><td>?</td></tr>
  <tr><td>allowMapProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/no.png</td><td>http://orientdb.org/images/no.png</td><td>?</td></tr>
  <tr><td>allowStringProperty</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>http://orientdb.org/images/ok.png</td><td>?</td></tr>
</tbody></table>

# Micro benchmark

The table below reports the time to complete the [Blueprints Test Suite](https://github.com/tinkerpop/blueprints/wiki/Property-Graph-Model-Test-Suite). This is **not a benchmark between GraphDBs** and unfortunately doesn't exist a public benchmark shared by all the vendors :-(

So this table is just to give an idea about the performance of each implementation in every single module it supports. The support is based on the compliance level reported in the table [above](#Blueprints_support). For the test default settings were used. To run these tests on your own machine follow these [simple instructions](#Run_the_tests).

Lower means faster. In **bold** the fastest implementation for each module.

<table>
  <tr><th>Module</th><th>OrientDB</th><th>Neo4j</th><th>DEX</th><th>InfiniteGraph</th></tr>
  <tr><td>Release</td><td>1.0-SNAPSHOT</td><td>1.7M03</td><td>4.5.1</td><td>2.1</td></tr>
  <tr><td>Product Web Site</td><td>http://www.orientdb.org</td><td>http://www.neo4j.org</td><td>http://www.sparsity-technologies.com/dex</td><td>http://objectivity.com/INFINITEGRAPH</td></tr>
  <tr><td>VertexTestSuite</td><td>11,628.98</td><td>30,535.02</td><td>**4,686.65**</td><td>?</td></tr>
  <tr><td>EdgeTestSuite</td><td>**7,712.06**</td><td>41,206.89</td><td>58,671.90</td><td>?</td></tr>
  <tr><td>GraphTestSuite</td><td>9,073.09</td><td>55,102.35</td><td>**7,428.25**</td><td>?</td></tr>
  <tr><td>IndexableGraphTestSuite</td><td>4,620.61</td><td>11,299.02</td><td>**1070.75**</td><td>?</td></tr>
  <tr><td>IndexTestSuite</td><td>**2,072.23**</td><td>5,239.92</td><td>not supported</td><td>?</td></tr>
  <tr><td>AutomaticIndexTestSuite</td><td>**3,252.48**</td><td>9,402.59</td><td>not supported</td><td>?</td></tr>
  <tr><td>TransactionGraphTestSuite</td><td>**7,659.67**</td><td>22,787.29</td><td>not supported</td><td>?</td></tr>
  <tr><td>GraphMLReaderTestSuite</td><td>**4,064.23**</td><td>5,440.67</td><td>not supported</td><td>?</td></tr>
</table>

*All the tests are executed against the same HW/SW configuration: Intel i7 - 4cpu 8vcpu - 4 GB Ram - Windows 7 64bit - HD SATA 7200rpm. Similar results executed on Linux CentOS.*

## Run the tests

To run the [Blueprints Test Suite](https://github.com/tinkerpop/blueprints/wiki/Property-Graph-Model-Test-Suite) you need java6+, Apache Maven and Git. Follow these simple steps:
1. <code>&gt; git clone git://github.com/tinkerpop/blueprints.git</code>
1. <code>&gt; mvn clean install</code>
