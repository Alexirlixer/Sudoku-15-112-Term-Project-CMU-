# Sudoku

A fully featured Sudoku game built in Python with [CMU Graphics](https://academy.cs.cmu.edu/desktop) as my term project for CMU 15-112 (Fundamentals of Programming and Computer Science), taken during a Summer 2024 session at Carnegie Mellon University. It ships with 200 hand-entered puzzles across five difficulty levels and a generator that builds brand-new puzzles calibrated to those levels. Underneath the game sit a constraint-aware backtracking solver, incrementally maintained candidate ("legal") values, and a hint engine that finds obvious singles and obvious tuples, all playable from the keyboard or the mouse.

**Recognition:** Selected for the CMU 15-112 term project showcase, to be used as an example for future semesters, with the Sudoku board generator implementation specifically highlighted.

<p align="center">
  <img src="media/splash.png" alt="Sudoku splash artwork used as the app background" width="360">
</p>

## How the board generator works

Selecting a level with the **generate** box checked on the play screen calls `FileBoardLoader.generateBoard` in `boards/loader.py`. The generator never plays back a stored puzzle. It uses the hand-entered boards for two things: to learn what each difficulty level looks like, and as seeds for new solution grids.

```mermaid
flowchart TD
    A["Startup: load 200 boards from boards/files"] --> B["Score every board with solveComplexity()"]
    B --> C["Per level: target range = mean ± 1 std dev"]
    C --> D["Player picks a level with generate checked"]
    D --> E["Pick a random seed board from any level"]
    E --> F["Solve it with the backtracking solver"]
    F --> G["Shuffle 3 to 10 rounds: relabel digits, permute rows in bands, permute columns in stacks"]
    G --> H["Carve: remove a clue (random order) and rescore"]
    H --> I{"Score vs target range"}
    I -- "above range (still too easy)" --> H
    I -- "below range (too hard)" --> J["Put the clue back, try the next cell"]
    J --> H
    I -- "inside range" --> K["New puzzle at the chosen level"]
```

### 1. Difficulty calibration

Difficulty is measured by `Board.solveComplexity` in `boards/board.py`: how many obvious moves the board offers per empty cell.

```
complexity = (obvious singles + obvious pairs + obvious triples) / empty cells
```

- An **obvious single** is an empty cell with exactly one candidate (`getBoardObviousSingle`).
- An **obvious pair/triple** is a set of 2 or 3 empty cells in the same row, column or 3x3 block whose combined candidates number exactly 2 or 3 (`getBoardObviousTuples` and `getRegionHint` in `boards/hints.py`, run in counting mode across all 27 regions).

A high score means many easy deductions are available relative to the work left, so the board is easy; a low score means few footholds and many blanks, so the board is hard. A completed board scores 1.

When the app starts (`FileBoardLoader.__init__`), every loaded board is scored and `boardsLevelComplexity` computes the mean and sample standard deviation of the scores for each level with Python's `statistics` module. A level's target is the band `[mean - stddev, mean + stddev]`: the range that the typical hand-picked puzzle of that level falls into. Because the bands come from the data rather than hard-coded thresholds, adding boards to `boards/files` automatically recalibrates every level. Two guards keep each band usable: a zero standard deviation becomes `0.02`, and if `mean + stddev` reaches 1 the mean is set to `0.90 - stddev`, so every generated puzzle still has blank cells to solve.

### 2. Producing a fresh solution grid

`generateBoard` picks a random level, then a random board from it, and solves it with `Board.solve` to get a complete valid grid. It then applies 3 to 10 rounds (chosen at random) of three transformations, each of which maps every valid Sudoku grid to another valid grid:

| Transformation | Function | Why the grid stays valid |
| --- | --- | --- |
| Relabel digits | `relabelDigits` | Applies a random permutation of 1-9 to every cell. Each row, column and block still contains each digit exactly once, just under new names. |
| Permute rows within bands | `permuteBandRows` | Reorders the three rows inside each horizontal band of three blocks. Rows keep their contents, each column keeps the same set of values, and each block keeps the same nine cells' values. |
| Permute columns within stacks | `permuteStackCols` | The same argument applied to the three columns inside each vertical stack of blocks. |

These operations follow the Sudoku symmetry rules described in [Mahmood's notes on Sudoku symmetry](https://pi.math.cornell.edu/~mec/Summer2009/Mahmood/Symmetry.html), which the code cites. Each call to `permuteBandRows` draws one random ordering of `(0, 1, 2)` and applies it to all three bands, and `permuteStackCols` does the same for stacks. Relabelings and these row and column orderings commute with one another, so any number of rounds lands in a group of

```
9! relabelings x 3! row orderings x 3! column orderings = 362,880 x 6 x 6 = 13,063,680
```

transformations. A single seed board can therefore yield up to 13,063,680 distinct solution grids, and with 200 seeds the generator draws from up to about 2.6 billion starting grids.

### 3. Carving to a target difficulty

`generateBoardComplexityWrapper` turns the full grid into a puzzle with a recursive backtracking search over clue removals:

```python
def generateBoardComplexityWrapper(board, complexity):
    mean, stddev = complexity
    if not board.isSolved():
        c = board.solveComplexity()
        if c <= mean + stddev:              # no longer too easy
            return mean - stddev <= c       # in range: done; too hard: backtrack
    positions = list(range(9)); random.shuffle(positions)
    for row in positions:
        for col in positions:
            v = board.board[row][col]
            if v == 0: continue
            board.emptyCell(row, col)       # remove a clue
            if generateBoardComplexityWrapper(board, complexity):
                return True
            board.fillCell(row, col, v)     # undo and try the next cell
    return False
```

(Condensed from `boards/loader.py`; the logic is identical.)

- **Steering toward the range.** Each removal adds an empty cell and usually removes deductions, so the score falls step by step. While the score is above the band the board is still too easy and the search keeps removing. The moment it enters the band, the puzzle is returned.
- **Backing up.** If a removal overshoots below the band, that branch returns `False`, the clue is restored with `fillCell`, and the search tries the next cell. This lets the generator find a removal sequence that ends inside a narrow band instead of stopping wherever a greedy pass happens to land.
- **Random order.** The row and column visiting order is reshuffled at every level of recursion, so blanks are spread across the whole board rather than clustered in one corner.
- **Always solvable.** Clues are only ever removed from a complete valid grid, so the grid it came from is always a solution to the puzzle the player receives.

### 4. Transformed classics (`randomBoard`)

The loader also provides a lighter mode, `FileBoardLoader.randomBoard`. It picks a board from the requested level, solves it, applies the same 3 to 10 rounds of shuffling, and then blanks exactly the cells that were blank in the original board. The result has the original puzzle's blank pattern and clue count with a fresh set of digits, and it needs no scoring or search, so it is effectively instantaneous.

## How the solver and hints work

### Candidate bookkeeping

`Board` (`boards/board.py`) keeps `legals`, a dictionary from each empty cell to the digits not yet used in its row, column or block, built initially by `getBoardLegals`.

- **Filling a cell** (`fillCell`) updates candidates incrementally: `fillUpdateBoardLegals` removes the placed digit only from cells in the same row, column and block, instead of recomputing all 81 cells.
- **Emptying a cell** (`emptyCell`) rebuilds the candidate map with `getBoardLegals`, since a removed digit can become legal again across several regions.

### Backtracking solver

`Board.solve` is a recursive backtracking solver with two optimizations:

1. **Fewest candidates first.** `getSolverCellCandidate` picks the empty cell with the fewest legals and returns immediately on any cell with a single candidate. Branching on the most constrained cell keeps the search tree narrow.
2. **Early dead-end rejection.** Before trying a value, `checkSolverDeadend` checks whether any neighbouring empty cell (same row, column or block) has that value as its only candidate. If so, placing it would leave that neighbour with nothing, and the value is skipped without recursing. `fillCell` runs the same check, so it protects moves made during play as well.

### Hints

`Board.getHint` returns a `Hint` (`boards/hints.py`) holding a region and the cells involved, which the game screen highlights in blue:

- **Obvious single** (`getBoardObviousSingle`): a cell with exactly one candidate. Applying it places that digit.
- **Obvious tuple** (`getBoardObviousTuples`): searched block by block, then by row, then by column. For each region, `getRegionHint` checks combinations of 2 to 7 empty cells and finds a group whose combined candidates number exactly as many as the cells. Those digits must go in those cells, so they can be removed from every other cell in the region. `getHintAffectedLegals` computes those removals, and a tuple is only offered if it eliminates at least one candidate, so every hint makes progress. Applying it (`appyBoardObviousTuples`) updates the candidate map.

Pressing `x` autoplays singletons: it applies obvious singles repeatedly until no single remains.

### Entry checking

When the player enters a digit (`game_onKeyPress` in `game.py`), it must be a current candidate for the cell and pass the dead-end check. The game then solves a copy of the board to confirm the move keeps the puzzle solvable. If any check fails the move is not applied and the cell turns red showing the attempted digit.

## App structure

| File | Responsibility |
| --- | --- |
| `runui.py` | Entry point. Loads and calibrates the boards (`FileBoardLoader`), sets up the screen-switch sound, and starts the app on the splash screen. |
| `splash.py` | Splash screen with the title art, shown for two seconds before moving to the menu. |
| `menu.py` | Main menu with **play** and **help**. |
| `help.py`, `help.txt` | Help screen that renders the controls from `help.txt`. |
| `play.py` | Level selection (easy, medium, hard, expert, evil) and the **generate** checkbox that chooses between a hand-entered board and a newly generated one. |
| `game.py` | Game screen: board drawing, selection and region highlighting, candidate display, hints, entry checking, elapsed-time display and the game-over overlay. |
| `button.py` | UI widgets: `LabelButton`, `Checkbox`, `TimerLabel`, and `onKeyUpdateButtons` for keyboard navigation between buttons. |
| `boards/board.py` | `Board` model: candidates, solver, hint access and the complexity score. |
| `boards/hints.py` | Obvious single and obvious tuple detection and application. |
| `boards/loader.py` | Board loading, difficulty calibration, symmetry transformations and the generator. |
| `boards/files/` | 200 hand-entered boards (50 easy, 50 medium, 50 hard, 25 expert, 25 evil), one 9x9 grid per file with `0` for blanks. |
| `media/splash.png` | Background artwork used across all screens. |

Screens are wired together with CMU Graphics' `runAppWithScreens`, where each file defines its own `<screen>_onAppStart`, `<screen>_redrawAll` and input handlers:

```mermaid
flowchart LR
    S["splash"] --> M["menu"]
    M --> H["help"]
    H -- "back" --> M
    M --> P["play"]
    P -- "back" --> M
    P -- "choose level" --> G["game"]
    G -- "back / game over" --> P
```

## Features

- Desktop app built on the installed version of CMU Graphics
- Splash, menu, help, level selection and game screens, with a sound on screen changes
- Five difficulty levels backed by 200 hand-entered boards
- On-demand generation of new puzzles calibrated to the chosen level
- Full keyboard navigation on every screen, plus mouse support for buttons, checkboxes and cell selection
- Automatic and manual candidate ("legal") modes: auto mode shows the board's live candidates; manual mode lets you pencil in your own with `shift`+`1`-`9`
- Incorrect-entry indicator: the cell turns red when a value breaks the rules or would make the puzzle unsolvable
- Optimized backtracking solver
- Hints for obvious singles and obvious tuples, with highlight and apply
- Autoplay of singletons
- Row, column and block highlighting around the selected cell, a level label, and an elapsed-time display

## How to run

1. Clone or copy the repository into a folder.
2. Install the desktop version of CMU Graphics ([`pip install cmu-graphics`](https://pypi.org/project/cmu-graphics/)).
3. From that folder, run `python runui.py`.

Run it from the repository root so the app can find `boards/files`, `help.txt` and `media/splash.png`.

## Controls

**Menus (menu, help, play)**
- `up` / `down` to move between buttons, `enter` to select
- Click a button to select it
- On the play screen, toggle **generate** to build a new puzzle instead of loading a hand-entered one

**Game, keyboard**
- Arrow keys to move the selected cell
- `1`-`9` to enter a number in the selected cell
- `h` to show a hint, `a` to apply it, `x` to apply all singletons
- `s` to solve the board
- `l` to toggle auto legals, `m` to toggle manual legals (in manual mode, `shift`+`1`-`9` adds or removes a legal)
- `b` to go back to level selection
- `r` on game over to return to level selection for a new game

**Game, mouse**
- Click a cell to select it
- Click **auto** or **manual** to switch candidate modes, **back** to return
- Click anywhere when the game is over to return to level selection
