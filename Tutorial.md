If you are just looking for a simple reference table, check [this page][quick reference].

- [Internal model](#internal-model)
  - [The tape](#the-tape)
  - [The pointer](#the-pointer)
  - [The cells](#the-cells)
  - [Wrap up](#wrap-up)
- [How brainetry works](#how-brainetry-works)
- [Basic operators](#basic-operators)
  - [Basic movement `><`](#basic-movement-)
  - [Basic cell manipulation `+-`](#basic-cell-manipulation--)
  - [Basic I/O `,.`](#basic-io-)
  - [Basic control flow `[]`](#basic-control-flow-)
- [Other operators](#other-operators)
  - [Moving to the edges of the tape with `«»`](#moving-to-the-edges-of-the-tape-with-)
  - [More control flow with `()`](#more-control-flow-with-)
  - [Skipping non-zero areas with `≤≥`](#skipping-non-zero-areas-with-)
- [Example programs](#example-programs)

# Internal model

If you are familiar with brainetry's tape, pointer and cell model, you may skip this section.
If not, keep on reading!


## The tape

In brainetry, program execution happens on top of a _tape_.
This tape can be extended indefinitely to the left and to the right, as needed.


## The pointer

During program execution there is a _pointer_ that knows exactly on which tape position you are at.
To code in brainetry you give instructions to the pointer to move left/right on top of the tape and you also modify the values of the _cell_ the pointer is at.


## The cells

The cells are what the tape is made of.
Each tape position contains a single cell with a single integer in it.
By default, a cell can only hold `256` distinct integers, `0, 1, ..., 255`.
When a cell is increased past its maximum integer, the cell wraps to `0`.
If a cell is decreased below `0` it will also wrap, but to the maximum value the cell can hold.


## Wrap up

If we take these concepts we can create a simple representation of a tape like so:

|0|1|2|3|4
|-|-|-|-|-
|1|0|3|10|0
| | | | ^| 

The first row indicates the tape indices, the second row the cell values and the third row shows the pointer.
In the tape above, we have five cells with values `1`, `0`, `3`, `10` and `0` and the pointer is pointing at the _fourth_ cell with index `3` and value `10`.


# How brainetry works

A brainetry program is interpreted one operation at a time, where each line of the source code maps to a specific operator, as per the [quick reference table][quick reference].

The number of words in a single line and the end-of-line modifiers (special line endings) are what encode the operator to be used.

All brainetry programs start with the following tape:

|0|
|-|
|0|
|^|

and then proceed to consuming the source code, one operator at a time, and modifying the tape/pointer/cells as per each operator's specifications.


# Basic operators

In this section we will see how the basic operators `><+-,.[]` work.
If you are familiar with brainf\*ck this will not be new to you _except_ a minor twist in how `><` work.

Throughout this text we will be working incrementally on the _initial state_ of a brainetry program, the tape presented above.


## Basic movement `><`

The `>` operator moves the pointer one position to the right and the `<` operator moves the pointer one position to the left.
If moving the pointer in the given direction would make the pointer leave the tape, a new cell with default value `0` is created.

Taking the initial state, running `>>` the new tape becomes

|0|1|2
|-|-|-
|0|0|0
| | |^

and if after that we run `<<<` the tape becomes

|0|1|2|3
|-|-|-|-
|0|0|0|0
|^| | |

Note how the tape started by expanding two positions to the right and then one extra position to the left.


## Basic cell manipulation `+-`

The `+` operator increments by `1` the current cell and the `-` operator decrements by `1` the current cell.
By default, each cell can only hold `256` different integers, which means each cell holds a non-negative number between `0` and `255` inclusive.
Note that this corresponds to the [ASCII range].

If our tape looks like

|0|1|2|3
|-|-|-|-
|0|0|0|0
|^| | |

and we run `++>+`, the tape becomes

|0|1|2|3
|-|-|-|-
|2|1|0|0
| |^| |

If afterwards we run `-->-`, then cells `1` and `2` will be decremented below `0` and they wrap back to `255`:

|0|1|2|3
|-|-|-|-
|2|255|255|0
| | |^|

Mathematically speaking, we say the cells store their values modulo 256.


## Basic I/O `,.`

The basic I/O capabilities of brainetry are inherited from brainf\*ck and include the `,.` operators.
`,` is for basic input and `.` for basic output.
To remember which is which, notice that "input" starts with _i_, a long letter much like the comma is a long punctuation mark;
"output" starts with _o_ which is a round letter, much like the dot is a small circle.

I/O in brainetry works in a very unusual way.
When the `,` operator is used, a single character is read from the input stream (usually a string specified by the user when the interpreter starts).
The character is then converted into its [unicode codepoint] and inserted in the current cell, overwriting any previous value.
If the unicode codepoint is too big, it is reduced modulo the cell size.

Take the tape from the previous section

|0|1|2|3
|-|-|-|-
|2|255|255|0
| | |^|

and assume the user gave "hello" as input to the program. If we run `,>,` then the tape becomes

|0|1|2|3
|-|-|-|-
|2|255|104|101
| | | |^

because the unicode codepoints for "h" and "e" are, respectively, `104` and `101`.

Similarly, using the `.` for output will take the value in the current cell, convert it to a unicode character and append it to the output stream.

If we take the previous cell and run `-.<+..` then the tape becomes

|0|1|2|3
|-|-|-|-
|2|255|105|100
| | |^|

and the string "dii" is appended to the output stream. This happens because `.` was used once in a cell with value `100` (and `100` is the codepoint of the letter "d") and the `.` operator was then used twice in a cell with value `105` which corresponds to the letter "i".

The default cell size of `256` allows for I/O operations with the standard [ASCII range] which, among others, encompasses the lower and upper case latin letters, the digits and punctuation marks like `,.;:?!'"`.


## Basic control flow `[]`

The `[]` construct creates a control flow structure akin to a `while` loop in many other languages. Upon reaching a `[`, one of two things happens to program execution:

 - if the current cell has a value of `0`, program execution skips all the code inside the `[]` and resumes with the next operator after the matching `]`;
 - if the current cell has a value different from `0`, program execution proceeds regularly.

When program execution hits a `]` it goes back to the opening `[` and the branching above happens again.

Say we have the tape

|0|1|2|3
|-|-|-|-
|2|255|105|100
| | |^|

and run the code `[<]`. If we do that, then the tape becomes

|0|1|2|3|4
|-|-|-|-|-
|0|2|255|105|100
|^| | | |

How did this happen?

 1. Program execution hit a `[` when pointing at cell `2`. This cell had the value `105` which is non-zero, so execution enters the `[]` and we find a `<`, moving the pointer to the left;
 2. Then we reach the closing `]` which sends us right to the beginning of the `[<]`;
 3. Right now the pointer is at cell `1` with value `255`. `255` is clearly _not_ zero, so execute the `<]` and we move left once more;
 4. Now the pointer is at cell `0` where the current value is `2`. We enter the loop once more, executing `<]` and going left, forcing the tape to extend.
 5. Now we are at `[<]` on top of a zero cell (the new cell with index `0`), so we do not enter the `[<]` and we are done.


# Other operators

## Moving to the edges of the tape with `«»`

With `«` and `»` you can move your pointer respectively to the left and right edges of the tape.

For example, if you program state was

|0|1|2|3|4
|-|-|-|-|-
|0|2|255|105|100
| | |^| |

then running `«` would put you at

|0|1|2|3|4
|-|-|-|-|-
|0|2|255|105|100
|^| | | |

and `»` would put you at

|0|1|2|3|4
|-|-|-|-|-
|0|2|255|105|100
| | | | |^


## More control flow with `()`

`()` works very much like `[]` does, but `()` only executes the code within the parenthesis at most one time, effectively working like an `if`-statement in traditional programming languages.

If we take the tape


|0|1|2|3|4
|-|-|-|-|-
|0|2|255|105|100
| | | | |^

and then run the code `(<)` then the program state would become

|0|1|2|3|4
|-|-|-|-|-
|0|2|255|105|100
| | | |^| 


## Skipping non-zero areas with `≤≥`

`≤` and `≥` are aliases for `[<]` and `[>]`, respectively, so their behaviours should be clear by now.
Taking the previous tape

|0|1|2|3|4
|-|-|-|-|-
|0|2|255|105|100
| | | |^| 

and running `≤` will give

|0|1|2|3|4
|-|-|-|-|-
|0|2|255|105|100
|^| | | | 

If then you run `≥`, nothing happens, as we are already in a `0` cell.
However, if we run `+≥` then we get

|0|1|2|3|4|5
|-|-|-|-|-|-
|1|2|255|105|100|0
| | | | | |^

where we used the `+` to make the first cell non-zero.

# Example programs

You can try running the example programs available in the `btry` directory, just clone this repository into your machine and run the command line interface:

```
git clone https://github.com/rojergs/brainetry.git
cd brainetry
./brainetry.py btry/hello_world.btry
```

[quick reference]: https://github.com/RojerGS/Brainetry/wiki/Quick%20reference
[ASCII range]: http://www.asciitable.com/
[unicode codepoint]: https://en.wikipedia.org/wiki/List_of_Unicode_characters