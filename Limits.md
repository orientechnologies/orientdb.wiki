# Limits

Below the limits of the OrientDB engine
- **Clusters**: each database can have a maximum of 32,767 clusters (2^15-1)
- **Records** per cluster (**Vertices** and **Edges** are stored as records) can be up to 9,223,372,036,854,780,000 (2^63-1), namely 9,223,372 Trillion of records.
- **Records** per database (**Vertices** and **Edges** are stored as records) can be up to 302,231,454,903,000,000,000,000 (2^78-1), namely 302,231,454,903 Trillion of records.
- **Record size** up to 2GB each, even if we suggest to avoid to create records bigger than 10MB but rather split in smaller ones, look at [Bianry Data](Binary-Data.md).
