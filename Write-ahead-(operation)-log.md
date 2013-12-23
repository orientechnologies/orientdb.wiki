Write ahead log is operation log which is used to store data about operations which were performed on on disk cache page. This log is not high level log, which is used to log operations on record level.
During each page change following values are stored:

1. Offset and length of chunk of bytes which was changed.
2. previous value of chunk of bytes. 
3. replaced (new) value of chunk of bytes.

As you can see write ahead log (WAL) contains not logical but raw (in form of chunk of bytes) presentation of data which was/is contained inside of cache page. Such format of record of write ahead log allows to apply the same changes to the page several times and as result allows do not flush cache content after each TX operation but do such flush on demand and flush only chosen pages instead of whole cache. The second advantage is following if storage is crashed during data restore operation it can be restored again , again and again.

Lets say we have page where following changes are done.

1. 10 bytes at the beginning were changed.
2. 10 bytes at the end were changed.

Storage is crashed during the middle of page flush, which does not mean that first 10 bytes are written, so lets suppose that the last 10 changed byte were written, but first 10 bytes were not.

During data restore we apply all operations stored in WAL one by one, which means that we set first 10 bytes of changed page and then last 10 bytes of this page. So the changed page will have correct state does not matter whether it's state was flushed to the disk or not.

WAL file is split on pages and segments, each page has CRC32 code of page content and "magic number" in the header. 
When operation records are logged to WAL they are serialized and binary content appended to the current page, if it is not enough space left in page to accommodate whole record binary presentation, the part of binary content (which does not fit inside of current page) will be put inside of next record. It is important to avoid gaps (free space) inside of pages. As any other files WAL can be corrupted because of power failure and detection of gaps inside WAL pages is one of the approaches how database separates  broken and "healthy" WAL pages. More about this later.

Any operation may include not single but several pages, to avoid data inconsistency all operations on several records inside of one logical operation are considered as single atomic operation.
To achieve this functionality following types of WAL records were introduced:

1. atomic operation start.
2. atomic operation end.
3. record which contains changes are done in single page inside of atomic operation.

These records contain following fields:

1. Atomic operation start record contains following fields:
   1. Atomic operation id (uuid).
   2. LSN (log sequence number) - physical position of log record inside WAL.
2. Atomic operation end record contains following fields:
   1. Atomic operation id (uuid).
   2. LSN (log sequence number) - physical position of log record inside WAL.
   3. rollback flag  - indicates whether given atomic operation should be rolled back.
3. Record which contains page changes contains following fields:
   1. LSN (log sequence number) - physical position of log record inside WAL.
   2. page index and file id of changed page.
   3. Page changes itself.
   4. LSN of change which was applied to the current page before given one - prevLSN.
 
The last record's type (page changes container) contains filed (d. item) which deserves additional explanation. Each cache page contains following "system" fields:

1. CRC32 code of the rest of content.
2. magic number
3. LSN of last change applied to the page - page LSN.

Every time we perform changes on the page before we release it back to the cache we log page changes to the WAL, assign LSN of WAL record as the "page LSN" and only after that release page back to the cache.

When WAL flushes it's pages it does not do it at once when current page is filled it is put in cache and is flushed in background along with other flushed pages. Flush is performed every second in background thread (it is trade off between performance and durability). But there are two exceptions:

1. If WAL page's cache is exhausted.
2. If cache page is flushed, page LSN is compared with LSN of last flushed WAL record and if page LSN  is more than LSN of flushed WAL record then flush of WAL pages is triggered. LSN is physical position of WAL record, because of WAL is append only log so if "page LSN" is more than LSN of flushed record it means that changes for given page were logged but not flushed, but we can restore state of page only and only if all stored page changes will be contained in WAL too.

Given all of this data restore process looks like following:
<pre>
begin
go trough all WAL records one by one
gather together all atomic operation records in one batch
when "atomic operation end" record was found
  if commit should be performed
    go through all atomic operation records from first to last, apply all page changes, set page LSN to the LSN of applied WAL record.
  else
    go through all atomic operation records from last to first, set old page's content, set page LSN to the prevLSN value.
  endif       
end 
</pre> 
  
       