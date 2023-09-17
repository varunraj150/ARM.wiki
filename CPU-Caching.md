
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

## A Basic Cache Arrangement
![image](https://github.com/varunraj150/ARM/assets/28842467/dc771278-61fc-4dfd-9580-a21de2e39f46)

### Reference
1. https://developer.arm.com/documentation/den0024/a/Caches
2. https://courses.cs.washington.edu/courses/cse378/09au/lectures/cse378au09-19.pdf  
3. www.vlsiip.com/cache/cache_0003.html  
4. https://www.rfwireless-world.com/Tutorials/ARM-tutorial-P6.html  

