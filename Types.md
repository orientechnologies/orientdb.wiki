# Supported types

# Introduction

OrientDB supports several types natively. Below is the complete table

<table>
  <tr>
    <th>Type</th>
    <th>Description</th>
    <th>Java type</th>
    <th>Size in storage (in bytes)</th>
    <th>Minimum</th>
    <th>Maximum</th>
    <th>Auto-conversion from/to</th>
    <th>JSON format</th>
    <th>Binary descriptor</th>
  </tr>
  <tr>
    <td>String</td>
    <td>Any string as alphanumeric sequence of chars</td>
    <td>java.lang.String</td><td>variable 0-100,000</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>Test</td>
    <td>Surrounded with double quotes. Example "Jay"</td>
  </tr>
  <tr>
    <td>Byte</td>
    <td>Single byte. Useful to store small integers with range -128 to +127</td>
    <td>java.lang.Byte or byte</td><td>variable 0-4</td>
    <td>-128</td>
    <td>+127</td>
    <td>Any Number, String</td>
    <td>0</td>
    <td>Value ends with 'b'. Example: 23b</td>
  </tr>
  <tr>
    <td>Short</td>
    <td>Small integers with range -32,768 to 32,767</td>
    <td>java.lang.Short or short</td><td>variable 0-6 (it's transformed in String)</td>
    <td>-32,768</td>
    <td>32,767</td>
    <td>Any Number, String</td>
    <td>10000</td>
    <td>Value ends with 's'. Example: 23s</td>
  </tr>
  <tr>
    <td>Integer</td>
    <td>Integers with range -2,147,483,648 to +2,147,483,647</td>
    <td>java.lang.Integer or int</td><td>variable 0-11 (it's transformed in String)</td>
    <td>-2,147,483,648</td>
    <td>+2,147,483,647</td>
    <td>Any Number, String</td>
    <td>1000000</td>
    <td>Just the value. Example: 234392</td>
  </tr>
  <tr>
    <td>Long</td>
    <td>Big integers with range -9,223,372,036,854,775,808 to +9,223,372,036,854,775,807</td>
    <td>java.lang.Long or long</td>
    <td>variable 0-20 (it's transformed in String)</td>
    <td>-9,223,372,036,854,775,808</td><td>+9,223,372,036,854,775,807</td>
    <td>Any Number, String</td>
    <td>1000000000</td>
    <td>Value ends with 'l'. Example: 23439223l</td>
  </tr>
  <tr>
    <td>Float</td>
    <td>Decimal numbers</td>
    <td>java.lang.Float or float</td>
    <td>variable 0-? (it's transformed in String)</td>
    <td>1.4e-45f</td><td>3.4028235e+38f</td>
    <td>Any Number, String</td>
    <td>100000.33333</td>
    <td>Value ends with 'f'. Example: 234392.23f</td>
  </tr>
  <tr>
    <td>Decimal</td>
    <td>Decimal numbers without rounding as for FLOAT and DOUBLE types. Perfect to handle money values</td>
    <td>java.math.BigDecimal</td>
    <td>variable 0-? (it's transformed in String)</td>
    <td>4.9e-324</td><td>1.7976931348623157e+308</td>
    <td>Any Number, String</td><td>100000000000.33333333</td>
    <td>Value ends with 'c'. Example: 2343.9223c</td>
  </tr>
  <tr>
    <td>Double</td>
    <td>Decimal numbers with high precision</td>
    <td>java.lang.Double or double</td>
    <td>variable 0-? (it's transformed in String)</td>
    <td>4.9e-324</td><td>1.7976931348623157e+308</td>
    <td>Any Number, String</td>
    <td>10000000000.33333333</td>
    <td>Value ends with 'd'. Example: 1002020.2302d</td>
  </tr>
  <tr>
    <td>Boolean</td>
    <td>Handles only the values *True* or *False*</td>
    <td>java.lang.Boolean or boolean</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>String</td>
    <td>true</td>
    <td>'true' or 'false'. Example: true</td>
  </tr>
  <tr>
    <td>Date</td>
    <td>Any date as year, month and day</td>
    <td>java.util.Date</td>
    <td>variable</td>
    <td>-</td>
    <td>-</td>
    <td>Date, Long, String</td>
    <td>1002020303</td>
    <td>Value in milliseconds ends with 'a'. Example: 1002020303a</td>
  </tr>
  <tr>
    <td>Datetime</td>
    <td>Any date with the precision up to milliseconds</td>
    <td>java.util.Date</td>
    <td>variable</td>
    <td>-</td>
    <td>1002020303</td>
    <td>Date, Long, String</td>
    <td>1002020303</td>
    <td>Value in milliseconds ends with 't'. Example: 1002020303t</td>
  </tr>
  <tr>
    <td>Binary</td>
    <td>Can contain any value as byte array</td>
    <td>Bytes surrounded with `_` characters. Example: `_`2332322`_`</td>
  </tr>
  <tr>
    <td>Link</td>
    <td>Link to another Record. It's a common [[one-to-one relationship|Concepts#wiki-1-1_and_N-1_embedded_relationships]]</td>
    <td>variable</td>
    <td>0</td>
    <td>2,147,483,647</td>
    <td>String</td>
    <td></td>
    <td>[[Value|Concepts#wiki-1-1_and_N-1_embedded_relationships]]. Only the [[RecordId|Concepts#wiki-RecordID]] is stored</td>
    <td><code>ORecord&lt;?&gt; instance</code></td><td>0-24 variable (it's transformed in String)</td>
    <td>-1:-1</td>
    <td>32767:9223372036854775807</td>
    <td>String</td>
    <td>#10:3</td>
    <td>Just the [[RecordId|Concepts#wiki-RecordID]]. Example: #10:232</td>
  </tr>
  <tr>
    <td>Link list</td>
    <td>Links to other Records. It's a common [[one-to-many relationship|Concepts#Concepts#wiki-1-N_and_N-M_referenced_relationships]]. Only the [[RecordId|Concepts#wiki-RecordID]]s are stored</td>
    <td><code>List&lt;? extends ORecord&lt;?&gt;&gt;</code></td>
    <td>variable</td>
    <td>0</td>
    <td>41,000,000 items</td>
    <td>Collection<? extends ORecord<?>>, String</td>
    <td><code>[#10:4](#10:3,)</code></td>
    <td>Collections values separated by commas and surrounded by brackets "[ ]". Example: [<tr><td>Link set</td>
    <td>Links to other Records. It's a common [[one-to-many relationship|Concepts#wiki-1-N_and_N-M_referenced_relationships]]</td>
  </tr>
  <tr>
    <td>Link map</td>
    <td>Links to other Records as value of the entries, while keys can only be Strings. It's a common [[One-to-Many relationship|Concepts#onetomany]]. Only the [[RecordId|Concepts#wiki-RecordID]]s are stored</td>
    <td><code>Map&lt;String, ? extends ORecord&lt;?&gt;&gt;</code></td>
    <td>variable</td>
    <td>0</td>
    <td>41,000,000 items</td>
    <td>String</td>
    <td>{ 'name' : '#10:3' }</td>
    <td>Map entries separated by commas and surrounded by curly braces "{ }". Example: {'Jay':#10:3,'Mike':#10:6}</td>
  </tr>
  <tr>
    <td>Embedded</td>
    <td>The Record is contained inside the owner. The contained Record has no [[RecordId|Concepts#recordid]]</td>
    <td><code>ORecord&lt;?&gt; instance</code></td>
    <td>variable (it's transformed in String)</td>
    <td>-</td>
    <td>-</td>
    <td>ORecord<?></td>
    <td>{"Jay":"#10:3","Mike":"#10:6"}</td>
    <td>Embedded document serialized surrounded by parenthesis "( )". Example: ({'Jay':#10:3,'Mike':#10:6})</td>
  </tr>
  <tr>
    <td>Embedded list</td>
    <td>The Records are contained inside the owner. The contained records have no [[RecordIds|Concepts#wiki-RecordID]] and are reachable only by navigating the owner record</td>
    <td><code>List&lt;Object&gt;</code></td>
    <td>variable</td>
    <td>0</td>
    <td>41,000,000 items</td>
    <td>String</td>
    <td><code>[20, 30](10,)</code></td>
    <td>Collections values separated by commas and surrounded by brackets "[ ]".
  </tr>
  <tr>
    <td>Embedded set</td>
    <td>The Records are contained inside the owner. The contained Records have no [[RecordId|Concepts#wiki-RecordID]] and are reachable only by navigating the owner record</td>
    <td><code>Set&lt;Object&gt;</code></td>
    <td>variable</td>
    <td>0</td>
    <td>41,000,000 items</td>
    <td>Collection<? extends ORecord<?>>, String</td><td><code>['is', 'a', 'test']('this',)</code></td>
    <td>Collections values separated by commas and surrounded by brackets "[ ]".</td>
  </tr>
  <tr>
    <td>Embedded map</td>
    <td>The Records are contained inside the owner as values of the entries, while the keys can only be Strings. The contained Records have no [[RecordId|Concepts#wiki-RecordID]]s and are reachable only by navigating the owner Record</td><td><code>Map&lt;String, ?&gt;</code></td>
    <td>variable</td>
    <td>0</td>
    <td>41,000,000 items</td>
    <td>Collection<? extends ORecord<?>>, String</td>
    <td>{ 'name' : 'Luca' }</td>
    <td>Collections values separated by commas and surrounded by curly braces "{ }". Example: {'key1':23,'key2':2332}</td>
  </tr>
  <tr>
    <td>Custom</td>
    <td>used to store a custom type providing the marshall and unmarshall methods</td>
    <td>OSerializableStream</td>
    <td>variable</td>
    <td>0</td>
    <td>X</td>
    <td>-</td>
    <td>base64 encoded binary</td>
    <td>-</td>
  </tr>
</table>