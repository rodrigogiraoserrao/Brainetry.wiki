If you are just looking for a reference table, check [this page][symbol reference].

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

# How brainetry functions

A brainetry program is interpreted one operation at a time, where each line of the source code maps to a specific operator, as per the [symbol reference table][symbol reference].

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

Throughout this text we will be working incrementally on the initial state of a brainetry program, the tape presented above.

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

# Other operators

# Example programs

[symbol reference]: https://github.com/RojerGS/Brainetry/wiki/Symbol%20reference