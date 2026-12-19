# AI Chess Agent & Search Optimization

## Overview

This project explores different approaches to AI chess gameplay, from random move selection to more advanced search algorithms. The goal was to compare how different agents make decisions and how search optimization affects performance.

Completed as part of my Advanced AI graduate coursework (CAP5636) at the University of Central Florida.

## Technologies Used

- Python
- python-chess
- Jupyter Notebook

## Project Objectives

- Develop a chessboard evaluation function.
- Implement and compare different chess agents.
- Apply minimax and alpha-beta pruning.
- Implement time-limited search using iterative deepening.
- Compare search depth, execution time, and nodes visited.
- Evaluate agent performance through simulated chess games.

## Results

The following results compare minimax and alpha-beta pruning at a search depth of 3.

| Chess Position | Minimax Nodes | Alpha-Beta Nodes |
|---|---:|---:|
| Starting position | 9,322 | 851 |
| After e4 and e5 | 25,689 | 1,565 |
| After four opening moves | 24,941 | 1,767 |

Alpha-beta pruning reduced the number of nodes visited by approximately 91–94% while maintaining the same minimax evaluation results across all three tested positions.

## What I Learned

This project helped me better understand adversarial search, recursive algorithms, heuristic evaluation, and the trade-offs between search depth and execution time.

## Acknowledgments

The chess framework and assignment instructions were provided by the course instructor at UCF. AI-assisted coding was used in accordance with course guidelines and documented in the notebook.
