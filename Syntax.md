This page describes syntax and use of expressions and control-flow statements.
# Basics:
* ## expression
_Note: below, ``callArguments`` means [this](https://github.com/iluha168/h/wiki/Syntax#call-arguments)._
<!-- -->
Syntax:
* Expression is defined to be any valid statement - reserved word, literal, identifier, punctuation character, etc.
* Any expression may be ended with a semicolon ``;``.
* ### Any number of expressions inside parentheses:
```h
{expression1 expression2 ... expressionN}
```
* ### Method call:
```h
expression.methodName callArguments
```
* ### Binary or unary operator:
```h
expression1 op expression2
```
```h
op expression
```
where ``op`` is an operator.
* ### ``new``:
```h
new ClassName callArguments
```
* ### Indexing operation:
```h
expression[expression2]
```

* ## Call arguments
Syntax:
```h
(expression1, expression2, ..., expressionN)
```
Is used in other syntax constructions, is not an expression on its own.

# Comments
Syntax:
```h
# line
```
Any line that starts with ``#`` is ignored by the lexer.

# Control flow:
_Note: below, ``condition`` is an expression that returns [Boolean](https://github.com/iluha168/h/wiki/Boolean-class)._
* ## if & else
Syntax:
```h
if condition expression
```
or
```h
if condition expression else expression2
```
The ``if`` statement will evaluate ``expression`` only if ``condition`` is ``true``.
Otherwise ``expression2`` is evaluated, if it was specified.
However, if ``condition`` did not evaluate to a [Boolean](https://github.com/iluha168/h/wiki/Boolean-class), corresponding runtime error is thrown.

* ## while loop
Syntax:
```h
while condition expression
```
The ``while`` statement will evaluate ``condition``.
* If the result is ``true``, ``expression`` is evaluated, then the ``while`` statement again.
* Else if the result is ``false``, ``expression`` is ignored.
* However, if ``condition`` did not evaluate to a [Boolean](https://github.com/iluha168/h/wiki/Boolean-class), corresponding runtime error is thrown.

* ## while && else loop
Syntax:
```h
while condition expression else expression2
```
Regular [``while`` statement](https://github.com/iluha168/h/wiki/Syntax/_edit#while-loop) that executes ``else`` branch when ends due to [``break``](https://github.com/iluha168/h/wiki/Syntax/_edit#break).

* ## for loop
Syntax:
```h
for init condition iter body
```
First things first, ``for`` statement will evaluate ``init`` expression. Then ``condition`` is evaluated.
* If the result is ``true``, ``body`` and ``iter`` are evaluated, then the ``for`` statement again.
* Else if the result is ``false``, the loop exits.
* However, if ``condition`` did not evaluate to a [Boolean](https://github.com/iluha168/h/wiki/Boolean-class), corresponding runtime error is thrown.

* ## for && else loop
Syntax:
```h
for init condition iter body else expression2
```
Regular [``for`` statement](https://github.com/iluha168/h/wiki/Syntax/_edit#for-loop) that executes ``else`` branch when ends due to [``break``](https://github.com/iluha168/h/wiki/Syntax/_edit#break).

* ## break
Syntax:
```h
break
```
Halts the closest loop it is in. If there is not any, corresponding runtime error is thrown. May trigger ``else`` branch of the loop.