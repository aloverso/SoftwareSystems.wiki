# ThinkOS Chapter 6

#####1. Which memory management functions would you expect to take constant time?  Which ones take time proportional to the size of the allocated chunk?

`malloc` and `free` are constant, but `calloc` and `realloc` scale with the size of the allocated chunk. The first two simply allocate then return a pointer address, but `calloc` and `realloc` do work on the chunk of memory.

**2. For each of the following memory errors, give an example of something that might go wrong:**

a) Reading from unallocated memory.
	Segfault (maybe if you’re lucky), or it reads whatever happens to be there.
b) Writing to unallocated memory.
	You’ll lose the data once you leave the scope (and then cry when you try to read it later).
c) Reading from a freed chunk.
	Reading garbage/random data.
d) Writing to a freed chunk.
	Nothing, until something tries to read the information from the freed chunk and receives random data.
e) Failing to free a chunk that is no longer needed.
	Memory leak.  If you have a big program that runs for a long time and a lot of memory leaks, you could eventually run out of physical memory.

All memory errors will also earn the programmer a “paddling.”

**3. Run `ps aux --sort rss` to see a list of processes sorted by RSS, which is "resident set size", the amount of physical memory a process has.  Which processes are using the most memory?**

For Raagini, Firefox is using the most memory by a long shot (21.9%). The next process that uses the most memory is Compiz, which is a compositing manager for Ubuntu (meaning it makes the desktop pretty and have nice effects). For Anne, sublime text is by far using the most memory (15%!!!!), because she has 55 sublime tabs open.  Also, Python seems to be using a lot of memory.  Haley has 7 chrome tabs using a bunch of memory, closely followed by sublime.  Nothing takes up more than 3.1% of memory (she apparently has a ton of memory - this might have to do with that it's a partition, not a VM?).

**4. What's wrong with allocating a large number of small chunks?  What can you do to mitigate the problem?**

Space overhead and fragmentation. With `malloc`, each chunk has a boundary tag and free list that takes up at least 16 bytes. Additionally, with many small chunks, memory will be placed in lots of different places so large chunks of space are no longer available. To fix this, most operating systems do a periodic disk defragmentation to clean up fragments and place all the parts of a file together.

