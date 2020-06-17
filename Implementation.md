The implementation for the brainetry programming language is written in Python and can be found in the `interpreter.py` file of this repository.
However, if you are a normal person the code style you will be met with will probably look weird to you.
Notice that this is a proof of concept for a thing that is totally unrelated to the brainetry programming language.

In this page of the wiki I will try to maintain an equivalent Python implementation of the brainetry interpreter that looks a bit more like the Python code style that the majority of the Python community advocates.

Notice that the implementation in this page is updated _after_ the main file is updated, which means I do not develop the interpreter by modifying this version and then restyling it into the very terse and compact program in the `interpreter.py` file.

```py
# Brainetry operator symbols.
O = "«»><+-,.[]()"

def lpp(l):
    """List pretty-print, used for lists that should be strings."""
    return "".join(map(str, l))

def mpp(m, p=0):
    """Memory pretty-printing."""
    left = max(0, p-7)
    left_str = "(..., " if left > 0 else "["
    right = p+8
    right_str = ", ...)" if right < len(m) else "["
    return left_str + str(m[left:right])[1:-1] + right_str

def I(l, i, p=0, m=[0], o="", r=0, de=0):
    """Brainetry interpreter for a list l of symbols."""
    while l:
        if de > 1:
            print(f"{r}: m[{p}]={m[p]} @ {mpp(m,p)}; inp='{lpp(i)}'")
            print(lpp(l))
            if de >= 3:
                # pause if the debugging level is high enough
                input()
        n, *l = l
        n = O.index(n)
        if n in [0, 1]:
            p = n*(len(m) - 1)
        elif n in [2, 3]:
            p += 1 - [2, 0, 3].index(n)
            m = [0]*(p<0) + m + [0]*(p==len(m))
            p = max(0, p)
        elif n in [4, 5]:
            m[p] += 1 - [4, 0, 5].index(n)
            m[p] %= 256
        elif 6 == n:
            if not i:
                i = "\u0000"
            c, *i = i
            m[p] = ord(c)
        elif 7 == n:
            o += chr(m[p])
        elif n in [8, 10]:
            d = 2 if n == 10 else 0
            t = 1
            g = [t := t + (k == 8+d) - (k == 9+d) for k in l].index(0)
            f = True
            while m[p] and f:
                i, p, m, o = I(l[:g+1], i, p, m, o, r+1, de)
                f = (n == 8)
            l = l[g:]
    return i, p, m, o

def E(c, de=0):
    """Evaluate a brainetry program c."""
    l = [
        O[len([*filter(
            bool,
            l.split(" ")
        )])] for l in c.split("\n")
    ]
    i = input(" inp >> ") if "," in l else ""
    i, p, m, o = I(l, i, r=0, de=de)
    print(o)
    return i, p, m, o
```