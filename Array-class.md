# class [Array](https://github.com/iluha168/h/wiki/Array-class)
## Value
Represents a number of other objects.
## Literal
Syntax:
```h
[expression, expression2, expressionN]
```
Expressions get evaluated and put into the array in the specified order.
## Methods
* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [Array](https://github.com/iluha168/h/wiki/Array-class).constructor([...anything])
Creates an array from all the passed objects.
* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [Array](https://github.com/iluha168/h/wiki/Array-class).destructor()
Does nothing. Returns the passed object.
* ### [String](https://github.com/iluha168/h/wiki/String-class) [Array](https://github.com/iluha168/h/wiki/Array-class).toString()
Returns all objects as strings, separated with ``,`` within square brackets (``[`` and ``]``).
<!-- -->
_Notes:_
* _Maximum level of recursion depth is 5. When it's reached, ``[...]`` is returned._
* _Maximum amount of elements to stringify is 10. Other N elements are converted to ``..N more items``_.
* ### [Array](https://github.com/iluha168/h/wiki/Array-class) [Array](https://github.com/iluha168/h/wiki/Array-class).push([...anything])
Adds all passed elements to the end of existing array. Returns the array.

## Operators
* ### anything [Array](https://github.com/iluha168/h/wiki/Array-class).\[\]([Number](https://github.com/iluha168/h/wiki/Number-class))
Returns stored element at position specified by the real part of passed number.
<!-- -->
_Notes:_
* _Non-integer values are rounded down._