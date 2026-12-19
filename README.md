# Carcassonne – C Implementation

Implementation of the **Carcassonne board game** in C as part of the Imperative Programming course at ENSEIRB-MATMECA.

The project focuses on software engineering in C, data structures, graph representation, client-server communication, dynamic libraries, and automated testing.

## Overview

Carcassonne is a tile-placement board game in which players build a shared landscape by placing tiles and expanding cities, roads, and other features.

This project implements the game's core mechanics through a C-based architecture, separating the game engine, board representation, and player strategies.

## Features

- **Game engine:** Implementation of the core game logic and board management.
- **Graph representation:** Modeling the game board using graph-based data structures.
- **Client-server architecture:** Communication between the game server and player clients.
- **Dynamic libraries:** Player strategies loaded at runtime using shared libraries (`.so`).
- **Automated testing:** Test suites for validating the implementation.
- **Graph visualization:** Tools for visualizing the board graph after execution.
- **Build automation:** Makefile-based compilation of the different project components.

## Technologies

| Technology | Usage |
|---|---|
| C | Core implementation |
| Make | Build automation |
| GCC | Compilation |
| Dynamic libraries | Runtime loading of player strategies |
| Graphs | Board representation |
| gcov | Code coverage analysis |

## Project Structure

The project is organized into several components:

- **Game server:** Handles game execution and player interactions.
- **Player libraries:** Shared libraries implementing player strategies.
- **Board management:** Handles tile placement and board representation.
- **Graph implementation:** Provides the graph-based representation of the board.
- **Tests:** Contains automated tests for the different components.

## Getting Started

### Prerequisites

You need a C compiler and the following tools:

- GCC
- GNU Make
- Standard C development libraries

### Compilation



Compile and run the test suites:

```bash
make test
```

Or compile all test suites:

```bash
make alltests
```

Build the project without running the tests:

```bash
make build
```

Compile the dynamic libraries and client components:

```bash
make client
```

### Execution

Start a game using the server and two player libraries:

```bash
./install/server ./install/libplayer1.so ./install/libplayer2.so
```

### Graph Visualization

To visualize the graph generated after game execution:

```bash
make show
```

## Project Report

A detailed report describing the project's design choices, implementation, graph representation, and technical challenges is available in the repository.

## Academic Context

**Institution:** ENSEIRB-MATMECA  
**Department:** Computer Science  
**Course:** Imperative Programming – Semester 6  
**Academic Year:** 2023–2024

**Authors:**
- Mohammed Dlimi
- Ismail Hatti
- Ossama Aidoun

## Original Assignment

The project was developed based on the following assignment:

[Carcassonne – Programming in C (LaBRI)](https://www.labri.fr/perso/renault/working/teaching/projets/2023-24-S6-C-Carcassonne.php)

---

*Academic project developed at ENSEIRB-MATMECA.*
