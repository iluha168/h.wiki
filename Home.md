Welcome to the h wiki!
h programming language is just a proof of concept.

It is an interpreted, case-sensitive, turing-complete language based on X11 graphics.
h's features can be found on the sidebar.

For example, here is the script that draws [the mandelbrot set](https://en.wikipedia.org/wiki/Mandelbrot_set) in a window:
```h
size = 300j+300k
center = size*-0.5j
w = new Window(100+100i+size, "Mandelbrot!")

MAX_ITER = 20
RE_BEGIN = -1.8
RE_END = 0.6
IM_BEGIN = -1.1
IM_END = 1.1

pos = 0+0i
while pos[1] < size[3] {
    pos = pos[1]*1i
    while pos[0] < size[2] {
        c = (RE_BEGIN + (RE_END-RE_BEGIN) * pos[0]*size[2].reciprocal()) +
            (IM_BEGIN + (IM_END-IM_BEGIN) * pos[1]*size[3].reciprocal()) * 1i
        z = c
        i = 0
        while i < MAX_ITER {
            z = z.sq() + c
            i = i + 1
            if (z.absSq() > 3) break
        }
        c = 255 * (1 - (MAX_ITER.reciprocal()*i))

        w.foreground(c+c*1i+c*1j)
        w.drawPoint(pos)
        pos = 1 + pos
    }
    pos = pos + 1i
}
```
![image](https://user-images.githubusercontent.com/44905605/212539185-7abc1789-7940-4200-8938-9d69cb718349.png)