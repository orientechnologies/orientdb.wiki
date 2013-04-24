# Orient Database Benchmarks

<wiki:toc max_depth="4" />

# Introduction

Hey, I know. These are <b>micro benchmarks</b> and can't be taken as unique meter to compare products. However it's an index of the speed of the engine. Take it for what it is!

The tests aim to demonstrate the performance of all Database types.

All the speed test cases are located under the source folder: [trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed](http://code.google.com/p/orient/source/browse/#svn/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed)

# Scenario

1 DELL Notebook model XPS M1530 with Intel(r) Core Duo T7700 2.40Ghz, 3 GB RAM and HD 5.400rpm, O.S. MS Windows Vista, JRE 1.6.0_20

JRE Startup configuration: <code>-server -XX:+UseParallelGC -XX:+AggressiveOpts -XX:CompileThreshold=200</code>

*NOTE: After some comparison with similar HW I found that OrientDB runs better on Windows and MacOsX systems. Linux seems to be slower than others because of EXT3 file system (EXT4 is much more slower again!) and maybe the JVM implementation even if it's the same release on the other systems*

## Massive insert of records

This test inserts <b>1,000,000</b> (one million) of records.

### Comparison between local, remote and distributed

<img src="http://chart.apis.google.com/chart?chxt=x,y&chtt=Time+distribution+of+insertion+for+one+million+of+records&cht=lc&chxt=x,y&chxl=&chs=850x350&chd=t:334,165,194,118,279,110,255,112,238,109|370,186,230,150,296,106,107,420,103,351|1209,334,338,364,351,344,340,342,382,566|1209,334,338,364,351,344,340,342,382,566|9425,7067,7205,7072,7251,7492,7166,7904,7850,7379|446,198,186,222,306,262,303,291,269,10747&chco=AB2010,FF0000,FF0000,0000FF,ff9900,FA3455,543454&chds=0,11000&chl=100%2C00|200%2C000|300%2C000|400%2C000|500%2C000|600%2C000|700%2C000|800%2C000|900%2C000|1%2C000%2C000&chxr=1,0,11000,500&chdl=ODatabaseFlat+memory+no+tx|ODatabaseFlat+memory+optimistic+tx|ODatabaseFlat+local+no+tx|ODatabaseFlat+local+optimistic+tx|ODatabaseFlat+remote+no+tx|ODatabaseFlat+remote+optimistic+tx&chf=bg,s&endPerImage.png">

<table>
  <tr><th>Source</th><th>Database type</th><th>Database location</th><th>Transaction mode</th><td><b>Total time elapsed</b> (less is better)</td><td><b>Requests per second</b> (more is better)</td><th>Tested version</th></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/LocalCreateFlatSpeedTest.java]]</td><td>ODatabaseFlat</td><td>memory</td><td>no tx</td><td>1.91 seconds</td><td>510,464</td><td>0.9.9</td></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/LocalCreateFlatSpeedTest.java]]</td><td>ODatabaseFlat</td><td>memory</td><td>optimistic tx</td><td>2.31 seconds</td><td>422,475</td><td>0.9.9</td></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/LocalCreateFlatSpeedTest.java]]</td><td>ODatabaseFlat</td><td>local</td><td>no tx</td><td>4.72 seconds</td><td>209,248</td><td>0.9.8</td></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/LocalCreateFlatSpeedTest.java]]</td><td>ODatabaseFlat</td><td>local</td><td>optimistic tx</td><td>10.15 seconds</td><td>98,173</td><td>0.9.8</td></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/LocalCreateFlatSpeedTest.java]]</td><td>ODatabaseFlat</td><td>remote</td><td>no tx</td><td>75.82 seconds</td><td>13,189</td><td>0.9.8</td></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/LocalCreateFlatSpeedTest.java]]</td><td>ODatabaseFlat</td><td>remote</td><td>optimistic tx `#1`</td><td>13.23 seconds</td><td>75,437</td><td>0.9.8</td></tr>
</table>

`#1` Remote connection benefits of optimistic transaction since it compress all the data and send it at the commit in one shot.

### Comparison between Database types

<img src="http://chart.apis.google.com/chart?chxt=x,y&chtt=Time+distribution+of+insertion+for+one+million+of+records&cht=lc&chxt=x,y&chxl=&chs=900x250&chd=t:1209,334,338,364,351,344,340,342,382,566|2513,752,737,739,735,794,735,759,748,733|3123,1257,1393,1364,1298,1248,1260,1487,1250,1303&chco=FF0000,0000FF,0AE443&chxr=1,0,10,1&chds=0,4000&chxr=1,0,4000,500&chl=100%2C00|200%2C000|300%2C000|400%2C000|500%2C000|600%2C000|700%2C000|800%2C000|900%2C000|1%2C000%2C000&chdl=ODatabaseFlat+local|ODatabaseDocumentTx+local|ODatabaseObjectTx+local&chf=bg,s&endPerImage.png">

<table>
  <tr><th>Source</th><th>Database type</th><th>Database location</th><td><b>Total time elapsed</b> (less is better)</td><td><b>Requests per second</b> (more is better)</td><th>Tested version</th></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/LocalCreateFlatSpeedTest.java]]</td><td>ODatabaseFlat</td><td>local</td><td>4.72 seconds</td><td>209,248</td><td>0.9.8</td></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/LocalCreateDocumentSpeedTest.java]]</td><td>ODatabaseDocumentTx</td><td>local</td><td>9.24 seconds</td><td>107,677</td><td>0.9.8</td></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/LocalCreateObjectSpeedTest.java]]</td><td>ODatabaseObjectTx</td><td>local</td><td>14.98 seconds</td><td>66,431</td><td>0.9.9</td></tr>
</table>

## Massive insert of pairs key/value

This test inserts <b>1,000,000</b> (one million) of pairs Key/Value. Consider that inserting pairs require much more effort than inserting records since records are indexed by the key.

<img src="http://chart.apis.google.com/chart?cht=lc&chd=s:GFILPTZjt9,HSSQPPNLJI&chs=900x250&chco=ff0000,000099&chf=bg,s,ffffff&chds=0,500&chtt=Time+and+throughput+distribution+of+insertion+for+one+million+of+entries+Key%2FValue&chdl=Elapsed+(less+is+better)|Throughput+as+req%2Fsec+(more+is+better)&chl=100%2C00|200%2C000|300%2C000|400%2C000|500%2C000|600%2C000|700%2C000|800%2C000|900%2C000|1%2C000%2C000&endPerImage.png">

<table>
  <tr><th>Source</th><th>Database type</th><th>Database location</th><td><b>Total time elapsed</b> (less is better)</td><td><b>Requests per second</b> (more is better)</td><th>Tested version</th></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/DictionaryPutSpeedTest.java]]</td><td>ODatabaseFlat</td><td>memory</td><td>16.89 seconds</td><td>59,017</td><td>0.9.9</td></tr>
  <tr><td>[[Source|http://code.google.com/p/orient/source/browse/trunk/tests/src/test/java/com/orientechnologies/orient/test/database/speed/DictionaryPutSpeedTest.java]]</td><td>ODatabaseFlat</td><td>local</td><td>86.93 seconds</td><td>11,502</td><td>0.9.8</td></tr>
</table>