# 🕹️ Minesweeper AI

This project implements a Minesweeper game with an **intelligent AI** capable of deducing safe moves using **logical inference**.  
The AI leverages propositional logic to track safe and mine cells, allowing it to play optimally.

---

## 📖 Overview

Minesweeper is a classic puzzle game played on a grid. Each cell may contain a mine or be empty:

- Click on an empty cell to reveal the number of neighboring mines.  
- The goal is to reveal all safe cells without clicking on a mine.  
- The AI tracks knowledge about the board using logical sentences, representing the count of mines among sets of neighboring cells.

This project consists of two main files:

1. **minesweeper.py** – Handles all game logic and AI reasoning.
    - `Minesweeper` class: Implements the board, mines, and game rules.
    - `Sentence` class: Represents a logical statement about cells and their mine counts.
    - `MinesweeperAI` class: Maintains knowledge base and infers safe moves.
2. **runner.py** – Provides a Pygame-based interface to play the game.
    - Displays the board and updates as moves are made.
    - Accepts player input (mouse clicks) or runs the AI automatically.
    - Handles game over and restart functionality.

---

## 🧩 File Structure

```text
minesweeper-ai/
│
├── minesweeper.py       # Game logic and AI implementation
├── runner.py            # Pygame interface to play Minesweeper
├── requirements.txt     # Dependencies
├── LICENSE              # MIT License
└── README.md            # Documentation (this file)
```
### 🧠 Algorithm Details
**AI Knowledge Representation**
The AI tracks three main sets:
- `moves_made`: All cells that have already been revealed.
- `mines`: Cells known to contain mines.
- `safes`: Cells known to be safe.
The AI also maintains a knowledge base of `Sentence` objects:
- Each `Sentence` represents a set of cells and the count of mines among them.
- Example: A sentence with `cells={(0,0),(0,1),(1,0)}` and `count=1` indicates that one of these three cells is a mine.

- **Inference Logic**
The AI updates its knowledge using:

**1. Marking mines and safes:**  
- When a cell is known to be a mine or safe, the AI updates all sentences containing that cell.
**2. Adding new knowledge:**
- After revealing a safe cell, a new sentence is added for its neighbors with the known count of mines.

**3. Inferring new moves:**  
- If a sentence has a number of unknown cells equal to its mine count, all those cells are mines.
- If a sentence has a mine count of zero, all its cells are safe.
- Subset reasoning is used to infer additional sentences.

**Move Selection**
- Safe Move: Chooses a cell from safes that has not yet been revealed.
- Random Move: If no safe move is known, picks a random cell that is neither a known mine nor already revealed.
  ## ▶️ Usage

**1. Clone the repository:**
```python
git clone https://github.com/yourusername/minesweeper-ai.git
cd minesweeper-ai
```
2. Install dependencies:
```python
pip install -r requirements.txt
```
3. Run the game:
```python
python runner.py
```
- You can play manually or let the AI play automatically.
## 🧩 Dependencies / Requirements
- Python 3.8 or higher
- Pygame (pip install pygame)
No other external libraries are required.

## 💡 Notes
- The AI uses logical inference to deduce safe moves whenever possible.
- When no safe moves can be guaranteed, it resorts to random moves.
- Each move updates the knowledge base, potentially allowing further deductions.
- Designed to be fully compatible with the provided runner.py interface.

## 🏁 Credits
- Project inspired by CS50’s Introduction to Artificial Intelligence with Python, adapted for Minesweeper.
- Original concepts for logical inference and AI reasoning adapted from standard Minesweeper AI algorithms.

## 📄 License
```text
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.

IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```
