# Garbage Collector (GC)

- Part of the [.Net runtime](DotnetRuntime)
- 

- When we start an application, Dotnet allocates us a bunch of memory, and then manages the memory.
  - The "manged heap"
  -  When we create variables, they are allocated into this pre-allocated memory.
- GC Periodically checks for memory that is no longer referenced, and frees this up.


- Allocating memory is fast - it's just adding a pointer

## What to Garbage Collect?

 - The GC builds a graph of all of the objects that are reachable from the application roots.
   - If the objects are unreachable then the GC will remove the objects, release memory, and compacts the heap
   - It takes time to scan all the objects

### Generations

Because the GC takes time to scan all the objects, it divides the heap into "Generations".

Generation 0 - Short-lived objects (e.g. local variables).
Generation 1 - In-between objects
Generation 2 - Long lived objects (e.g. stuff that is needed for apps lifetime)

The lower the generation, the more often GC will run.
If the object is still alive in Generation 0 when GC happens, it will move to the next generation.

If object in generation 2 is still reachable, it will stay in generation 2.

## Large Object Heap

This is a special segment of the heap for objects that are > 85kB.

- GC only runs on full GC
- This part of the heap isn't compacted (by default)
- Can cause `OutOfMemoryException` where memory isn't compacted (32bit only?)

## When is GC run?

This is a little vague, but usually:

- Out of memory conditions
- After some significant allocation of memory (e.g. if x is allocated since the last GC)
- Failure of allocating some resources internal to dotnet
- When triggered from profiler API
- Forced - when calling methods from System.GC
- When an application moved to the background

> GC isn't actually guarunteed to run!!


## References

https://www.youtube.com/watch?v=9FEfy9y0fFQ