# Tetris Game (C++ and SFML)

A simple **Tetris-style game** built in **C++** using the **SFML (Simple and Fast Multimedia Library)** graphics library. The game displays falling tetromino pieces, allows the player to move and rotate them, and clears completed rows.

## Features

- Seven tetromino shapes: I, Z, S, T, L, J, and O.
- Move the active piece left and right.
- Rotate the active piece.
- Speed up the falling piece while holding the Down key.
- Detect collisions with the game boundaries and occupied cells.
- Lock pieces into the game field when they can no longer fall.
- Detect and remove completed rows.
- Draw the game field, active piece, background, and frame using SFML sprites.

## Requirements

- A C++ compiler that supports the C++ standard used by your SFML installation.
- SFML installed and configured on your system.
- The image assets used by the program:
  - `images/tiles.png`
  - `images/background.png`
  - `images/frame.png`

The program loads these images using relative paths. Keep the `images` folder in the working directory from which you run the executable.

## Project Structure

```text
Tetris/
├── main.cpp
├── images/
│   ├── tiles.png
│   ├── background.png
│   └── frame.png
└── README.md
```

## Controls

| Key | Action |
|---|---|
| Left Arrow | Move the current piece left |
| Right Arrow | Move the current piece right |
| Up Arrow | Rotate the current piece |
| Down Arrow (hold) | Increase the falling speed |
| Close window | Exit the game |

## How the Game Works

1. **Game field:** The board is represented by a 2D array with 20 rows and 10 columns. Empty cells contain `0`; occupied cells store a colour number.
2. **Tetromino shapes:** The `figures` array stores the four block positions for each of the seven shapes.
3. **Active piece:** The `a` array stores the current piece's four block coordinates. The `b` array keeps a previous position so a move can be reverted if it causes a collision.
4. **Collision checking:** The `check()` function checks whether any block is outside the horizontal or bottom boundary, or overlaps an occupied cell.
5. **Movement and rotation:** Keyboard input changes the active piece's coordinates. If the resulting position is invalid, the program restores the previous coordinates.
6. **Falling and locking:** A timer controls how often the piece moves down. When it cannot move down, its blocks are written into the game field and a new piece is selected.
7. **Row clearing:** The program counts occupied cells in each row and shifts rows down when a complete row is found.
8. **Rendering:** SFML draws the background, locked blocks, active piece, and frame in the game window.

## Building and Running

The exact build command depends on how SFML is installed and configured on your computer.

### Example using g++ on a system where SFML is available through the compiler's include and library paths

```bash
g++ main.cpp -o Tetris -lsfml-graphics -lsfml-window -lsfml-system
```

Run the executable from the project directory so that the relative `images/...` paths can be found.

On Windows, make sure the SFML DLL files required by your build are available beside the executable or on your system `PATH`. If your SFML installation is not in the compiler's default paths, add its include and library directories to your compiler command or IDE configuration.

## Notes and Current Scope

This README describes the functionality present in the  `main.cpp` file. The current source does not show a score display, pause/restart feature, sound effects, or an explicit game-over screen. These can be added as future improvements.

The program also does not check whether a newly created piece overlaps existing blocks at spawn time. A more complete version could add this check and display a game-over state when no valid spawn position is available.

## Future Improvements

- Add a score and level system.
- Add a game-over screen and restart option.
- Add a pause/resume feature.
- Add sound effects and background music.
- Improve spawn-position validation.
- Add a next-piece preview.
- Separate game logic, rendering, and input handling into different source files.

## Author

kESHAV NIJHARA 