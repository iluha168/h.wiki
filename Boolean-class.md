# class [Boolean](https://github.com/iluha168/h/wiki/Boolean-class)
## Value
Represents either true or false. Learn more: [wikipedia](https://en.wikipedia.org/wiki/Boolean_data_type).
## Literal
Syntax:
* ``true``
* ``false``
<!-- -->
Self-explanatory.
## Methods
* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [Boolean](https://github.com/iluha168/h/wiki/Boolean-class).constructor()
Assigns false to the passed object.
* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [Boolean](https://github.com/iluha168/h/wiki/Boolean-class).destructor()
Does nothing. Returns the passed object.
* ### [String](https://github.com/iluha168/h/wiki/String-class) [Boolean](https://github.com/iluha168/h/wiki/Boolean-class).toString()
Returns "true" or "false" depending on the [value](https://github.com/iluha168/h/wiki/Boolean-class#value).
* ### [Boolean](https://github.com/iluha168/h/wiki/Boolean-class) [Boolean](https://github.com/iluha168/h/wiki/Boolean-class).not()
Applies [the not operation](https://en.wikipedia.org/wiki/Negation) on itself and returns the result.

## Operators
* ### [Boolean](https://github.com/iluha168/h/wiki/Boolean-class) [Boolean](https://github.com/iluha168/h/wiki/Boolean-class).+([Boolean](https://github.com/iluha168/h/wiki/Boolean-class), [Boolean](https://github.com/iluha168/h/wiki/Boolean-class) [, [Boolean](https://github.com/iluha168/h/wiki/Boolean-class)...])
Applies [the or operation](https://en.wikipedia.org/wiki/Logical_disjunction) on every passed boolean and returns the result.
* ### [Boolean](https://github.com/iluha168/h/wiki/Boolean-class) [Boolean](https://github.com/iluha168/h/wiki/Boolean-class).*([Boolean](https://github.com/iluha168/h/wiki/Boolean-class), [Boolean](https://github.com/iluha168/h/wiki/Boolean-class) [, [Boolean](https://github.com/iluha168/h/wiki/Boolean-class)...])
Applies [the and operation](https://en.wikipedia.org/wiki/Logical_conjunction) on every passed boolean and returns the result.