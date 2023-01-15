# class Number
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
* ``7j-6i-1+5j + 35.78k``
## Methods
* ### Uninitialized Number.constructor()
Sets the object to a Number, and assigns value of 0.
* ### Uninitialized Number.destructor()
Does nothing. Returns the passed object.
* ### String Number.toString()
Returns a String containing short Number literal that corresponds to the passed number.
* ### Number Number.absSq()
Returns the squared [norm](https://en.wikipedia.org/wiki/Quaternion#Conjugation,_the_norm,_and_reciprocal) of the passed number
* ### Number Number.abs()
Returns the [norm](https://en.wikipedia.org/wiki/Quaternion#Conjugation,_the_norm,_and_reciprocal) of the passed number
* ### Number Number.conjugate()
Returns the [conjugate](https://en.wikipedia.org/wiki/Quaternion#Conjugation,_the_norm,_and_reciprocal) of the passed number
* ### Number Number.normalize()
Returns the [unit quaternion](https://en.wikipedia.org/wiki/Quaternion#Unit_quaternion) corresponding to the passed number
* ### Number Number.reciprocal()
Returns the [reciprocal](https://en.wikipedia.org/wiki/Quaternion#Conjugation,_the_norm,_and_reciprocal) of the passed number
* ### Number Number.exp()
Returns the [exponent](https://en.wikipedia.org/wiki/Quaternion#Exponential,_logarithm,_and_power_functions) of the passed number
* ### Number Number.sq()
Returns the [square](https://en.wikipedia.org/wiki/Quaternion#Hamilton_product) of the passed number

## Operators:
* ### Number Number.+(Number, Number [, Number...])
Sums up all passed numbers and returns the sum.
* ### Number Number.-(Number, Number)
Subtracts second number from the first and returns the difference.
* ### Number Number.*(Number, Number)
Multiplies first number by the second and returns the [product](https://en.wikipedia.org/wiki/Quaternion#Hamilton_product).

### _**Note: comparison ignores complex parts**_
* ### Boolean Number.<(Number, Number)
Returns Boolean - whether the first number is smaller than the second one.
* ### Boolean Number.>(Number, Number)
Returns Boolean - whether the first number is bigger than the second one.

## Number Number.\[\](Number)
Returns the cartesian value at n's basis (counting from 0) as a real number, where n is the real value of the passed argument. <br>
Examples:
* ``5+6i+3j[1]`` is ``6``
* ``5+6i+3j[2]`` is ``3``