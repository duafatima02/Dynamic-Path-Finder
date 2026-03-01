
# Pathfinding Pro

Pathfinding Pro is an interactive pathfinding algorithm visualizer built with **Pygame**. It allows users to simulate and compare different search algorithms in real-time using a dynamic grid interface.

## Features

* A* (A-Star) Algorithm
* Greedy Best-First Search (GBFS)
* Manhattan and Euclidean heuristics
* Adjustable grid size
* Adjustable simulation speed
* Dynamic obstacle generation
* Random maze generation
* Real-time performance metrics:

  * Nodes Visited
  * Path Length
  * Execution Time (ms)
* Interactive UI with buttons, sliders, and tooltips

## Controls

### Mouse Controls

* **Left Click (Grid):** Add barrier
* **Right Click (Grid):** Remove barrier
* **Buttons:** Select algorithm, start/stop simulation
* **Sliders:** Adjust grid size and simulation speed

### Toolbar Sections

* Algorithm Controls
* Simulation Controls
* Utility Functions
* Simulation Settings
* Performance Metrics

## Requirements

* Python 3.x
* Pygame

Install dependencies:

```
pip install pygame
```

## How to Run

```
python your_file_name.py
```

## Algorithms Implemented

### A*

Uses:

* g(n) → cost from start
* h(n) → heuristic estimate to goal
* f(n) = g(n) + h(n)

### Greedy Best-First Search (GBFS)

Uses:

* h(n) only (heuristic-based search)

## Heuristics

* **Manhattan Distance**
* **Euclidean Distance**

## Screen Compatibility

Optimized for:

* 1366 × 768
* 1920 × 1080

Window size: 1200 × 700

## Educational Purpose

This project is ideal for:

* Understanding pathfinding algorithms
* Visualizing search behavior
* Comparing heuristic performance
* Demonstrating AI search techniques

