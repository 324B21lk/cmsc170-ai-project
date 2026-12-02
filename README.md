# CMSC 170 — AI Project

## Comparative Analysis of BFS, DFS, and A* for Grid-Based Pathfinding

**Group AOA | Moving AI Pathfinding Benchmarks | Dragon Age: Origins**

We implemented and evaluated Breadth-First Search (BFS), Depth-First Search (DFS), and A* on 330 pathfinding scenarios from three benchmark maps. Our study compares the quality of the resulting paths and the computational effort required to find them under the same movement rules.

[Project Website Source](docs/index.html) · [Experimental Results](results/summary.csv) · [Task Log](milestones/task_log.md) · [Milestone Reports](milestones/Milestone_1-4_AOA.pdf)

## Table of Contents

1. [Project Overview](#project-overview)
2. [Group Members](#group-members)
3. [Dataset](#dataset)
4. [Implemented Methods](#implemented-methods)
5. [Evaluation Methodology](#evaluation-methodology)
6. [Repository Structure](#repository-structure)
7. [Setup and Running](#setup-and-running)
8. [Testing](#testing)
9. [Experimental Results](#experimental-results)
10. [Conclusion and Limitations](#conclusion-and-limitations)
11. [Member Contributions and Documentation](#member-contributions-and-documentation)
12. [Collaboration Guidelines](#collaboration-guidelines)

## Project Overview

### Problem Statement

Given a two-dimensional grid containing walkable and blocked cells, the task is to find a valid route from a starting position to a goal position while avoiding obstacles. Each horizontal or vertical move costs one unit, and diagonal movement is not allowed.

### Motivation

Efficient pathfinding is important in video games, autonomous robot navigation, and route planning systems. Agents must reach their destinations while balancing route length and the computational effort needed to determine a route.

We compare BFS, DFS, and A* to examine how different search strategies affect path length, nodes explored, execution time, and success rate.

## Group Members

**Group Name:** AOA

| Member | Assigned Search Algorithm |
| --- | --- |
| Alde, Mark Kennard | A* |
| Omamalin, Dexter | BFS |
| Austria, Lakeisha Mae | DFS |

## Dataset

**Dataset:** Moving AI Pathfinding Benchmarks — Dragon Age: Origins (DAO), 2D grid maps

**Source:** [Moving AI — 2D Pathfinding Benchmarks](https://www.movingai.com/benchmarks/grids.html)

We selected three maps with different dimensions and obstacle layouts. The original maps and their corresponding scenario files are included in the [`dataset/`](dataset/) directory, so no additional dataset download is required.

### Selected Maps and Scenarios

| Map | Dimensions (W × H) | Available Valid Scenarios | Selected Scenarios |
| --- | ---: | ---: | ---: |
| `arena.map` | 49 × 49 | 130 | 130 |
| `arena2.map` | 281 × 209 | 910 | 100 |
| `brc000d.map` | 257 × 261 | 850 | 100 |
| **Total** | **3 maps** | **1,890** | **330** |

| Arena | Arena 2 | BRC000D |
| :---: | :---: | :---: |
| ![Arena map](docs/images/arena.png) | ![Arena 2 map](docs/images/arena2.png) | ![BRC000D map](docs/images/brc000d.png) |

The `.map` files describe the grid terrain, while the `.map.scen` files provide start–goal coordinates, map dimensions, difficulty buckets, and benchmark reference path lengths.

If the dataset files need to be restored, visit the [official benchmark page](https://www.movingai.com/benchmarks/grids.html), download the Dragon Age: Origins maps and scenario archives, and extract the three selected maps and their matching `.map.scen` files into `dataset/` using the filenames shown in the repository structure below.

### Data Preparation

[`dataset_loader.py`](dataset_loader.py) performs the following steps:

1. Loads the original maps and converts their terrain into two-dimensional grids.
2. Identifies passable cells (`.` and `G`) and treats other terrain as blocked for our search algorithms.
3. Parses scenario files and converts benchmark coordinates from `(x, y)` into `(row, column)`.
4. Validates map dimensions, start and goal coordinates, and terrain passability.
5. Removes duplicate scenarios and selects the required number of valid scenarios across difficulty buckets using random seed `170`.

The original maps use octile movement rules. Since our algorithms allow only four-directional movement, we calculate path lengths directly from the returned paths rather than treating the benchmark's reference distances as four-directional optimal lengths.

## Implemented Methods

All three algorithms were implemented from scratch using the Python standard library.

| Algorithm | Implementation | Search Strategy | Shortest Path Guaranteed? |
| --- | --- | --- | --- |
| Breadth-First Search (BFS) | [`bfs.py`](bfs.py) | FIFO queue; explores level by level | Yes, with unit movement costs |
| Depth-First Search (DFS) | [`dfs.py`](dfs.py) | LIFO stack; explores deeply before backtracking | No |
| A* Search | [`astar.py`](astar.py) | Priority queue; guided by path cost and heuristic | Yes, under our movement and heuristic assumptions |

### Breadth-First Search (BFS)

BFS explores cells in increasing distance from the start. Its queue and visited set prevent repeated exploration, and parent tracking reconstructs the shortest path when the goal is reached.

### Depth-First Search (DFS)

DFS uses a stack to explore one branch before backtracking. It tracks visited cells and reconstructs a valid path through parent references, but the path found may be substantially longer than the shortest possible route.

### A* Search

A* prioritizes cells using `f(n) = g(n) + h(n)`, where `g(n)` is the actual cost from the start and `h(n)` estimates the remaining distance to the goal.

We use Manhattan distance:

```text
h(n) = |row(n) - row(goal)| + |col(n) - col(goal)|
```

This heuristic is admissible and consistent for four-directional movement with unit costs.

## Evaluation Methodology

### Movement Rules

All algorithms use the same grid representation, start and goal positions, and movement constraints:

- Movement is limited to up, down, left, and right.
- Each movement costs one unit.
- Diagonal movement and traversal through blocked cells are prohibited.
- Path length equals the number of moves, calculated as `len(path) - 1`.

### Scenario Selection and Split

We use random seed `170` for reproducible scenario selection and splitting. The selected scenarios from each map are shuffled and divided into 70% development and 30% test sets. These are evaluation partitions, not training data; the algorithms do not learn parameters from either set.

| Map | Selected | Development | Test |
| --- | ---: | ---: | ---: |
| `arena.map` | 130 | 91 | 39 |
| `arena2.map` | 100 | 70 | 30 |
| `brc000d.map` | 100 | 70 | 30 |
| **Total** | **330** | **231** | **99** |

### Evaluation Metrics

| Metric | Description |
| --- | --- |
| Success Rate | Percentage of scenarios for which a valid path is found. |
| Path Length | Number of moves in a successful path. |
| Nodes Explored | Number of cells processed during the search, including the goal when reached. |
| Execution Time | Elapsed time for an algorithm call, measured using `time.perf_counter()`. |

### Experimental Procedure

[`evaluation.py`](evaluation.py) runs all three algorithms on the same 330 scenarios, with three timing trials per algorithm–scenario pair. It validates the returned paths and checks that success, path length, and explored-node counts are consistent between trials.

The mean execution time across the three trials is stored for each pair. Path validation is performed outside the timed interval. Dataset loading and CSV writing are also excluded from that interval.

This produces 990 algorithm–scenario records from 2,970 individual search runs. Summary statistics are calculated by algorithm, map, and scenario split. Average path length includes successful searches only; average nodes explored and execution time include all evaluated searches.

## Repository Structure

```text
cmsc170-ai-project/
├── dataset/
│   ├── arena.map
│   ├── arena.map.scen
│   ├── arena2.map
│   ├── arena2.map.scen
│   ├── brc000d.map
│   └── brc000d.map.scen
├── docs/
│   ├── images/
│   │   ├── arena.png
│   │   ├── arena2.png
│   │   └── brc000d.png
│   ├── index.html
│   ├── script.js
│   └── styles.css
├── milestones/
│   ├── Milestone_1-4_AOA.pdf
│   └── task_log.md
├── results/
│   ├── results.csv
│   └── summary.csv
├── tests/
│   ├── test_astar.py
│   ├── test_bfs.py
│   ├── test_dataset_loader.py
│   ├── test_dfs.py
│   └── test_evaluation.py
├── astar.py
├── bfs.py
├── dataset_loader.py
├── dfs.py
├── evaluation.py
├── .gitignore
└── README.md
```

## Setup and Running

### Requirements

- Python 3
- Git
- A web browser (optional, for viewing the project website)

The search algorithms, dataset loader, evaluation script, and unit tests use only Python standard-library modules. No third-party Python packages are required.

Run the following commands from the repository root. If your system uses `python3` instead of `python`, substitute it in the commands below.

### 1. Clone the Repository

```bash
git clone https://github.com/324B21lk/cmsc170-ai-project.git
cd cmsc170-ai-project
```

### 2. Verify Python

```bash
python --version
```

A virtual environment is optional because there are no external Python dependencies.

### 3. Load and Inspect the Dataset

```bash
python dataset_loader.py
```

The loader displays the three maps, their dimensions, terrain counts, valid and selected scenario counts, and a preview of the selected scenarios. The expected total is 330 selected scenarios.

### 4. Run the Individual Algorithms

```bash
python bfs.py
python dfs.py
python astar.py
```

BFS and DFS each demonstrate a search on the first selected scenario from `arena.map`. A* runs its standalone benchmark on all 330 selected scenarios and prints aggregate and per-map results. These scripts are useful for inspecting the individual implementations.

### 5. Reproduce the Comparative Results

```bash
python evaluation.py
```

This is the main command for reproducing our experiments. It uses the scenario targets, seed, split, and number of trials defined in `evaluation.py` and creates or overwrites the following files:

| Output | Description |
| --- | --- |
| [`results/results.csv`](results/results.csv) | Per-scenario results for each algorithm, including coordinates, split, success, path length, explored nodes, and mean execution time in seconds. |
| [`results/summary.csv`](results/summary.csv) | Aggregated performance metrics for each algorithm, map, and split. |

With unchanged source code and dataset files, the selected scenarios, splits, success rates, path lengths, and explored-node counts should remain reproducible. Execution times can vary with hardware, Python version, and system workload. Running the evaluation overwrites the committed CSV files with newly measured timings.

### 6. View the Project Website

To view the project website locally, run:

```bash
python -m http.server 8000 --directory docs
```

Open `http://localhost:8000` in a web browser. The website presents our project overview, dataset, methods, experimental results, and conclusions. Its displayed results are recorded project figures, not a live benchmark; rerunning the Python evaluation does not automatically update the website.

## Testing

Run the complete unit test suite:

```bash
python -m unittest discover -s tests -v
```

The repository contains 60 unit tests covering the dataset loader, BFS, DFS, A*, and evaluation functions.

The tests cover map and scenario parsing, input validation, obstacle avoidance, path reconstruction, unreachable goals, identical start and goal positions, scenario splitting, result validation, and metric aggregation.

Expected outcome:

```text
Ran 60 tests
OK
```

Successful paths must begin at the start, end at the goal, stay within map boundaries, avoid blocked cells, and contain only valid horizontal or vertical moves.

## Experimental Results

The following results are from the committed [`summary.csv`](results/summary.csv). Runtime is converted from seconds to milliseconds for readability.

### Overall Results — 330 Scenarios per Algorithm

| Algorithm | Success Rate | Average Path Length (moves) | Average Nodes Explored | Average Runtime (ms) |
| --- | ---: | ---: | ---: | ---: |
| BFS | 100% | **137.282** | 10,225.348 | 29.166 |
| DFS | 100% | 3,366.476 | 8,306.976 | 25.472 |
| A* | 100% | **137.282** | **3,622.933** | **20.736** |

### Test Set Results — 99 Scenarios per Algorithm

| Algorithm | Success Rate | Average Path Length (moves) | Average Nodes Explored | Average Runtime (ms) |
| --- | ---: | ---: | ---: | ---: |
| BFS | 100% | **132.626** | 9,317.343 | 26.571 |
| DFS | 100% | 3,309.172 | 8,274.970 | 25.856 |
| A* | 100% | **132.626** | **3,528.394** | **20.230** |

### Key Findings

- All three algorithms found valid paths in all 330 evaluated scenarios.
- BFS and A* returned equal path lengths for every scenario, consistent with their shortest-path guarantees under our movement rules.
- A* explored approximately 65% fewer nodes and recorded approximately 29% lower average runtime than BFS in the committed experiment.
- DFS returned paths approximately 24.5 times longer than BFS and A* on average, despite recording a lower average runtime than BFS.
- The test set shows the same overall performance pattern as the complete dataset.

The detailed per-scenario measurements and per-map summaries are available in the [`results/`](results/) directory.

## Conclusion and Limitations

A* provided the strongest overall balance between path quality and computational efficiency in our experiments. It matched BFS in path length while exploring fewer cells and recording the lowest average runtime. BFS provided a reliable shortest-path baseline, while DFS demonstrated the trade-off between finding a valid route and finding a short route.

These findings are specific to our selected maps, scenarios, implementations, and movement rules. We evaluated three static maps with four-directional unit-cost movement; the results do not establish performance for dynamic obstacles, weighted terrain, diagonal movement, or every possible map. Runtime measurements depend on the execution environment. Memory consumption was not measured.

## Member Contributions and Documentation

As a group, we completed the dataset preparation, search algorithm implementations, comparative evaluation, unit testing, project documentation, website, and presentation materials.

Our individual contributions and milestone progress are documented separately:

- [Task Log — Member Contributions](milestones/task_log.md)
- [Milestone 1–4 Progress Reports](milestones/Milestone_1-4_AOA.pdf)

## Collaboration Guidelines

We use GitHub to organize our source code and track project changes. The project workflow covers dataset preparation, algorithm implementation, integration, testing, and evaluation.

We track our contributions through Git commits, milestone reports, and our task log. Changes are pushed to the shared repository using descriptive commit messages.

Example commit messages:

- `feat(bfs): implement breadth-first search`
- `fix(dataset): correct coordinate validation`
- `test(search): add pathfinding test cases`
- `docs: update project documentation`

Use descriptive `snake_case` names, consistent indentation, and clear comments. Keep search algorithm and evaluation implementations independent of libraries that provide ready-made search methods.
