# BrainF*ck Interpreter in LG-SM

A Brainfuck interpreter written in **LG-SM** (`.sm`) that reads a
Brainfuck program from `program.bf`.

## Files

| File | Description |
| --- | --- |
| `main.sm` | LG-SM interpreter |
| `program.bf` | Brainfuck program loaded by the interpreter |
| `.gitattributes` | Git text and language-detection settings |

## Supported instructions

| Brainfuck | Action |
| --- | --- |
| `>` | Move the data pointer right |
| `<` | Move the data pointer left |
| `+` | Increment the current cell |
| `-` | Decrement the current cell |
| `.` | Print the current cell as an ASCII character |
| `,` | Read one character from input |
| `[` | Jump past the matching `]` when the current cell is zero |
| `]` | Jump back to the matching `[` while the current cell is not zero |

The tape contains 65,536 cells. Moving past either end of the tape wraps around.

## Running

1. Make sure an LG-SM runtime is installed.
2. Put the Brainfuck source in `program.bf`.
3. Run `main.sm` with the LG-SM runtime from the repository directory.

The interpreter also prints the contents of `program.bf` before executing it.

The included `program.bf` is a classic Hello World-style Brainfuck program.
