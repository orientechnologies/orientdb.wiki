OrientDB supports several types natively. Below is the complete table.

|Type|Description|Internal code|Java type|Size in storage (in bytes)|Minimum<br>Maximum|Auto-conversion from/to|
|----|-----------|-------|------|--------------------------|------------------|-----------------------|
|Binary|Can contain any value as byte array|8|<code>byte[]</code>|variable|0<br>2,147,483,647|String|
|Boolean|Handles only the values *True* or *False*|0|<code>java.lang.Boolean</code> or <code>boolean</code>|1|0<br>1|String|
|Byte|Single byte. Useful to store small 8-bit signed integers|17|<code>java.lang.Byte</code> or <code>byte</code>|variable 0-4|-128<br>+127|Any Number, String|
|Custom|used to store a custom type providing the marshall and unmarshall methods|20|<code>OSerializableStream</code>|variable|0<br>X|-|
|Embedded|The Record is contained inside the owner. The contained Record has no [[RecordId|Concepts#recordid]]|9|<code>ORecord</code>|variable (it's transformed in String)|-<br>-|ORecord|
|Embedded list|The Records are contained inside the owner. The contained records have no [[RecordIds|Concepts#wiki-RecordID]] and are reachable only by navigating the owner record|10|<code>List&lt;Object&gt;</code>|variable|0<br>41,000,000 items|String|
|Embedded set|The Records are contained inside the owner. The contained Records have no [[RecordId|Concepts#wiki-RecordID]] and are reachable only by navigating the owner record|11|<code>Set&lt;Object&gt;</code>|variable|0<br>41,000,000 items|String|
|Embedded map|The Records are contained inside the owner as values of the entries, while the keys can only be Strings. The contained ords e no [[RecordId|Concepts#wiki-RecordID]]s and are reachable only by navigating the owner Record|12|<code>Map&lt;String, ORecord&gt;</code>|variable|0<br>41,000,000 items|<code>Collection&lt;? extends ORecord&lt;?&gt;&gt;</code>, <code>String</code>|
|Float|Decimal numbers|4|<code>java.lang.Float</code> or <code>float</code>|variable 0-? (it's transformed in String)|2<sup>-149</sup><br>(2-2<sup>-23</sup>)*2<sup>127</sup>|Any Number, String|
|Date|Any date as year, month and day|19|<code>java.util.Date</code>|variable|-<br>-|Date, Long, String|
|Datetime|Any date with the precision up to milliseconds|6|<code>java.util.Date</code>|variable|-<br>1002020303|Date, Long, String|
|Decimal|Decimal numbers without rounding|21|<code>java.math.BigDecimal</code>|variable 0- (it's transformed in String)|?<br>?|Any Number, String|
|Double|Decimal numbers with high precision|5|<code>java.lang.Double</code> or <code>double</code>|variable 0-? (it's transformed in String)|2<sup>-1074</sup><br>(2-2<sup>-52</sup>)*2<sup>1023</sup>|Any Number, String|
|Integer|32-bit signed Integers|1|<code>java.lang.Integer</code> or <code>int</code>|variable 0-11 (it's transformed in String)|-2,147,483,648<br>+2,147,483,647|Any Number, String|
|Link|Link to another Record. It's a common [[one-to-one relationship|Concepts#wiki-1-1_and_N-1_embedded_relationships]]|13|<code>ORID</code>, <code>&lt;? extends ORecord&gt;</code>|variable|-1:-1<br>32767:9223372036854775807|String|
|Link list|Links to other Records. It's a common [[one-to-many relationship|Concepts#Concepts#wiki-1-N_and_N-M_referenced_relationships]] where only the [[RecordId|Concepts#wiki-RecordID]]s are stored|14|<code>List&lt;? extends ORecord</code>|variable|0<br>41,000,000 items|String|
|Link set|Links to other Records. It's a common [[one-to-many relationship|Concepts#wiki-1-N_and_N-M_referenced_relationships]]|15|<code>Set&lt;? extends ORecord&gt;</code>|variable|0<br>41,000,000 items|<code>Collection&lt;? extends ORecord&gt;</code>, <code>String</code>|
|Link map|Links to other Records as value of the entries, while keys can only be Strings. It's a common [[One-to-Many ationship|Concepts#onetomany]]. Only the [[RecordId|Concepts#wiki-RecordID]]s are stored|16|<code>Map&lt;String,<br>&nbsp;&nbsp;&nbsp;&nbsp;? extends Record&gt;</code>|variable|0<br>41,000,000 items|String|
|Long|Big 64-bit signed integers|3|<code>java.lang.Long</code> or <code>long</code>|variable 0-20 (it's transformed in String)|-2<sup>63</sup><br>+2<sup>63</sup>-1|Any Number, String|
|Short|Small 16-bit signed integers|2|<code>java.lang.Short</code> or <code>short</code>|variable 0-6 (it's transformed in String)|-32,768<br>32,767|Any Number, String|
|String|Any string as alphanumeric sequence of chars|7|<code>java.lang.String</code>|variable 0-100,000|-<br>-|-|
|Transient|Any value not stored on database|18||||-|

# Serialization

Below the serialization of types in JSON and Binary format (always refers to latest version of the protocol).

|Type|JSON format|Binary descriptor |
|----|-----------|------------------|
|String|0|Value ends with 'b'. Example: 23b|
|Short|10000|Value ends with 's'. Example: 23s|
|Integer|1000000|Just the value. Example: 234392|
|Long|1000000000|Value ends with 'l'. Example: 23439223l|
|Float|100000.33333|Value ends with 'f'. Example: 234392.23f|
|Double|100.33|Value ends with 'd'. Example: 10020.2302d|
|Decimal|1000.3333|Value ends with 'c'. Example: 234.923c|
|Boolean|true|'true' or 'false'. Example: true|
|Date|1002020303|Value in milliseconds ends with 'a'. Example: 1002020303a|
|Datetime|1002020303|Value in milliseconds ends with 't'. Example: 1002020303t|
|Binary|base64 encoded binary, like: "A3ERjRFdc0023Kc"|Bytes surrounded with `_` characters. Example: `_`2332322`_`|
|Link|#10:3|Just the RID. Example: #10:232|
|Link list|<code>[#10:3, #10:4]</code>|Collections values separated by commas and surrounded by brackets "[ ]". Example: [#10:3, #10:6]|
|Link set|Example: <code>[#10:3, #10:6]</code>|Example: <code><#10:3, #10:4></code>|
|Link map|Example: <code>{ "name" : "#10:3" }</code>|Map entries separated by commas and surrounded by curly braces "{ }". Example: <code>{"Jay":#10:3,"Mike":#10:6}</code>|
|Embedded|<code>{"Jay":"#10:3","Mike":"#10:6"}</code>|Embedded document serialized surrounded by parenthesis "( )". Example: <code>({"Jay":#10:3,"Mike":#10:6})</code>|
|Embedded list|Example: <code>[20, 30]</code>|Collections of values separated by commas and surrounded by brackets "[ ]". Example: <code>[20, 30]</code>|
|Embedded set|<code>['is', 'a', 'test']</code>|Collections of values separated by commas and surrounded by minor and major "<>". Example: <code><20, 30></code>|
|Embedded map|<code>{ "name" : "Luca" }</code>|Map of values separated by commas and surrounded by curly braces "{ }". Example: <code>{"key1":23,"key2":2332}</code>|
|Custom|base64 encoded binary, like: "A3ERjRFdc0023Kc"|-|