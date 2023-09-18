
## Need for Caching
* When the ARM architecture was first developed, the clock speed of the processor and the access speeds of memory were broadly similar
* Processor cores today are much more complicated and can be clocked orders of magnitude faster. However, the frequency of external buses and of memory devices has not scaled to the same extent

<br />
 
## What is Cache ?
* A cache is a small, fast block of memory that sits between the core and main memory. It holds copies of items in main memory.
* Accesses to the cache memory occur significantly faster than those to main memory.
* Whenever the core reads or writes a particular address, it first looks for it in the cache. 
* If it finds the address in the cache, it uses the data in the cache, rather than performing an access to main memory.
* This significantly increases the potential performance of the system, by reducing the effect of slow external memory access times. 
* It also reduces the power consumption of the system, by avoiding the need to drive external signals.

<br />

## A Basic Cache Arrangement
* The Cortex-A53 and Cortex-A57 processors are normally implemented with two or more levels of cache, that is a **small L1 Instruction and Data cache and a larger, unified L2 cache which is shared between multiple cores in a cluster**.
* Additionally, there can be an **external L3 cache as an external hardware block, shared between clusters**.
![image](https://github.com/varunraj150/ARM/assets/28842467/dc771278-61fc-4dfd-9580-a21de2e39f46)
* The initial access that provided the data to the cache is no faster than normal. 
* It is any subsequent accesses to the cached values that are faster, and it is from this that the performance increase derives. 
* The core hardware checks all instruction fetches and data reads or writes in the cache, although you must mark some parts of memory, such as those containing peripheral devices, for example, as non-cacheable. Because the cache holds only a subset of main memory, you require a way to determine quickly whether the address you are looking for is in the cache.

<br />

### Cache Coherence
* Occasionally, data and instructions in the cache and data in external memory might not be the same; this is because the processor can update the cache contents, which have not yet been written back to main memory(DDR). 
* Alternatively, an agent might update main memory after a core has taken its own copy. This is a problem with coherency, which is described in . This can be a particular problem when you have multiple cores or memory agents such as an external DMA controller.

<br />

## CPU Cache Implementation Details
* The main caches of **ARM cores** are always implemented using a **set of associative caches**
* This significantly reduces the likelihood of the **cache thrashing** seen with **direct mapped caches**
> Cache thrash is caused by an ongoing computer activity that fails to progress due to excessive use of resources or conflicts in the caching system
* Improving program execution speed and giving more deterministic execution. It comes at the cost of increased hardware complexity and a slight increase in power, because multiple tags are compared on each cycle.

<br />

### Set-Associative Cache 
It would be possible to implement a cache where each cache line can hold a copy of any memory location. This is called a fully associative cache. To access a cache line the processor core would have to compare the tags of each and every cache line with the tag for the requested address. The tag would be comprised of the entire part of the address which is not the offset into the cache line (that means, S in the figure on Section 3.2 is zero). 

There are caches which are implemented like this but, by looking at the numbers for an L2 in use today, will show that this is impractical. Given a 4MB cache with 64B cache lines the cache would have 65,536 entries. To achieve adequate performance the cache logic would have to be able to pick from all these entries the one matching a given tag in just a few cycles. The effort to implement this would be enormous. 

![cpumemory 70](https://github.com/varunraj150/ARM/assets/28842467/b602a665-7de7-4cd8-9d62-658b7139731d)


## Reference
1. https://developer.arm.com/documentation/den0024/a/Caches  
2. https://courses.cs.washington.edu/courses/cse378/09au/lectures/cse378au09-19.pdf  
3. www.vlsiip.com/cache/cache_0003.html  
4. https://www.rfwireless-world.com/Tutorials/ARM-tutorial-P6.html  
5. https://lwn.net/Articles/252125/  

