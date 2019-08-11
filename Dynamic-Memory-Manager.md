### Design two new dynamic memory managers and compare their performance with three previous versions. 

#### Three previous versions are:
1. a simple allocator that never frees its storage.
2. call the underlying malloc(), realloc(), and free() funcitons and do not use surrogate function(allocate large space pool first).
3. based on K&R but adapted to use surrogate function for its space

#### Two new versions are:
1. implicit free list dynamic memory manager
2. explicit free list dynamic memory manager

When design the new dynamic manager, this project isolates functions from the actual dynamic memory manager through surrogate function. The surrogate function allocates a large pool using malloc() which will be used to allocate storage. 

Each block now also have a duplicate header at the end of the block. This makes it possible to quickly check whether adjacent free blocks can be coalesced. The header have just a size and the lowest bit is borrowed to indicate allocation status.  Safeguards is added to ensure that it is not possible to free storage that was already freed or storage that is not part of the heap.

The implicit version is without an actual free list. It looks for free space by scanning all storage bocks.
The explicit version uses the space in the block payload area to store pointers to the next and previous node in the free list. 

The order of free nodes on the free list is also considered. This project tries both of "first fit" strategy and "best fit" strategy and benchmarks the difference in performance.

Test files are added to test performance of different dynamic memory manager. The test program takes one or more data (".rep") files that it uses to exercise the memory allocation functions. The program shows a sumary report at the result. 

#### The performance is as follows:

mm_simple_heap.c 
index  leaks errors     ops      secs    Kops  file
    1      0      0      12  0.000043     279  ../short1-bal.rep


mm_malloc_heap.c 
index  leaks errors     ops      secs    Kops  file
    1      0      0      12  0.000042     285  ../short1-bal.rep
    
    
mm_kr_heap.c 
index  leaks errors     ops      secs    Kops  file
1      0      0      12  0.000045     266  ../short1-bal.rep


mm_dlink_implicit_firstCase_heap.c
index  leaks errors     ops      secs    Kops  file
    1      0      0      12  0.000043     279  ../short1-bal.rep
    
 
mm_dlink_explicit_firstCase_heap.c 
index  leaks errors     ops      secs    Kops  file
    1      0      0      12  0.000042     285  ../short1-bal.rep

mm_dlink_explicit_bestCase_heap.c 
index  leaks errors     ops      secs    Kops  file
    1      0      0      12  0.000048     249  ../short1-bal.rep
