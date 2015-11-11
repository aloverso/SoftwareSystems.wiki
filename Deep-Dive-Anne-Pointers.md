This Deep Dive focused on exploring pointers - reiterating some of what we already learned, exploring some deeper applications, and other results of how pointers function in C.

## What's up with that asterisk?

the * looks up the value that exists at an address

& is the address
```
int *i_ptr, **i_ptr_ptr; // declares pointers
int i = 42; // creates int
i_ptr = &i; // i_ptr points to address of i
i_ptr_ptr = &i_ptr; // i_ptr_ptr points to address of i_ptr
printf("%d\n", **i_ptr_ptr); // prints 42
```

### Exercise: What is the value of each of these expressions (and which are the same?)
- i
- &i
- i_ptr
- *i_ptr
- &i_ptr
- i_ptr_ptr
- &i_ptr_ptr
- *i_ptr_ptr
- **i_ptr_ptr

## Example: Using Pointers with `malloc`

```
int *i_ptr = malloc(sizeof(*i_ptr)); // allocates da space
*i_ptr = 42; // assigns the VALUE of pointer to 42 (*)
printf("%d\n", *i_ptr); // prints value of pointer
```

as opposed to:

```
int *i_ptr = 42; // does not work!
printf("%d\n", *i_ptr); // prints value of pointer
```

## Exercise: Why does this print 6?

```
int a[] = {1,2,3,4,5,6};
printf("%d\n", 5[a]);
```

Answer: Because in C, arrays are stored at the address of their first value, and asking for a[5] tells the computer to look at the location of a, plus 5, which is *(a+5). Because of commutative property, that’s the same as *(5+a), which translates to 5[a].

## Pointers and Arrays

When you declare an array, it’s really just 
pointing to the address of the first element

```	
int i_arr[3];
int *p;
p = i_arr; // this works because i_arr is actually &i_arr[0]
```

Hence, these are equivalent function declarations:

```
int my_func (int *param);
int my_func (int param[]);
```

## Pointers and chars

Pointers and arrays get treated the same in a lot of ways.  This is what allows us to use char * to refer to character arrays (strings)

```
char a[] = “hello”; // can be modified
char *b = “hello”; // read-only
int my_func(char c[]); // c acts as pointer in function
```

## Types of Pointers

#### Null pointers
Don't point to anything

#### Dangling pointers
Point to dead stuff

```
char *dp = NULL;
   {
       char c;
       dp = &c;
   } 
// c falls out of scope 
// dp is now a dangling pointer
```

#### Void/generic pointers
Can point to any type of data

```
void *ptr;    // ptr is declared as Void pointer
char c = ‘a’;
int i = 1;
float f = 2.0;
ptr = &c;  // valid
ptr = &f;  // valid
ptr = &i;  // valid
```

But, they need to be cast before being dereferenced - you need to keep track of what data type it's storing
```
printf(“%d\n”, *((int*)ptr))
```

#### Wild Pointers
are uninitialized pointers

```
int *p; // A WILD POINTER APPEARS!
p = malloc(sizeof(*p)) // the wild pointer has been tamed!
*p = 12; // if I did this w/o taming the pointer: SEGFAULT
```

#### Honorable Mentions
Near pointers, far pointers, huge pointers are all types for older computer systems or architectures

## Declaring Pointers - placement of the asterisk
It's generally good practice to place the asterisk directly next to the variable name (as opposed to the type declaration)

```
int* i; // i is a pointer. this is valid, but not recommended because:
int* i, j, k; // only i is a pointer, but this is not clear by the declaration
int *i, *j, *k; // all are pointers
```

## Practice Exercise

The `sleep.c` file ([link here](https://github.com/aloverso/SoftwareSystems/tree/master/deep_dives/anne_pointerz)) contains a wild amount of outright wrong pointer usage.  Try to fix the function, and try to do as much as you can without looking at the compiler errors for guidance.  The `sleep_sol.c` file contains the solution.