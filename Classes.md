* Each class can be used in [the new statement](https://github.com/iluha168/h/wiki/Syntax/_edit#call-arguments).
* Each class must have destructor and constructor (even if they do nothing).
***
## Built-in classes of the h programming language:
_Note: listed in chronological order!_
* ### [Window](https://github.com/iluha168/h/wiki/Window-class)
* ### [Number](https://github.com/iluha168/h/wiki/Number-class)
* ### [String](https://github.com/iluha168/h/wiki/String-class)
* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class)
* ### [Boolean](https://github.com/iluha168/h/wiki/Boolean-class)
* ### [Array](https://github.com/iluha168/h/wiki/Array-class)
## Classes that stay on the event loop:
Objects instantiated from these classes do not get destroyed with the local scope. Instead they have a specific condition when to destruct.
* [Window](https://github.com/iluha168/h/wiki/Window-class) - needs to be closed by user or the script