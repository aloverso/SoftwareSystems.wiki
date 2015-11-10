For my deep dive, I created a [presentation](http://prezi.com/ghbdqruvdwom/?utm_campaign=share&utm_medium=copy&rc=ex0share) to teach the basics of garbage collection. I also found a [walk-through](http://journal.stuffwithstuff.com/2013/12/08/babys-first-garbage-collector/) of how to implement a basic mark-sweep garbage collector in C, which we completed as an exercise.

The presentation is summarized below.

**[Overview](#what-is-garbage-collection) | [Methods](#some-garbage-collection-methods) | [Guess the Method](#guess-the-gc-method) | [Why Not in C?](#why-doesnt-c-have-garbage-collection)**

---------------------------------------------------------------------------------------------------------
###What is Garbage Collection?
[Back to Top](#)

Automatic memory management.  Reclaims memory from objects no longer being used by a program.

**Pros**: Automatic!  Less work and fewer mistakes to worry about for the programmer (such as dangling pointers, double free bugs, and memory leaks).

**Cons**: Can take a significant portion of total processing time and negatively affect performance.

---------------------------------------------------------------------------------------------------------
###Some Garbage Collection Methods
[Back to Top](#)

####Mark Sweep
Sweeps program, marks all reachable objects, frees objects that haven't been marked.

**Con**: Entire system must be suspended during collection.  Causes programs to somewhat randomly "freeze," and makes real-time applications impossible.

**Pros**: Can clear cycles.

####Copying Collection
Heap is divided in two, one half used at a time.  When used half is full, copy used object to other half, free those left in orignal half.

**Cons**: Has to stop program to move objects in the heap.  Has to change the addresses that objects point to.

**Pro**:  If size of used memory is smaller than half the heap, no copying is necessary.

####Reference Counting
Each object has a counter of references and is freed once the count reaches zero.

**Cons**: Extra space used to store reference counter. If two or more objects reference each other, create a cycle such that they can't be collected.

**Pros**: Guarantees objects are destroyed as soon as unreachable. Program doesn't need to stop.

---------------------------------------------------------------------------------------------------------
###Guess the GC Method
[Back to Top](#)

![Copying collection](http://www.memorymanagement.org/_images/copying.svg)

![Mark sweep](https://plumbr.eu/wp-content/uploads/2015/05/Java-GC-mark-and-sweep.png)

![Reference counting](https://plumbr.eu/wp-content/uploads/2015/05/Java-GC-counting-references1.png)

---------------------------------------------------------------------------------------------------------
###Why Doesn't C Have Garbage Collection?
[Back to Top](#)

Performance vs. convenience trade-off.  Without garbage collection, programs have less overhead and run more efficiently and reliably.

However, if you really want a garbage collector for C, some do exist.  The most well known is [**Boehm GC**](http://www.hboehm.info/gc/), which utilizes mark sweep.