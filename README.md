# Uninformed Search Algorithms in Python

## 📌 Project Overview
This project implements and compares three basic uninformed search algorithms used in Artificial Intelligence. The goal is to understand how each algorithm works and how they perform when applied to graph traversal problems.

The algorithms included are:
- Breadth First Search (BFS)
- Depth First Search (DFS)
- Iterative Deepening Depth First Search (IDDFS)

Each algorithm is implemented in Python and tested using simple graph examples to show their behaviour and differences.


## 🎯 Aim
The aim of this project is to implement uninformed search algorithms and analyse how they perform in terms of time complexity, space usage, and whether they always find a solution.


## 🧠 Algorithms Implemented

### 1. Breadth First Search (BFS)
- Explores the graph level by level
- Uses a queue data structure
- Guarantees the shortest path in an unweighted graph
- Can use a lot of memory for large graphs


### 2. Depth First Search (DFS)
- Explores as deep as possible along each branch before backtracking
- Uses a stack or recursion
- Uses less memory compared to BFS
- Does not always guarantee the shortest path


### 3. Iterative Deepening Depth First Search (IDDFS)
- Combines the benefits of BFS and DFS
- Performs DFS with increasing depth limits
- Uses less memory like DFS
- Still guarantees finding the shallowest solution like BFS
