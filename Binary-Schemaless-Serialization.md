# Binary Schemaless Serialization Spec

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