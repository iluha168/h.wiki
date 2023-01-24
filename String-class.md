# class [String](https://github.com/iluha168/h/wiki/String-class)
## Value
Represents a character string.
## Literal
Syntax: ``"data"``, where ``data`` are the characters.
## Methods
* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [String](https://github.com/iluha168/h/wiki/String-class).constructor()
Assigns passed object to an empty string.
* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [String](https://github.com/iluha168/h/wiki/String-class).destructor()
Does nothing. Returns the passed object.
* ### [String](https://github.com/iluha168/h/wiki/String-class) [String](https://github.com/iluha168/h/wiki/String-class).toString()
Returns itself, wrapped in quotation marks (``"``).
* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [String](https://github.com/iluha168/h/wiki/String-class).log()
Writes the character string to [standart output](https://en.wikipedia.org/wiki/Standard_streams#Standard_output_(stdout)).

## Operators
* ### [String](https://github.com/iluha168/h/wiki/String-class) [String](https://github.com/iluha168/h/wiki/String-class).+([String](https://github.com/iluha168/h/wiki/String-class), [String](https://github.com/iluha168/h/wiki/String-class) [, [String](https://github.com/iluha168/h/wiki/String-class)...])
Concatenates all passed strings and returns the result.