# Minesweeper

A local Python implementation of Minesweeper using Pygame, with a basic AI assistant and interactive board controls.

## Features

- Classic Minesweeper board with custom grid size and mine placement
- Mouse-driven gameplay:
  - left-click to reveal a cell
  - right-click to toggle a flag
- AI helper button for safe moves or guesses when needed
- Reset button to restart the board
- Game-over and win detection

## Files

- `minesweeper.py` - game logic, board generation, and AI inference classes
- `runner.py` - Pygame user interface and event loop
- `assets/` - fonts and images used by the UI

## Requirements

- Python 3.x
- Pygame

Install dependencies with:

```bash
pip install pygame
```

## Running the game

From the repository root, run:

```bash
python runner.py
```

Then use the on-screen controls:

- click the button to start the game
- left-click cells to reveal them
- right-click cells to mark or unmark flags
- click `AI Move` to let the AI choose a safe move or make a guess
- click `Reset` to restart the board

## Notes

- The AI uses logical inference based on revealed counts and may still guess when no safe move is known.
- The current board is set to 10x10 with 8 mines and can be adjusted in `runner.py`.


