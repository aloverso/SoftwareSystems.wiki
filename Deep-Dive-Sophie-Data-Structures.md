We can categorize data structures into three groups:
* [Basic Type](#basic)
* [Composite Types](#composite)
* [Abstract Types](#abstract)

##Primitives
Primitives types are basic building blocks provided by the programming language. (Think alphanumerics)
Built-in type is a data type that the programming language provides built-in support. (Python’s tuples, Lisp’s rational numbers)

An int primitive varies in the amount of information it can store based on its length.

| Bits |            Name |         Range | C/C++ Implementation |
|-----|----------------|--------------|----------------------|
| 8    | byte, octet     | -2<sup>7</sup> to 2<sup>7</sup>-1  | int8_t, char         |
|      |                 | 2<sup>8 - 1 | uint8_t, char        |
| 16   | word, short     |-2<sup>15</sup> to 2<sup>15</sup>-1 | int16_t, short, int  |
|      |                 | 2<sup>16 - 1| uint16_t             |
| 32   | word, long, int | -2<sup>31</sup> to 2<sup>31</sup>-1| int32_t, int, long   |
|      |                 | 2<sup>32 - 1| uint32_t             |

Other types include:
Booleans:
Only encode true/false. In C++, bool can be implicitly converted to int (i.e true+true=2)

Char:
In C, char is the smallest addressable unit of memory (8 bits)
Strings are a series of characters. Can be implemented as an array of chars with delimiter at the end for termination (usually NUL). Languages have their own string implementation methods.


##Composite

The name “composite” comes from the fact that the data type is constructed by the primitive data types of the languages. 

Array:
Is a collection of elements (values or variables) that can be selected by one or more indices computed at run time. You can have 1 dimensional (vector type) or multi-dimensional (matrix type) arrays.
Can be implemented by an array data structure, but also by other means like hash tables, linked lists, or search trees.

Array:
An array data structure is modeled like so:
get(A, I): gets data stored in array A at tuple integer index I
set(A, I, V): sets value V in array A at index I
The get and set operations are required to satisfy
get(set(A, I, V), I) = V: elements behave like variables
get(set(A, I, V), J) = get(A, J) if I != J: storing a value in one index doesn’t affect value of other elements

Array:
Arrays allow random access, compared to lists that allow sequential access. 
In languages not Python, an array is a pointer to the the first element. To access other elements of the array, we add an offset.

Record:
Also know as struct, compound data, or tuple(depending on the implementation language).
Distinguished from arrays because the number of fields is fixed, each field has a name, and may be of different types.
An object in OOP is essentially a record with methods specialized to handle that record.

Record:
A sample implementation:
`struct Date {`
   `int year;`
   `int month;`
   `int day;`
`};`

Then to use the struct:

`Date birthday;`
`birthday.year = 1995;`
`birthday.month = 4;`
`birthday.day = 3;`


Structs can be nested.

Union:
A union is a value that may have several representations or data types. It’s different from a struct because unions only hold one value at any time.
Thus, the size of a union is the size of its largest data member.


Union:
`struct Test`
`{  `
    `enum {char, int, float} flags;`
    `union {`
        `int ival;`
        `float fval;`
        `char *sval;`
    `} ;`
`} Test;`

In a union, all the data members are mapped to the same address. Hence it only stores one thing at a time.
To use:

`Test t = {int, 64}`
`printf(t.ival)`
`>>64`


##Abstract

An abstract data type is defined by its behavior from the POV of the user of the data. It’s a mathematical model, in contrast to a data structure which is a representation of data in the POV of an implementer.
i.e 
arrays are defined in C as a pointer that can be offset to access everything else in an array
a queue is an implementation of a linked list by the user to allow FIFO data flow


List:
Is an ordered sequence of values, where a value may occur more than once. It is derived from the concept of a finite sequence from a potentially infinite stream.
Implementation of a list data type is different per language. Typically implemented as linked lists or arrays.


Associative Array
AKA: map, symbol table, dictionay
Is a collection of (key, value) pairs such that a key appears only once per collection
Typically implemented as a hash table, where the hash of a key is the pointer to the value. However, in the hash solution, one must be prepared for hash collisions.

Stack:
Is a collection of elements with two principle operations.
push: adds an element to the collection
pop: which removes the last element added.
Hence, this data type is LIFO. If an element is pushed when the stack is full, we get stack overflow.

Stack:
In high level languages, stacks are implemented through linked lists or arrays.

```
structure stack:
    maxsize : integer
    top : integer
    items : array of item

procedure initialize(stk : stack, size : integer):
    stk.items ← new array of size items, initially empty
    stk.maxsize ← size
    stk.top ← 0
```

```
structure frame:
    data : item
    next : frame or nil

structure stack:
    head : frame or nil
    size : integer

procedure initialize(stk : stack):
    stk.head ← nil
    stk.size ← 0
```


Queue:
Additions are added to the end of the collection, and data is extracted from the top of the collection.
Theoretically, a queue does not have a specific capacity. Elements can always be added or removed from the queue. 
Queues are typically implemented as linked/doubly linked lists. Operations are completed in O(1) time.

Dequeue:
Basically a queue that allows pushing and popping from both ends of the queue. One can think of stacks and queues as specializations of dequeues.
Dynamic arrays or doubly linked lists are good implementations of dequeues.

Priority Queue:
Data is inserted with a specified priority, and the higher priority objects are retrieved first from the queue. 
Typically implemented using heaps, though other methods are possible as well.

Tree:
A tree has a root value and substructures of nodes with children. It is a group of nodes, where each node has a value and a list of references to other nodes. No two references may point to the same node.  (i.e no child node has two parent nodes)

Heap:
Is a specialized tree based structure with a heap property, where:
If A is a parent node of B then the key of node A is ordered with respect to the key of node B. The same ordering applies across the heap.

It is typically implemented as an implicit data structure using an array.

Heap:
The highest priority item is always at the root of the heap. Thus, it is one of the best ways to implement a priority queue.
Heaps can be classified as either “max heap” or “min heap”. In a max heap, the parent nodes are always greater or equal to the children and the highest node is the root. Reverse for min heap.

