# Conway's Game of Life

An interactive version of Conway's Game of Life in Python and pygame. Draw your own starting pattern or start from a random one, then watch it evolve, pause it, edit cells and zoom.

Each generation follows the classic rules: a live cell with two or three live neighbours survives, a dead cell with exactly three live neighbours comes alive, and every other cell dies or stays dead.

## Demo

Two screen recordings are in the repo: [Grid 2024-06-19 22-16-45.mp4](Grid%202024-06-19%2022-16-45.mp4) and [Grid 2024-06-19 22-18-37.mp4](Grid%202024-06-19%2022-18-37.mp4).

## Run it

```bash
pip install pygame numpy
python "Conway Task 1.py"
```

The program asks two things in the terminal:

1. The width of the grid, then its height. 800 × 800 works best.
2. How to start: `manual` or `random`.

## Controls

| Key or action | What it does |
|---|---|
| Click a cell | Make it alive or dead, at any time |
| Enter | Finish drawing in manual mode |
| Space | Start or pause the simulation |
| R | Reset to the starting pattern |
| + or = | Zoom in |
| - | Zoom out |

The window also shows a running count of dead cells.
