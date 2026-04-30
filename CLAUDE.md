# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file vanilla JavaScript Tic-Tac-Toe game (`tictactoe.html`). No build system, no dependencies, no package manager — open the file in any modern browser to run it.

## Running the App

Open `tictactoe.html` directly in a browser. There is no server, build step, or install required.

## Architecture

Everything lives in `tictactoe.html` (~340 lines):

- **HTML** (lines 1–170): Game board (3×3 CSS Grid), score counters, mode toggle buttons, control buttons.
- **CSS** (lines 7–169): Dark theme, purple/blue gradient accents, hover effects, pulse animation on winning cells.
- **JavaScript** (lines 217–337): All game logic.

### Key Game State

| Variable | Purpose |
|---|---|
| `board` | Array[9] of `''`, `'X'`, or `'O'` |
| `currentPlayer` | `'X'` or `'O'` |
| `gameOver` | Boolean |
| `mode` | `'pvp'` or `'ai'` |
| `scores` | `{ X, O, draw }` counts |

### Core Functions

- `handleClick(i)` → entry point for cell clicks; delegates to `makeMove`
- `makeMove(i)` → applies move, calls `checkWin`, triggers `aiMove` when in AI mode
- `checkWin(player)` → checks 8 winning lines (3 rows, 3 cols, 2 diagonals)
- `minimax(b, player, depth)` → recursive minimax; O maximizes, X minimizes; depth-penalized scoring so AI wins in fewest moves
- `setMode(m)` → switches between PvP and AI, resets board
