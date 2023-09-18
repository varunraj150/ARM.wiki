
## 1. Need for Caching
* When the ARM architecture was first developed, the clock speed of the processor and the access speeds of memory were broadly similar
* Processor cores today are much more complicated and can be clocked orders of magnitude faster. However, the frequency of external buses and of memory devices has not scaled to the same extent

<br />
 
## 2. What is Cache ?
* A cache is a small, fast block of memory that sits between the core and main memory. It holds copies of items in main memory.
* Accesses to the cache memory occur significantly faster than those to main memory.
* Whenever the core reads or writes a particular address, it first looks for it in the cache. 
* If it finds the address in the cache, it uses the data in the cache, rather than performing an access to main memory.
* This significantly increases the potential performance of the system, by reducing the effect of slow external memory access times. 
* It also reduces the power consumption of the system, by avoiding the need to drive external signals.

<br />

## 3. A Basic Cache Arrangement
* The Cortex-A53 and Cortex-A57 processors are normally implemented with two or more levels of cache, that is a **small L1 Instruction and Data cache and a larger, unified L2 cache which is shared between multiple cores in a cluster**.
* Additionally, there can be an **external L3 cache as an external hardware block, shared between clusters**.
![image](https://github.com/varunraj150/ARM/assets/28842467/dc771278-61fc-4dfd-9580-a21de2e39f46)
* The initial access that provided the data to the cache is no faster than normal. 
* It is any subsequent accesses to the cached values that are faster, and it is from this that the performance increase derives. 
* The core hardware checks all instruction fetches and data reads or writes in the cache, although you must mark some parts of memory, such as those containing peripheral devices, for example, as non-cacheable. Because the cache holds only a subset of main memory, you require a way to determine quickly whether the address you are looking for is in the cache.

<br />

### 3.1 Cache Coherence
* Occasionally, data and instructions in the cache and data in external memory might not be the same; this is because the processor can update the cache contents, which have not yet been written back to main memory(DDR). 
* Alternatively, an agent might update main memory after a core has taken its own copy. This is a problem with coherency, which is described in . This can be a particular problem when you have multiple cores or memory agents such as an external DMA controller.

<br />

## 4. CPU Cache Implementation Details
* The main caches of **ARM cores** are always implemented using a **set of associative caches**
* This significantly reduces the likelihood of the **cache thrashing** seen with **direct mapped caches**
> Cache thrash is caused by an ongoing computer activity that fails to progress due to excessive use of resources or conflicts in the caching system
* Improving program execution speed and giving more deterministic execution. It comes at the cost of increased hardware complexity and a slight increase in power, because multiple tags are compared on each cycle.

<br />

### 4.1.1 Direct-Mapped Cache
A direct-mapped cache is a simple solution, but there is a design cost inherent in having
a single location available to store a value from main memory. Direct-mapped caches are subject to *high levels of thrashing*
> [!IMPORTANT]
>  thrashing—a software battle for the same location in cache memory.
The result of thrashing is the repeated loading and eviction of a cache line. The loading and
eviction result from program elements being placed in main memory at addresses that map
to the same cache line in cache memory

A given memory block can be mapped into one and only cache line.

Block identification: let the main memory contains n blocks(which require log2(n)) and cache contains m blocks, so n/m different blocks of memory can be mapped (at different times) to a cache block. Each cache block has a tag saying which block of memory is currently present in it, each cache block also contain a valid bit to ensure whether a memory block is in the cache block currently.

    Number of bits in the tag: log2(n/m)
    Number of sets in the Cache: m
    Number of bits to identify the correct set: log2(m)

The memory address is divided into 3 parts- tag(most MSB), index, block offset(most LSB) in order to do the cache mapping.

![image](https://github.com/varunraj150/ARM/assets/28842467/80f40f59-1b97-41fe-a55b-51aefcbf7ee1)

Select set using index, block from set using tag.
Select location from block using block offset.
tag + index = block address

Diagram of a direct mapped cache (here main memory address is of 32 bits and it gives a data chunk of 32 bits at a time):

![image](https://github.com/varunraj150/ARM/assets/28842467/55419e40-e5e8-49e9-87ad-4fcbaf6c2dc4)


If a miss occur CPU bring the block from the main memory to the cache, if there is no free block in the corresponding set it replaces a block and put the new one. CPU uses different replacement policies to decide which block is to replace. The disadvantage of the direct mapped cache is that it is easy to build, but suffer the most from thrashing due to the 'conflict misses' giving more miss penalty.
Design issues:

Bellow is a simple cache which holds 1024 words or 4KB, memory address is 32 bits. The tag from the cache is compared against the most significant bits of the address to determine whether the entry in the cache corresponds to the requested address as the cache has 210 or 1024 words and a block size of one word, 10 bits are used to index the cache, leaving 32-10-2=20 bits to be compared against the tag. If the tag and the most significant 20 bits of the address are equal and the valid bit is on then the request hits in the cache otherwise miss occurs. No replacement policy has been implemented in the circuit.

![image](https://github.com/varunraj150/ARM/assets/28842467/0535caeb-bce0-443a-9aed-d536ed286130)  
  
### 4.1.2 Disadvantage of direct mapping
* The direct-mapped cache is easy: indices and offsets can be computed with bit operators, because each memory address belongs in exactly one block.
* However, this isn’t really flexible. If a program uses addresses 2, 6, 2, 6, 2, ..., then each access will result in a cache miss and a load into cache block 2
* This cache has four blocks, but direct mapping might not let us use all of them This can result in more misses than we might like

<br />

### 4.2
A fully associative cache permits data to be stored in any cache block, instead of forcing each memory address into one particular block
* When data is fetched from memory, it can be placed in any unused block of the cache
* This way we’ll never have a conflict between two or more memory addresses which map to a single cache block
In the previous example, we might put memory address
2 in cache block 2, and address 6 in block 3. Then
subsequent repeated accesses to 2 and 6 would all
be hits instead of misses
If all the blocks are already in use, it’s usually best to
replace the least recently used one, assuming that if
it hasn’t been used it in a while, it won’t be needed
again anytime soon

| | Direct-mapping | Associative Mapping | Set-Associative Mapping |
| --- | --- | --- | --- |
| Advantages | 1. Simplest type of mapping <br /> 2. Fast as only tag field matching is required while searching for a word. <br /> 3. It is comparatively less expensive than associative mapping. | 1. It is fast. <br /> 2. Easy to implement | 1. It gives better performance than the direct and associative mapping techniques. |
| Disadvantages | 1. It gives low performance because of the replacement for data-tag value. | 1. Expensive because it needs to store address along with the data. | 1. It is most expensive as with the increase in set size cost also increases.


<br />

## Reference
1. https://developer.arm.com/documentation/den0024/a/Caches  
2. https://courses.cs.washington.edu/courses/cse378/09au/lectures/cse378au09-19.pdf  
3. www.vlsiip.com/cache/cache_0003.html  
4. https://www.rfwireless-world.com/Tutorials/ARM-tutorial-P6.html  
5. https://lwn.net/Articles/252125/  
6. http://vlabs.iitkgp.ernet.in/coa/exp11/index.html  
7. https://www.baeldung.com/cs/cache-direct-mapping  
8. https://faculty.etsu.edu/tarnoff/labs4717/x86_sim/direct.html  

<br />

# Videos
1. (Direct Memory Mapping to Cache) [https://www.youtube.com/watch?v=V_QS1HzJ8Bc&t=357s]  

