# 💡 Lights Out

Turn off every light. Pressing a light toggles it and its four neighbours.

**Play:** https://burakgulmez.github.io/lights-out-game/

## How to play

- Choose a grid from 3×3 to 7×7; every generated puzzle is solvable.
- The game shows how many presses are still needed at best.

## Hints, solvers and algorithms

- **Hint** outlines one light that belongs to an optimal solution.
- **Show solution** rings every light to press. The solver uses Gaussian elimination over GF(2) and picks the solution with the fewest presses.

## Running locally

A single `index.html` with no dependencies — open it in any modern browser.
