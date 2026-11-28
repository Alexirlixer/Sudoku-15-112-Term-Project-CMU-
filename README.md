# Sudoku

A fully-featured Sudoku game built with [CMU Graphics](https://www.cs.cmu.edu/~112/notes/notes-graphics.html) as my term project for CMU 15-112 (Fundamentals of Programming and Computer Science), taken during a Summer 2024 session at Carnegie Mellon University. Runs offline as a desktop app with keyboard- or mouse-only play, a backtracking solver, and a hint system (obvious singles/tuples) rather than just a bare playable grid.

**Recognition:** Selected for the CMU 15-112 term project showcase, to be used as an example for future semesters, with the Sudoku board generator implementation specifically highlighted.

## How the board generator works

The generator (`boards/loader.py`) builds new puzzles from 200 hand-entered boards across five levels (easy, medium, hard, expert, evil):

- **Calibrated difficulty.** At startup, every loaded board is scored with a complexity metric: the number of obvious singles, pairs and triples available, divided by the number of empty cells. Each level gets a target range of mean ± one standard deviation of its boards' scores.
- **New solution grids by symmetry.** A random seed board is solved with the backtracking solver, then shuffled 3–10 times by relabeling the digits and permuting rows within each band and columns within each stack. These are Sudoku symmetries, so every result is still a valid, complete grid.
- **Carving to a level.** Starting from the shuffled solution, a backtracking search removes clues in random order, backing up whenever a removal makes the board harder than the level allows, until the score falls inside the target range.
- **Transformed classics.** A lighter mode applies the same shuffle to a board from the chosen level and re-applies that board's original blank pattern, keeping its difficulty while changing every digit position.

## Features

- Runs offline using the desktop-installed version of CMU Graphics
- Screens: splash, menu, help, play, and game-over screens
- Randomly loads hardcoded boards from text files by type, with random transformations based on difficulty level
- Generates random boards based on selected level
- Keyboard-only and mouse-only play modes
- Automatic and manual modes for candidate ("legal") values — in manual mode, toggle shift and enter values to update a cell's legals yourself; in auto mode the board updates them for you
- Incorrect-value indicator (cell turns red when an invalid value is entered)
- Backtracking solver (with optimizations)
- Simple and complex hints: obvious singles and obvious tuples, with hint indication and apply
- Autoplayed singletons

## How to run

1. Copy the code into a folder.
2. Install CMU Graphics and required dependencies.
3. From that folder, run `python runui.py`.

## Controls

**Keyboard**
- Arrows to navigate, enter to select
- `1`–`9` to enter a number in the selected cell
- `h` to show hint, `a` to apply hint, `x` to apply singletons
- `s` to solve, `l` for auto legals, `m` for manual legals (in manual mode, `shift`+`1`–`9` adds/removes legals)
- `r` to start a new game on game over, `b` to go back

**Mouse**
- Click to select a cell
- Click to reset when the game is over
