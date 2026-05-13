# Algorithm Comparison Report

## Project Overview

The Universal Graph Algorithm Playground is an educational tool for learning graph algorithms through animation. It lets users create weighted graphs and observe each algorithm step by step.

## Algorithms Implemented

| Algorithm | Problem Solved | Exact or Approximate | Main Data Structure | Time Complexity |
|---|---|---|---|---|
| Dijkstra | Shortest path with non-negative weights | Exact | Priority queue concept | O((V + E) log V) |
| Prim | Minimum Spanning Tree | Exact | Min-heap candidate edges | O(E log V) |
| Kruskal | Minimum Spanning Tree | Exact | Sorted edge list + Union-Find | O(E log E) |
| Brute Force DFS | All simple paths between two nodes | Exact for small graphs | Recursion stack | Exponential |

## Exact vs Approximate Discussion

This project focuses mainly on exact graph algorithms. Dijkstra, Prim and Kruskal are efficient exact algorithms for their specific graph problems. The brute force path finder is also exact, but it becomes impractical quickly because the number of possible simple paths can grow exponentially.

## Key Comparison

Prim and Kruskal solve the same MST problem but use different strategies.

Prim starts with one node and grows the tree outward by repeatedly choosing the cheapest edge connecting the current tree to a new node.

Kruskal sorts all edges globally and adds the cheapest edge that does not create a cycle.

Both should return the same total MST weight on a connected graph, although they may choose different edges if there are equal-weight ties.

## Why Dijkstra is Better Than Brute Force for Shortest Paths

Brute force finds every possible simple path, calculates each path weight, and then selects the minimum. This works on small graphs but becomes very slow on dense graphs.

Dijkstra avoids checking every path. It always finalizes the currently closest unvisited node and relaxes outgoing edges. This is much faster for larger graphs with non-negative weights.

## Suggested Demonstration

1. Load the sample graph.
2. Run Dijkstra from A to F and step through the relaxation process.
3. Run Brute Force from A to F and compare the number of paths discovered.
4. Run Prim and Kruskal, then use the comparison button to confirm the same MST weight.

## Limitations

- The tool treats edges as undirected.
- Dijkstra assumes all edge weights are non-negative.
- The brute force path finder should only be used on small graphs.
- The app is designed for education rather than industrial-scale graph processing.
