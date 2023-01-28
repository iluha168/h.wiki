# class [Number](https://github.com/iluha168/h/wiki/Number-class)
## Value
Represents a single [quaternion](https://en.wikipedia.org/wiki/Quaternion).
## Literal
Syntax: ``SNB`` 1 or more times, where:
* ``S`` is (optionally) ``+`` or ``-``
* ``N`` a real number in base-10 system
* ``B`` is one of the traditional [quaternion](https://en.wikipedia.org/wiki/Quaternion) basis names (``i``,``j``,``k``), if any.
<!-- -->
Examples:
* ``1i``
* ``+0+0i-20j+100k``
* ``-69.420``
* ``2 1 1 1 1 1 1``
* ``7j-6i-1+5j + 35.78k``
## Methods
* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [Number](https://github.com/iluha168/h/wiki/Number-class).constructor()
Sets the object to a [Number](https://github.com/iluha168/h/wiki/Number-class), and assigns value of 0.
* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [Number](https://github.com/iluha168/h/wiki/Number-class).destructor()
Does nothing. Returns the passed object.
* ### [String](https://github.com/iluha168/h/wiki/String-class) [Number](https://github.com/iluha168/h/wiki/Number-class).toString()
Returns a [String](https://github.com/iluha168/h/wiki/String-class) containing short [Number](https://github.com/iluha168/h/wiki/Number-class) literal that corresponds to the passed number.
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).absSq()
Returns the squared [norm](https://en.wikipedia.org/wiki/Quaternion#Conjugation,_the_norm,_and_reciprocal) of the passed number
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).abs()
Returns the [norm](https://en.wikipedia.org/wiki/Quaternion#Conjugation,_the_norm,_and_reciprocal) of the passed number
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).conjugate()
Returns the [conjugate](https://en.wikipedia.org/wiki/Quaternion#Conjugation,_the_norm,_and_reciprocal) of the passed number
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).normalize()
Returns the [unit quaternion](https://en.wikipedia.org/wiki/Quaternion#Unit_quaternion) corresponding to the passed number
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).reciprocal()
Returns the [reciprocal](https://en.wikipedia.org/wiki/Quaternion#Conjugation,_the_norm,_and_reciprocal) of the passed number
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).exp()
Returns the [exponent](https://en.wikipedia.org/wiki/Quaternion#Exponential,_logarithm,_and_power_functions) of the passed number
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).sq()
Returns the [square](https://en.wikipedia.org/wiki/Quaternion#Hamilton_product) of the passed number

## Operators
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).+([Number](https://github.com/iluha168/h/wiki/Number-class), [Number](https://github.com/iluha168/h/wiki/Number-class) [, [Number](https://github.com/iluha168/h/wiki/Number-class)...])
Sums up all passed numbers and returns the sum.
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).-([Number](https://github.com/iluha168/h/wiki/Number-class), [Number](https://github.com/iluha168/h/wiki/Number-class))
Subtracts second number from the first and returns the difference.
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).*([Number](https://github.com/iluha168/h/wiki/Number-class), [Number](https://github.com/iluha168/h/wiki/Number-class))
Multiplies first number by the second and returns the [product](https://en.wikipedia.org/wiki/Quaternion#Hamilton_product).

### _**Note: comparison ignores complex parts**_
* ### [Boolean](https://github.com/iluha168/h/wiki/Boolean-class) [Number](https://github.com/iluha168/h/wiki/Number-class).<([Number](https://github.com/iluha168/h/wiki/Number-class), [Number](https://github.com/iluha168/h/wiki/Number-class))
Returns [Boolean](https://github.com/iluha168/h/wiki/Boolean-class) - whether the first number is smaller than the second one.
* ### [Boolean](https://github.com/iluha168/h/wiki/Boolean-class) [Number](https://github.com/iluha168/h/wiki/Number-class).>([Number](https://github.com/iluha168/h/wiki/Number-class), [Number](https://github.com/iluha168/h/wiki/Number-class))
Returns [Boolean](https://github.com/iluha168/h/wiki/Boolean-class) - whether the first number is bigger than the second one.

## [Number](https://github.com/iluha168/h/wiki/Number-class) [Number](https://github.com/iluha168/h/wiki/Number-class).\[\]([Number](https://github.com/iluha168/h/wiki/Number-class))
Returns the cartesian value at n's basis (counting from 0) as a real number, where n is the real value of the passed argument. <br>
Examples:
* ``5+6i+3j[1]`` is ``6``
* ``5+6i+3j[2]`` is ``3``

## Static functions
* ### [Number](https://github.com/iluha168/h/wiki/Number-class).random()
Returns random quaternion in tesseract [0; 1+1i+1j+1k)