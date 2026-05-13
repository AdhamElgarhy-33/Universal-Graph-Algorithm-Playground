# Project 16: Universal Graph Algorithm Playground

This project is an interactive educational graph playground. Users can build a weighted graph and run four algorithms step by step:

- Prim's Algorithm for Minimum Spanning Tree
- Kruskal's Algorithm for Minimum Spanning Tree
- Dijkstra's Algorithm for Shortest Path
- Brute Force Path Finder using DFS backtracking

## How to run

Open `index.html` in any modern browser. No server or installation is required.

## How to use

- Click empty space to add a node.
- Drag from one node to another to add a weighted edge.
- Double click an edge weight to edit it.
- Right click a node or edge to delete it.
- Choose an algorithm, source node, and target node where needed.
- Press `Prepare`, then `Step` to animate one step at a time, or `Run All`.
- Use `Export Graph JSON` to save the graph.
- Use `Export Step Log` to save algorithm notes.

## Algorithms included

### Dijkstra's Algorithm
Finds the shortest path from a source node to all other nodes using a priority queue idea. The display shows finalized nodes, queued nodes, and relaxed edges.

### Prim's Algorithm
Builds a minimum spanning tree from a selected root node. The display shows the growing tree, candidate edge heap, and cumulative MST weight.

### Kruskal's Algorithm
Builds a minimum spanning tree by sorting edges by weight and using Union-Find to reject cycle-forming edges.

### Brute Force Path Finder
Enumerates every simple path from a selected source to a selected target using DFS backtracking. It highlights why brute force becomes slow as graph density increases.

## Deliverables covered

- Interactive graph canvas
- Step-by-step algorithm panel
- Visible data structures: priority queue, heap, Union-Find, path list
- Prim vs Kruskal comparison
- Brute force path enumeration
- Export graph and export step log features
