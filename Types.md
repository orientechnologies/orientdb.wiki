OrientDB supports several types natively. Below is the complete table

|Type|Description|Java type|Size in storage (in bytes)|Minimum|Maximum|Auto-conversion from/to|
|----|-----------|---------|--------------------------|-------|-------|-----------------------|
|String|Any string as alphanumeric sequence of chars|java.lang.String|variable 0-100,000|-|-|-|Test|Surrounded with double quotes. Example "Jay"|
|Byte|Single byte. Useful to store small integers with range -128 to +127|java.lang.Byte or byte|variable 0-4|-128|+127|Any Number, String|
|Short|Small integers with range -32,768 to 32,767|java.lang.Short or short|variable 0-6 (it's transformed in String)|-32,768|32,767|Any Number, String|
|Integer|Integers with range -2,147,483,648 to +2,147,483,647|java.lang.Integer or int|variable 0-11 (it's transformed in String)|-2,147,483,648|+2,147,483,647|Any Number, String|
|Long|Big integers with range -2^31 to +2^31|java.lang.Long or long|variable 0-20 (it's transformed in String)|-2^31|+2^31|Any Number, String|
|Float|Decimal numbers|java.lang.Float or float|variable 0-? (it's transformed in String)|2^-149|(2-2^-23)*2^127|Any Number, String|
|Double|Decimal numbers with high precision|java.lang.Double or double|variable 0-? (it's transformed in String)|2^-1074|(2-2^-52)*2^1023|Any Number, String|
|Decimal|Decimal numbers without rounding|java.math.BigDecimal|variable 0- (it's transformed in String)|?|?|Any Number, String|
|Boolean|Handles only the values *True* or *False*|java.lang.Boolean or boolean|1|0|1|String|
|Date|Any date as year, month and day|java.util.Date|variable|-|-|Date, Long, String|
|Datetime|Any date with the precision up to milliseconds|java.util.Date|variable|-|1002020303|Date, Long, String|
|Binary|Can contain any value as byte array|byte[]|variable|0|2,147,483,647|String|
|Link|Link to another Record. It's a common [[one-to-one relationship|Concepts#wiki-1-1_and_N-1_embedded_relationships]]|<code>cord&lt;?&gt;</code>|variable|-1:-1|32767:9223372036854775807|String|
|Link list|Links to other Records. It's a common [[one-to-many relationship|Concepts#Concepts#wiki-1-N_and_N-M_referenced_relationships]]nly the [[RecordId|Concepts#wiki-RecordID]]s are stored|<code>List&lt;? extends ORecord&lt;?&gt;&gt;</code>|variable|0|41,000,000 items|Collection&lt;? extends ORecord&lt;?&gt;&gt;, String|
|Link set|Links to other Records. It's a common [[one-to-many relationship|Concepts#wiki-1-N_and_N-M_referenced_relationships]]|<code>&lt;? extends ORecord&lt;?&gt;&gt;</code>|variable|0|41,000,000 items|Collection&lt;? extends ORecord&lt;?&gt;&gt;, String|
|Link map|Links to other Records as value of the entries, while keys can only be Strings. It's a common [[One-to-Many ationship|Concepts#onetomany]]. Only the [[RecordId|Concepts#wiki-RecordID]]s are stored|<code>Map&lt;String, ? extends cord&lt;?&gt;&gt;ode>|variable|0|41,000,000 items|String|
|Embedded|The Record is contained inside the owner. The contained Record has no [[RecordId|Concepts#recordid]]|<code>ORecord&lt;?&gt; tance</code>|variable (it's transformed in String)|-|-|ORecord&lt;?&gt;|
|Embedded list|The Records are contained inside the owner. The contained records have no [[RecordIds|Concepts#wiki-RecordID]] and are chable only by navigating the owner record|<code>List&lt;Object&gt;</code>|variable|0|41,000,000 items|String|
|Embedded set|The Records are contained inside the owner. The contained Records have no [[RecordId|Concepts#wiki-RecordID]] and are chable only by navigating the owner record|<code>Set&lt;Object&gt;</code>|variable|0|41,000,000 items|Collection&lt;? extends cord&lt;?&gt;&gt;, String|
|Embedded map|The Records are contained inside the owner as values of the entries, while the keys can only be Strings. The contained ords e no [[RecordId|Concepts#wiki-RecordID]]s and are reachable only by navigating the owner Record|<code>Map&lt;String, ?&gt;</code>|variable|0|41,000,000 items|Collection&lt;? extends ORecord&lt;?&gt;&gt;, String|
|Custom|used to store a custom type providing the marshall and unmarshall methods|OSerializableStream|variable|0|X|-|

# Serialization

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
|Link set|Collections ues separated by command and surrounded by brackets "[ ]". Example: [#10:3, #10:6]|<code>[#10:3, #10:4]</code>|
|Link map|<code>{ 'name' : '#10:3' }</code>|Map entries separated by commas and surrounded by curly braces "{ }". Example: {'Jay':#10:3,'Mike':#10:6}
|Embedded|<code>{"Jay":"#10:3","Mike":"#10:6"}</code>|Embedded document serialized surrounded by parenthesis "( )". Example: ({'Jay':#10:3,'Mike':#10:6})
|Embedded list|<code>[20, 30]</code>|Collections values separated by commas and surrounded by brackets "[ ]".|
|Embedded set|<code>['is', 'a', 'test']</code>|Collections values separated by commas and surrounded by brackets "[ ]".|
|Embedded map|<code>{ 'name' : 'Luca' }</code>|Collections values separated by commas and surrounded by curly braces "{ }". Example: {'key1':23,'key2':2332}|
|Custom|base64 encoded binary, like: "A3ERjRFdc0023Kc"|-|
