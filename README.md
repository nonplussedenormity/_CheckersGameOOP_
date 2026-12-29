# _CheckersGameOOP_
My notes and additions for our object-oriented Checkers game project.

## About the Project

This was a C++ checkers game built with SDL2 for my object-oriented programming course in 2023. The original code is in the collaborative repository: [s-murtaza/CheckersGameOOP](https://github.com/s-murtaza/CheckersGameOOP).

I am not particularly proud of how this game was designed. I am keeping this repository as a record of the mistakes in that code and what I would do differently. I plan to publish a corrected version later. The original repository remains unchanged.

## Mistakes and What I Would Do Differently

### 1. Wrong inheritance relationship

[Checker.hpp](https://github.com/s-murtaza/CheckersGameOOP/blob/main/Checker.hpp) declares `class Checker : public Board`. A checker is not a type of board. It also means the `Checker` class represents and draws every piece, while [blackChecker.hpp](https://github.com/s-murtaza/CheckersGameOOP/blob/main/blackChecker.hpp) is a separate class used only to draw an individual black piece. The red and black piece classes do not share a common base class.

**What I would change:** Give `Game` a `Board`, and let the board contain pieces through composition. Use one `Piece` class, or a common base class, with a color, a position, and a king flag.

### 2. Duplicated game state

The board is a public 8 × 8 vector of integers, `checkersBoard`. Separate `blackChecker` and `redChecker` objects are created only for drawing and do not store or change the logical state. Moving a piece updates the integer grid, but the piece objects themselves never move.

**What I would change:** Keep one representation of the game state, make the board data private, and change it only through methods such as `move()`.

### 3. Numeric codes and duplicated rules

The code uses `0`, `1`, `2`, and `3` throughout instead of named values. In [Checker.cpp](https://github.com/s-murtaza/CheckersGameOOP/blob/main/Checker.cpp), `Checker::ValidMove()` repeats the same checks for all four diagonal directions and then repeats them again for the other color. It also only draws highlights for one-step moves, rather than returning the list of valid moves.

**What I would change:** Use an `enum class` for board cells and write one function that loops over the possible directions and returns a list of legal moves for a piece.

### 4. Game rules inside the input and rendering loop

Most of the movement and capture rules are in `Game::run()` in [game.cpp](https://github.com/s-murtaza/CheckersGameOOP/blob/main/game.cpp), mixed together with SDL event handling and drawing. The same logic is written separately for each color.

- The piece with value 2 can only make single moves toward a smaller column, and the piece with value 3 can only make single moves toward a larger column. Both can move forward and backward.
- There is no turn tracking, so the same side can move repeatedly.
- Kings are not implemented. Reaching the opposite side of the board does not promote a piece.

**What I would change:** Move the rules into a class that does not depend on SDL. That class would track turns, apply moves and captures, and promote pieces. The input loop would only translate clicks into requested moves.

### 5. Inconsistent coordinates and missing bounds checks

`Checker::drawObjects()` draws the first piece at pixel position (20, 20), with 80 pixels between squares. `Checker::ValidMove()` and `Game::run()` convert mouse positions by dividing by 80, and their highlight rectangles start at multiples of 80. `Game::run()` writes this as `ceil(x / 80)`, but `x` is an integer, so the division is already truncated before `ceil()` is applied.

Neither selection path checks that the calculated row and column are within 0 to 7, or handles a negative coordinate, before indexing the board.

**What I would change:** Define the grid origin and square size once, and use a single conversion function that returns whether a click is inside the board.

### 6. Memory and SDL resource leaks

`Checker::drawObjects()` allocates new piece objects with `new` every frame and never deletes them.

The `Board` constructor does not initialize its own `renderer`, yet passes it to `SDL_CreateTextureFromSurface()`. It also continues if loading the image fails and does not free the loaded surface. `ValidMove()` destroys that same texture after every highlight, which can lead to destroying it more than once.

`Game::redWin()` and `Game::blackWin()` replace `gTexture` without destroying the previous texture, and they load an image rather than checking whether a player has won. When a player wins, the shared `Drawing::assets` texture is destroyed, while `Checker::drawObjects()` can still use it on the next frame because the game state is not changed.

**What I would change:** Use value objects, vectors, or smart pointers, load each texture once, and release SDL resources in destructors. Separate the check for a winner from displaying the winning screen.

### 7. Mouse clicks handled outside the event loop

`Game::run()` processes the start-screen click inside the `SDL_PollEvent()` loop, but handles board clicks after that loop, using whatever event was last stored. This makes the behavior depend on which event happens to remain.

**What I would change:** Handle every input event inside the event loop, then update the game, then render.

### 8. Initial board does not follow standard checkers

The initial board in [Board.hpp](https://github.com/s-murtaza/CheckersGameOOP/blob/main/Board.hpp) mixes both colors within the same rows and does not place twelve pieces of each color on opposite sides. A commented-out board in `Checker.cpp` shows a more standard arrangement.

**What I would change:** Generate the initial position in a setup function, using the standard starting layout.

### 9. Incomplete build and public headers

[Checker.hpp](https://github.com/s-murtaza/CheckersGameOOP/blob/main/Checker.hpp) includes `redChecker.hpp`, which is not present in the original repository. The start screen required by `Game::loadMedia()`, `startScreen.png`, is also missing. There is a `CMakeSettings.json` file but no `CMakeLists.txt`. The headers have almost no include guards, several declarations are empty functions, and multiple headers put `using namespace std` in the global scope.

**What I would change:** Add a CMake build file, keep all required assets in an assets folder, use include guards, and remove unused declarations.

## What I Would Test in the Corrected Version

I would add unit tests for the initial board, legal and illegal moves, captures, multiple captures, king promotion, turn changes, and winning conditions. Separating the rules from rendering would allow these tests to run without opening a window.

Writing this review also showed me the value of deciding early which class owns each piece of data, before adding graphics on top.
