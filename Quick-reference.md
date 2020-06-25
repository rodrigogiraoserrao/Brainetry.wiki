| Words in a line\* | line modifier\*\* | Operator | Effect on tape |
|-------------------|--------------------|----------|----------------|
| 0 |  n/a  | `«` | moves pointer to the left edge of the tape |
| 1 |  n/a  | `»` | moves pointer to the right edge of the tape |
| 2 |  n/a  | `>` | moves pointer one cell to the right (extends tape if needed) |
| 2 | `2ll` | `≥` | moves pointer to closest 0 cell to the right (extends tape if needed), same as `[>]` |
| 3 |  n/a  | `<` | moves pointer one cell to the left (extends tape if needed) |
| 3 | `2ll` | `≤` | moves pointer to closest 0 cell to the left (extends tape if needed), same as `[<]` |
| 4 |  n/a  | `+` | increments current cell by `1` (wraps at max cell size) |
| 5 |  n/a  | `-` | decrements current cell by `1` (wraps at max cell size) |
| 6 |  n/a  | `,` | reads one character from input |
| 7 |  n/a  | `.` | writes one character to output |
| 8 |  n/a  | `[` | enters `[]` if current cell is not zero (akin to a `while` loop) |
| 9 |  n/a  | `]` | moves code execution to matching `[` |
| 10|  n/a  | `(` | enters `()` if current cell is not zero (akin to an `if` statement) |
| 11|  n/a  | `)` | signals the end of the matching `(` code |

\* for brainetry, a "word" is any sequence of characters that is _not_ a space (ASCII code `32`).

\*\* `2ll` means double last character, i.e. the last two characters of the line are the same.