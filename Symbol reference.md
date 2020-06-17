| Words in a line | Operator | Effect on tape |
|-----------------|----------------------|----------------|
| 0 | `«` | moves pointer to the left edge of the tape |
| 1 | `»` | moves pointer to the right edge of the tape |
| 2 | `>` | moves pointer one cell to the right (extends tape if needed) |
| 3 | `<` | moves pointer one cell to the left (extends tape if needed) |
| 4 | `+` | increments current cell by `1` (wraps at max cell size) |
| 5 | `-` | decrements current cell by `1` (wraps at max cell size) |
| 6 | `,` | reads one character from input |
| 7 | `.` | writes one character to output |
| 8 | `[` | enters `[]` if current cell is not zero (akin to a `while` loop) |
| 9 | `]` | moves code execution to matching `[` |
| 10| `(` | enters `()` if current cell is not zero (akin to an `if` statement) |
| 11| `)` | signals the end of the matching `(` code |