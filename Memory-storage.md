Memory storage allows to create a database completely in RAM. The architecture is identical to [PLocal](Paginated%20Local%20Storage) with the difference that DiskCache never flushes the pages to disk.

Databases with memory storage can be replicated using the [Distributed Architecture](Distributed Architecture).

Memory storage doesn't use the Heap Memory to store pages, but rather Off-Heap Memory [DiskCache](plocal-storage-disk-cache).
