# ThinkOS Chapter 8

##### 1) What is the kernel's most basic task?
It’s an interrupt handler.

#####2) When an interrupt occurs, what part of the hardware state is saved by hardware?
The program counter and the flag register, along with any pertinent values into registers. Basically, it’s all the information needed to allow the process to resume its instructions after the interrupt is over.

#####3) What is the difference between an interrupt and a context switch?
After a general interrupt, the kernel resumes the process it was handling before the interrupt. In a context switch, the kernel switches to a different task. Ergo, context *switch*.

#####4) Give an example of an event that might cause a process to move from the blocked to the ready state.
If a process was waiting for input from the user, and finally received that input, it would be moved from the blocked state to the ready state.

#####5) Why might a scheduler want to give higher priority to an I/O bound process?
Because most of the time, it will be waiting for input from the user, and it won’t be able to do anything else until it receives that input.

#####When I make French toast, I usually make a batch of 12 slices.  But my griddle only has room for 8 slices.  Each piece of toast has to cook for 5 minutes on each side.  How can I schedule 12 slices onto 8 "cores" to minimize the elapsed time to cook all 12 slices?  (Note: this question is not hypothetical; this is really how I make French toast.)

Doing the math, you have 12 slices of french toast, each with 2 sides, which means 24 sides of french toast to be cooked.  Each side needs 5 minutes of cooking time, so that’s 120 minutes of cooking.  Since we have 8 slots, that means the ideal solution would do 15 minutes of cooking.  From this, we know the ideal solution happens in 15 minutes, or 3 “batches”.
We can make this happen by cooking the first side 8 pieces of toast on the 8 slots.  When the first side is cooked, we flip 4 of them over and start cooking the second side.  For the other 4, we take them off and cook the first side of the as-of-yet uncooked slices in those slots.  When these 5 minutes are up, the first batch of 4 is done on both sides, and we take them off (and serve them up to the waiting crowd of hungry SoftSys students).  In these 4 vacated slots, we put the 4 pieces with one side cooked that we took off the griddle 5 minutes ago.  We also flip the ones on the other side.  After 5 more minutes (a total of 3 rounds of cooking, or 15 minutes), all 12 french toasts are done.
