# Boxing and Unboxing

## Boxing

The implicit conversion of a value type (e.g. int, float) to a reference type (object) on the heap rather than on the stack.

## UnBoxing

Explicitly converting the reference type back to a value type, from the heap and putting back onto the stack.

`int unboxed = (int)boxed;`

Try to avoid the boxing and unboxing.