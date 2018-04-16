# Stack Vs Heap

Each thread has it's own `stack` but the `heap` will be shared.

## Stack

Variables on the stack are `Value types`.


## Heap

Variables on the heap are `Reference types`.

We don't have direct access to the memory on the heap, we access via variables on the stack.

## So how does it work

`List list;` allocates memory to the stack,

If we do `list = new List()` allocates memory to the heap, and changes the pointer in the stack to point to it.

When we leave a method, anything that was on the stack for that is removed.

## What happens when we don't have things on the heap that aren't referenced by the stack

Eventually they will be [Garbace Collected](GarbageCollection).

## References

- My memory 