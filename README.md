# Base-Algorithms-Js

Play area for some basic algorithms, implemented in JavaScript.

Each file is a standalone script. It defines the algorithm(s) and then runs them against some sample data, printing the results to the console. There are no dependencies and no build step.

## Requirements

- [Node.js](https://nodejs.org/)

## Running an example

From the repo root:

```
node Fibonacci.js
```

Swap in any file name from the table below.

## Contents

| File | What it covers |
|------|----------------|
| `Algorithms.js` | Sorting and searching: bubble sort, merge sort, quick sort, selection sort, binary search. Also a binary tree node with depth-first and breadth-first traversal. |
| `Fibonacci.js` | Three ways to get the nth Fibonacci number: plain recursion, memoization, and an iterative version with fixed storage. Time and space complexity are noted in the comments. |
| `FloodFill.js` | Flood fill on a 2D grid, in recursive and stack-based versions. |
| `MazeSearch.js` | Finding a path through a maze from `S` to `F`: recursive DFS, stack-based DFS and queue-based BFS (which finds the shortest path). Includes a solvable and an unsolvable maze. |
| `GraphTraversal_Djikstra.js` | Dijkstra's shortest path algorithm, printing the cost and route to each vertex. |
| `GraphTraversal_Bellman-Ford.js` | Bellman-Ford shortest paths, which handles negative edge costs. |
| `StockPrices.js` | Best time to buy and sell a stock for maximum profit: one version reports the buy and sell days, the other returns the profit only. |

## Example output

`node GraphTraversal_Djikstra.js`:

```
vertex S - cost: 0 via
vertex A - cost: 4 via S
vertex B - cost: 7 via S -> E -> D -> C
vertex C - cost: 6 via S -> E -> D
vertex D - cost: 3 via S -> E
vertex E - cost: 2 via S
```

`node StockPrices.js` (first case):

```
Given 7,1,5,3,6,4 you should Buy on Day: 1 and Sell on Day: 4 producing a Profit of: 5
```

## Known issues

- The scripts run their examples as soon as they're loaded and export nothing, so they can't be `require`d as a library yet.

## License

No license has been specified for this repository.
