# ThinkOS Chapter 7

##### 1) What happens if a program writes a new value into the program counter?

The program counter usually gets changed when a jump or branch occurs in a program, which causes the flow of execution to jump to another point.  Because the program counter stores the address of the next instruction in memory, changing it changes the flow of execution.

##### 2) What is the fundamental problem caches are meant to solve?

It takes a long time to fetch data from memory the will usually be the longest step in the process of completing an instruction. In order to decrease this transfer time, we have a “cache”, which is a smaller and faster memory to allow instructions that are used more often to be fetched more quickly.

##### 3) If cache access time is 1 ns and memory access time is 10 ns, what is the average access time of a program with hit rate 50%?  How about 90%?

h(Th) + m(Tm) = .5(1) + .5(10) = 5.5ns avg access time
h(Th) + m(Tm) = .9(1) + .1(10) = 1.9ns avg access time

##### 4) The book gives several examples of programming language features, like loops, that tend to improve locality in the access pattern of instructions and/or data.  Can you think of other examples?  Or counter-examples that might decrease locality?

Functions that call other functions that aren’t near each other might decrease locality. Recursion could improve locality, since the function is inherently near itself.

##### 5)  If you refactor a program to improve locality, would you say the program is "cache aware"?  Why not?

A program that improves locality would allow the cache to store information more effectively, since it could assume that the next relevant bits of information would be close by. This could allow less misses to the cache because of better prediction of the information that would be needed next.

##### 6) See if you can estimate the cost of a memory cache by comparing the prices of two similar CPUs with different cache sizes.

The Intel® - Core™ i7-4790K 4.0GHz Processor - Multi costs $340 and has 8MB of cache.
The Intel® - Core™ i7-5930K 3.5GHz Processor - Multi costs $590 and has 15MB of cache.

Ignoring any price difference caused by the different processor speeds, 7MB of extra cache seems to cost about $150.  Therefore, a cache seems to be about $20/MB.

##### 7) Why are cache policies generally more complex at the bottom of the memory hierarchy?

Because you don’t want it to be top-heavy.  It will fall over.
The top of the cache is extremely quick to access, so if you’re accessing something from the top the access algorithm should be simple. Near the bottom, you have more time because it takes longer to access things at the bottom of the cache, and you can design a more complex policy based on decisions that take time to process.

##### 8) Can you think of a strategy operating systems could use to avoid thrashing or recover when it occurs?

Don’t listen to metal.
One possible strategy to avoid thrashing if it is about to occur, or to recover from thrashing when it does occur, would be to detect an increase in paging and then block or kill processes until the system is responsive again.


##### Run the cache code on your laptop or another computer and see if you can infer the cache size and block size.  If you can find the technical specifications for your computer, see if your inferences are right.  In the SoftwareSystems repository, look in lecture14. Read cache.c.  Run make and ./cache.  Run python graph_data.py to see the results.  What can you infer about the cache structure on your computer?

Results of running `cache.c` and `graph_results.py` on Ubuntu VM (windows is intel core i7): 

![](http://i.imgur.com/0dn5qPb.png)

On Mac, running 2.5GHz Intel Core i5:

![](http://i.imgur.com/mG4NNYU.png)

Anything smaller than 2^21B is pretty good, and then from there things start having large miss times.  2^21 B means we can infer a cache size of 2 MiB.

Just as the example in the book, When the stride is 8, 16, or 32 B, cache performance is good. At 64 B it starts to degrade, with an average miss penalty of about 12ns.  Can we infer that the block size is 128 B?



