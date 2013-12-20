Disk cache consist of two caches read cache and write cache.
Read cache is based on 2Q cache algorithm and write cache is based on WOW cache algorithm.

Bellow is high level design description of each cache.

## Read cache.

Contains following FIFO queues:

1. a1 - FIFO queue for pages which were not in the read cache and accessed for the first time.
2. am - FIFO queue for the hot pages, pages which are accessed frequently during db life, other words these are pages stored in a1 queue and accessed so frequently that they are treated as hot pages.

a1 - queue is plit on two queues a1in and a1out.
a1in contains pointers to the pages are cached in memory, and a1out contains pointers to the pages which were in a1in, but was not accessed for some time and were removed from RAM.

So a1out contains pointers to the pages located on the disk not in RAM.

If page accessed for first time it is put in a1in queue, if it is not enough space in RAM we remove page from RAM and put in a1out.
If page accessed for the second time then if 
  1. it is in a1in queue, we do nothing.
  2. it is in a1out queue, page is supposed to be hot the page, accessed several times but not follow pattern when page accessed several times for short interval and then not accessed at all, we put it in am queue.
  3. it is in am queue, we put page at the top of am queue.
  
The size of a1in queue is 25% of read cache size, size of a1out is 50% of cache size and size of am is 75% of cache size.

At the initial state the cache is empty, so all accessed pages are put in a1in queue, and size of this queue is 100% of size of read cache.
But then, when there are no room for new pages in a1in, old pages removed from a1in and put in a1out.
Eventually when a1out contains requested pages we need room for am queue pages, so we once again remove a1in pages and put them in a1out queue, a1m queue is truncated till it is reached 25% size of read cache.


More formal algorithm is bellow.

<pre> 
On accessing a page X
begin:
 if X is in Am then
   move X to the head of Am
else if (X is in A1out) then
 removeColdestPageIfNeeded
 add X to the head of Am
else if (X is in A1in)
 // do nothing
else
 removeColdestPageIfNeeded
 add X to the head of A1in
end if
end 

removeColdestPageIfNeeded
begin
 if there is enough RAM do nothing
 else if( A1in.size > A1inMaxSize)
  free page out the tail of A1in, call it Y
  add identifier of Y to the head of A1out
 if(A1out.size > A1OutMaxSize)
  remove page from the tail of Alout
 end if
 else
  remove page out the tail of Am
  // do not put it on A1out; it hasn’t been
  // accessed for a while
 end if
end
</pre>
 
## Write cache.

The main target of write cache is to eliminate disk I/O overhead.
It is done using following approaches.
1. All pages are grouped by 4 adjacent pages, so 0 group contains pages from 0 to 3, 1-st from 4 to 7 and so on, and groups sorted by position on the disk. Groups are flushed in sorted order, in such way we  try to eliminate random I/O (disk head seek) overhead. Internally group's container is implemented as SortedMap, when we reach end of map we start from beginning, you can think about this data structure as about "ring buffer".
2. All groups have "recency bit",  this bit is set when group is changed. It is needed to avoid to flush  pages that are updated too often, it will be wasting of I/O time.
3. Groups are continuously flushed by background thread, so till it is enough memory all data operations do not suffer from I/O overhead, all operations are performed in memory.

Bellow is pseudo code for write cache algorithms.

Add changed page in cache:
<pre>
begin
 try to find page in page group.
 if such page exist 
  replace page in page group
  set group's "recency bit" to true 
 end if
 else
  add page group
  set group's "recency bit" to true 
 end if
end
</pre>

On periodical background flush
<pre>
begin
 calculate amount of groups to flush
 start from group next to flushed in previous flush iteration
 set "force sync" flag to false 
 
 for each group
  if "recency bit" set to true and "force sync" set to false
   set "recency bit" to false
  else
   flush pages in group
   remove group from ring buffer
  end if
 end for 

  if we need to flush more than one group and not all of them are flushed repeat "flush loop" with "force sync" flag set to true. 
end
</pre>
Amount of groups to flush is calculated in following way:

1. if amount of RAM consumed by pages is less than 80% 1 group is flushed.
2. if amount of RAM consumed by pages is more than 80% then 20% of groups is flushed.
3. if amount of RAM consumed by pages is more than 90% then 40% of groups is flushed. 

## Interaction between read and write cache.
By default read cache consumes 70% of cache RAM and write cache consumes 30% of RAM.

When cache user, cluster for example, requests page to the cache, then read cache looks it through cached pages, if it is absent, read cache requests page
from write cache. Write cache looks page inside of ring buffer if it is absent it reads page from disk and returns it directly to read cache without caching it inside of write cache ring buffer.

Page which is used by storage data structure (such as cluster or index) can not be evicted (removed from memory) so each page pointer also has "usage counter" when page is requested by cache user, "usage counter" is incremented and decremented when page is released. So removeColdestPageIfNeeded does not remove tail page, but removes page closest to tail which usage counter is 0, if such pages do not exit either exception is thrown or cache size is automatically increased and warning message is added to server log (default) (it is controlled by properties server.cache.2q.increaseOnDemand and server.cache.2q.increaseStep, the last one is amount of percent of RAM from original size on which cache size will be increased).

When page is changed the cache page pointer (data structure which is called OCacheEntry) marked as dirty by cache user before release. If cache page is dirty it is put in write cache by read cache during call of OReadWriteDiskCache#release method. Strictly speaking memory content of page is not copied, it will be too  slow, but pointer to the page is passed. This pointer (OCachePointer) tracks amount of referents if no one references this pointer, it frees referenced page.

Obviously caches work in multithreaded environment, so to prevent data inconsistencies each page is not accessed directly. Read cache returns data structure which is called cache pointer. This pointer contains pointer to the page and lock object. Cache user should acquire read or write lock before it will use this page. The same read lock is acquired by write cache for each page in group before flush, so inconsistent data will not be flushed to the disk. There is interesting nuance here, write cache tries to acquire read lock and if it is used by cache user it will not wait but will try to flush other group. 