# SQL Alter Database

The **SQL Alter Database** command update database settings.

## Syntax

```sql
ALTER DATABASE <attribute-name> <attribute-value>
```

Where:
- **attribute-name** between those supported:
 - **STATUS** database's status between:
 - **IMPORTING** to set importing status
 - **DEFAULTCLUSTERID** to set the default cluster. By default is 2 = "default"
 - **TYPE** to change the database type. This makes only sense when you want to switch from any database to a graph specifying "graph"
 - **DATEFORMAT** set the default date format. Look at [Java Date Format](http://docs.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html) for more information. Default is "yyyy-MM-dd"
 - **DATETIMEFORMAT** set the default date time format. Look at [Java Date Format](http://docs.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html) for more information. Default is "yyyy-MM-dd HH:mm:ss"
 - **TIMEZONE** set the default timezone. Look at [Java Date TimeZones](http://docs.oracle.com/javase/6/docs/api/java/util/TimeZone.html) for more information. Default is the JVM's default timezone
 - **LOCALECOUNTRY** set the default locale country. Look at [Java Locales](http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html) for more information. Default is the JVM's default locale country. Example: "GB"
 - **LOCALELANGUAGE** set the default locale language. Look at [Java Locales](http://docs.oracle.com/javase/6/docs/api/java/util/Locale.html) for more information. Default is the JVM's default locale language. Example: "en"
 - **CHARSET** set the default charset charset. Look at [Java Charset](http://docs.oracle.com/javase/6/docs/api/java/nio/charset/Charset.html) for more information. Default is the JVM's default charset. Example: "utf8"
 - **CUSTOM** set custom properties
- **attribute-value** attribute's value to set

## Examples

### Change the database type to "graph"

```sql
    ALTER DATABASE TYPE graph
```

### Use GraphDB created with releases before 1.4
```sql
alter database custom useLightweightEdges=false
alter database custom useClassForEdgeLabel=false
alter database custom useClassForVertexLabel=false
alter database custom useVertexFieldsForEdgeLabels=false
```

To know more about other SQL commands look at [[SQL commands|SQL]].