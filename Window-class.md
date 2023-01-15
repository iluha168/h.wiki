# class [Window](https://github.com/iluha168/h/wiki/Window-class)
## Value
Stores X11 [Window](https://tronche.com/gui/x/xlib/window) and [GC](https://tronche.com/gui/x/xlib/GC) internally.
## Literal
This class does not have a literal.
## Methods
Notes:
* geometry is parsed from [Number](https://github.com/iluha168/h/wiki/Number-class) as X+Y i+WIDTH j+HEIGHT k.
* color is parsed from [Number](https://github.com/iluha168/h/wiki/Number-class) as R+G i+B j+A k. **Colors are in development and are very buggy.**

* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [Window](https://github.com/iluha168/h/wiki/Window-class).constructor([Number](https://github.com/iluha168/h/wiki/Number-class), [String](https://github.com/iluha168/h/wiki/String-class))
Asks X11 server to make a window with [geometry](https://github.com/iluha168/h/wiki/Window-class#methods) defined by passed [Number](https://github.com/iluha168/h/wiki/Number-class) and title being value of the passed [String](https://github.com/iluha168/h/wiki/String-class). The window is shown automatically.

* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [Window](https://github.com/iluha168/h/wiki/Window-class).destructor()
_Note: this class is in [classes that stay on the event loop](https://github.com/iluha168/h/wiki/Classes/_edit#classes-that-stay-on-the-event-loop)._
<!-- -->
Frees the GC and destroys the window.
* ### [String](https://github.com/iluha168/h/wiki/String-class) [Window](https://github.com/iluha168/h/wiki/Window-class).toString()
Returns the string specifying the window formatted as "Window%.#", where "%" is X11 window's id and "#" is X11 window's GC.

* ### [Uninitialized](https://github.com/iluha168/h/wiki/Uninitialized-class) [Window](https://github.com/iluha168/h/wiki/Window-class).geometry([Number](https://github.com/iluha168/h/wiki/Number-class))

Sets the window's [geometry](https://github.com/iluha168/h/wiki/Window-class#methods) to the passed argument.
* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Window](https://github.com/iluha168/h/wiki/Window-class).geometry()
Returns the window's [geometry](https://github.com/iluha168/h/wiki/Window-class#methods).

* ### [Window](https://github.com/iluha168/h/wiki/Window-class) [Window](https://github.com/iluha168/h/wiki/Window-class).drawPoint([Number](https://github.com/iluha168/h/wiki/Number-class))
Sets pixel's color to current foreground color. Pixel's position is defined relative to window as X = [Number\[0\]](https://github.com/iluha168/h/wiki/Number-class#number-numbernumber) and Y = [Number\[1\]](https://github.com/iluha168/h/wiki/Number-class#number-numbernumber). Return value is the window itself (for chaining).

* ### [Window](https://github.com/iluha168/h/wiki/Window-class) [Window](https://github.com/iluha168/h/wiki/Window-class).drawLine([Number](https://github.com/iluha168/h/wiki/Number-class))
Draws line using current foreground color. Starting position is defined relative to window as X = [Number\[0\]](https://github.com/iluha168/h/wiki/Number-class#number-numbernumber) and Y = [Number\[1\]](https://github.com/iluha168/h/wiki/Number-class#number-numbernumber), ending position - X = [Number\[2\]](https://github.com/iluha168/h/wiki/Number-class#number-numbernumber) and Y = [Number\[3\]](https://github.com/iluha168/h/wiki/Number-class#number-numbernumber). Return value is the window itself (for chaining).

* ### [Window](https://github.com/iluha168/h/wiki/Window-class) [Window](https://github.com/iluha168/h/wiki/Window-class).foreground([Number](https://github.com/iluha168/h/wiki/Number-class))
Sets current foreground [color](https://github.com/iluha168/h/wiki/Window-class#methods) to the passed argument. Return value is the window itself (for chaining).

* ### [Number](https://github.com/iluha168/h/wiki/Number-class) [Window](https://github.com/iluha168/h/wiki/Window-class).foreground()
Retrieves current foreground [color](https://github.com/iluha168/h/wiki/Window-class#methods) from the X11 server.

* ### [Window](https://github.com/iluha168/h/wiki/Window-class) [Window](https://github.com/iluha168/h/wiki/Window-class).clear()
Clears the window. Return value is the window itself (for chaining).