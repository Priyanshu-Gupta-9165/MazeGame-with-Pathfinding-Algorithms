

# 🧩 MazeGame with Pathfinding Algorithms

<p align="center">
    <img width="224" alt="MazeGame Screenshot" src="https://github.com/user-attachments/assets/df48f45f-a562-4d30-83f9-0a9cb1a96009">
</p>


## 📑 Table of Contents
- [🔎 Overview](#overview)
- [✨ Features](#features)
- [💻 Installation & Requirements](#installation--requirements)
- [🚀 Usage](#usage)
- [📁 Project Structure](#project-structure)
- [🧭 Pathfinding Algorithms](#pathfinding-algorithms)
- [🖼️ Screenshots](#screenshots)
- [🌟 Future Improvements](#future-improvements)
- [🙌 Credits](#credits)


## 🔎 Overview

MazeGame is an interactive graphical maze game built with Python and Tkinter. It allows users to generate random mazes, navigate them manually, and visualize the process of various pathfinding algorithms as they solve the maze in real time.

This project is ideal for:
- 🎓 Learning and teaching pathfinding algorithms
- 👀 Demonstrating algorithmic concepts visually
- 🧪 Experimenting with maze generation and solving


## ✨ Features

- 🌀 **Random Maze Generation:** Uses Depth-First Search (DFS) to generate unique mazes every run.
- 🎮 **Interactive Player Movement:** Navigate the maze using your keyboard's arrow keys.
- 👁️‍🗨️ **Algorithm Visualization:** Watch as the following algorithms solve the maze step-by-step:
    - 🌲 Depth-First Search (DFS)
    - 🌊 Breadth-First Search (BFS)
    - 🏁 Dijkstra's Algorithm
    - ⭐ A* (A-star) Algorithm
- 🌈 **Colorful, Real-Time Animation:** Each algorithm uses a distinct color for its search path.
- 🖥️ **Simple GUI:** Built with Tkinter for easy cross-platform use.


## 💻 Installation & Requirements

### Prerequisites
- 🐍 Python 3.7 or higher
- 🖼️ Tkinter (usually included with standard Python installations)

### To install Tkinter (if not already installed):
On Windows:
```powershell
pip install tk
```
On Linux (Debian/Ubuntu):
```bash
sudo apt-get install python3-tk
```


## 🚀 Usage

1. 📥 **Clone or Download the Repository**
2. 📂 **Navigate to the Project Directory**
3. ▶️ **Run the Game:**
    ```bash
    python maze.py
    ```
4. 🎯 **Controls:**
    - ⬅️➡️⬆️⬇️ Use the arrow keys to move the player through the maze.
    - 🖱️ Click the buttons to visualize different pathfinding algorithms.


## 📁 Project Structure

- `maze.py` — Main script containing the MazeGame class, maze generation, player movement, and all pathfinding algorithms.
- `README.md` — Project documentation and instructions.


## 🧭 Pathfinding Algorithms

### 🌲 Depth-First Search (DFS)
Explores as far as possible along each branch before backtracking. Not guaranteed to find the shortest path, but is simple and fast for maze generation.

### 🌊 Breadth-First Search (BFS)
Explores all neighbors at the current depth before moving deeper. Guarantees the shortest path in an unweighted maze.

### 🏁 Dijkstra's Algorithm
Finds the shortest path by always expanding the node with the lowest cumulative cost. Guarantees the shortest path, but can be slower than BFS in uniform-cost mazes.

### ⭐ A* (A-star) Algorithm
Enhances Dijkstra’s by using a heuristic (Manhattan distance) to guide the search, making it faster and more efficient in most cases.


## 🖼️ Screenshots

<p align="center">
    <img src="https://github.com/user-attachments/assets/9c9f52a9-2816-43a3-b4ab-620cdfb8f7aa" alt="DFS Example" width="400"/>
    <img src="https://github.com/user-attachments/assets/d616d7ca-7320-4533-8a37-01994aae360b" alt="BFS Example" width="400"/>
    <img src="https://github.com/user-attachments/assets/e579b71c-e457-48ac-ae19-e3c0c18c7df7" alt="Dijkstra Example" width="400"/>
    <img src="https://github.com/user-attachments/assets/d2e956fc-0529-49cf-8686-9fb51a3ca570" alt="A* Example" width="400"/>
</p>


## 🌟 Future Improvements

- ➕ Add more algorithms (e.g., Greedy Best-First Search)
- 🏗️ Implement additional maze generation algorithms (e.g., Prim's, Kruskal's)
- ⚙️ Add customization options for maze size and difficulty
- 🎵 Improve GUI design and add sound effects



## 🙌 Credits

Developed by **Priyanshu Gupta**.

Inspired by classic maze games and educational algorithm visualizations.
