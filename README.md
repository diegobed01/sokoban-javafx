# Sokoban – Puzzle Game with Automatic Solver

> 🇪🇸 *Versión en español más abajo.*

A complete desktop version of **Sokoban**, the classic puzzle game where you push boxes onto goal squares. It has player accounts, statistics, a leaderboard, save/load, and a button that **solves the level for you**.

<!-- Add a screenshot or GIF here -->
<!-- ![Sokoban gameplay](docs/gameplay.gif) -->

## Features
- Register and log in with a player profile
- Levels loaded from JSON files
- Counts moves, box pushes and time for each game
- Saves and loads games in progress
- Player statistics and a leaderboard
- **Automatic solver** that finds a solution for the current level

## How the solver works
The solver searches the possible game states, using two structures we built ourselves:
- a **custom priority queue**, which explores the most promising states first;
- a **transposition table**, which skips positions it has already seen.

## Under the hood
- **MVC architecture** with 7 JavaFX screens: main menu, register, game, victory, game over, stats and help.
- **Custom data structures**: linked list, stack, queue, priority queue, binary search tree and iterators.
- **Graph algorithms tested on their own**: adjacency list and matrix graphs, Dijkstra and Floyd-Warshall.
- **Unit tests** with JUnit for the board, game controller, game state, solver and every data structure.
- Full documentation: requirements (RF1–RF16), user stories, ADTs, complexity analysis and test cases.

## Tech stack
Java 17 · JavaFX · Maven · Gson · JUnit

## Run it
Requires JDK 17+ and Maven.

```bash
mvn clean javafx:run   # launch the game
mvn test               # run unit tests
```

## Team
- **Diego Bedoya**
- *Juan Diego Mendoza*
- *Juan Pablo Gómez*

Built for Universidad Icesi (Algorithms & Programming II), 2026.
Tile graphics: free Sokoban tileset (see its license in the original asset pack).

---

## 🇪🇸 Español

Versión completa de **Sokoban**, el juego de empujar cajas hasta su lugar. Incluye registro de jugadores, estadísticas, ranking, guardar y cargar partida, y un **solucionador automático**. El solucionador busca entre los estados posibles del juego con una cola de prioridad y una tabla de transposición propias. La arquitectura es MVC, con 7 pantallas en JavaFX, y el proyecto tiene pruebas unitarias para la lógica y las estructuras de datos.
