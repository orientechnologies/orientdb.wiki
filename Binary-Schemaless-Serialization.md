The binary schemaless serialization is an attempt to define a serialization format that can serialize a document containing all the information about the structure and the data, with no need of a external schema definition and with support for partial serialization/deserialization.

The whole record is structured in three main segments


    +---------------+---------------+-------------+
    | version:byte  | header:byte[] | data:byte[] |
    +---------------+---------------+-------------+

## Version
1 byte that contain the version of the current record serialization, to allow progressive serialization upgrade

## Header
The header contains the list of fields names of the current record with the association to the data location


    +----------------------------+
    | fields:field_definition[]  |
    +----------------------------+

field definition 

    +-------------------------+-----------------------+-------------------------------+
    | field_name_length:short | field_name:byte_array | pointer_to_data_structure:int |
    +-------------------------+-----------------------+-------------------------------+

**field_name_length** length of the field name.  
**field_name** the field name  
**pointer_to_data** a pointer to the data structure in the data segment that contains the field value or 0 if the field is null  

## Data
The data segment is where the data is stored is composed by an array of data structure

    +------------------------+  
    | data:data_structure[]  |  
    +------------------------+  

data structure 


    +-----------------+-------------------+
    | data_type:byte  | field_data:byte[] |
    +-----------------+-------------------+

**data_type** the type of the content of the current field the supported types are defined here[ OType](https://github.com/orientechnologies/orientdb/blob/master/core/src/main/java/com/orientechnologies/orient/core/metadata/schema/OType.java)  
**field_data** the serialized value, each type can have is custom serialization so the content depends on the field type  

## field_data serialization by type

### SHORT,INTEGER,LONG,BYTE
The Integer numbers will be serialized as variable size integer
the serialization of variable size integer is implemented in the same way of [UTF-8](https://en.wikipedia.org/wiki/UTF-8)  
-64 < value < 64 1 byte  
-8192 < value <  8192 2 byte  
-1048576 < value < 1048576 3 byte  
-134217728 < value < 134217728 4 byte  
-17179869184 < value < 17179869184 5 byte  

all the negative value are translated to positive using the ZigZag encoding

the algorithm can be also extended for longer values!


### BOOLEAN
The boolean is serialized as a byte:
0 = false
1 = true

### FLOAT
This is stored as flat byte array copying the memory from the float memory
     +---------------+
     | float:byte[4] |
     +---------------+

### DOUBLE
This is stored as flat byte array copying the memory from the double memory
     +---------------+
     | float:byte[8] |
     +---------------+


### DATETIME

The date is converted to millisecond unix epoch and stored as the type LONG

### STRING
The string are stored as binary structure with UTF-8 encoding

    +-------------+----------------+
    | size:varInt | string:byte[]  |
    +-------------+----------------+

**size** the number of the bytes in the string stored(not the length of the string) as variable size integer
**string** the bytes of the string in UTF-8 encodings

### BINARY
The BINARY store bytes in a row way on the storage

    +--------------+----------------+
    | size:varInt  | bytes:byte[]   |
    +--------------+----------------+

**size** the number of the bytes to store
**bytes** the row bytes

### EMBEDDED
The  embedded document is  serialized calling the document serializer in recursive fashion.

### EMBEDDEDLIST, EMBEDDEDSET

The embedded collections is stored as an array of bytes that contain the serialized document in the embedded mode.

    +-------------+------------------------------+
    |size:varInt  | documents:embeddedDocument[] |
    +-------------+------------------------------+
the embeddedDucument is the content of the Document serialized using the EMBEDDED serializer


### EMBEDDEDMAP

### LINK
The link is stored as two 64 bit integer

    +--------------+--------------+
    |cluster:64int | record:64Int |
    +--------------+--------------+

**cluster** orientdb cluster id
**record** orientdb record id

### LINKLIST, LINKSET
    +-------------+---------------------+
    | size:varint | collection:LINK[] |
    +-------------+---------------------+

**size** the number of links in the collection
**collection** an array of LINK each element is serialized as LINK type.

### LINKMAP
The link map allow to have as key the types:
STRING,SHORT,INTEGER,LONG,BYTE,DATE,DECIMAL,DATETIME,DATA,FLOAT,DOUBLE
the serialization of the map is divided in a header and a values

    +---------------------------+-------------------------+
    | header:headerStructure    | values:valueStructure   |
    +---------------------------+-------------------------+

### DATE

The date is converted to second unix epoch,divided by 3600(seconds in a day) and stored as the type LONG

### DECIMAL

The Decimal is serialized as string following the java string serialization

### LINKBAG