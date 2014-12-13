# Limits

Below are the limitations of the OrientDB engine:
- **Clusters**: each database can have a maximum of 32,767 clusters (2^15-1)
- **Records** per cluster (**Documents**, **Vertices** and **Edges** are stored as records): can be up to 9,223,372,036,854,780,000 (2^63-1), namely 9,223,372 Trillion records
- **Records** per database (**Documents**, **Vertices** and **Edges** are stored as records): can be up to 302,231,454,903,000,000,000,000 (2^78-1), namely 302,231,454,903 Trillion records
- **Record size**: up to 2GB each, even if we suggest avoiding the creation of records larger than 10MB. They can be split into smaller records, take a look at [Binary Data](Binary-Data.md)
- **Document Properties** can be:
 - up to 2 Billion per database for schema-full properties
 - no limitation about the number of properties in schema-less mode, the only concrete limit is the size of a Document where they can be stored. Users reports no problem working with documents with 15,000 properties
- **Indexes** can be up to 2 Billion per database. No limit on the number of indexes per class
- **Queries** can return maximum 2 Billion of records back, no matter the number of the properties per record