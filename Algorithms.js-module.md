# About module
This module contains the necessary algorithms for graph manipulation.

# BFS (Breadth-First Search) algorithm
BFS (Breadth-First Search) is a graph traversal algorithm that visits all the vertices of a graph in breadth-first order.

The `bfs` function takes 3 parameters:
- `graph`: A data structure representing a graph. It contains a set of nodes and links between them.
- `startNode`: The node from which the search starts.
- `visitFn`: A callback function that will be called for each node visited.

The function performs a breadth-first search by using a queue to keep track of nodes to visit and a set to store visited nodes.

1. It starts by adding the `startNode` to the queue and marking it as visited.
2. The function then enters a loop that continues until the queue is empty.
3. In each iteration, the function dequeues the first node from the queue, calls the `visitFn` on it and finds its neighbors.
4. For each neighbor that has not been visited, the function adds it to the queue and marks it as visited.
5. The loop then continues until all nodes have been visited.

The `findNeighbors` function is a helper function that finds all neighbors of a node. It takes 3 parameters:
- `graph`: The graph data structure.
- `nodeName`: The name of the node to find neighbors for.
- `byNodeId`: A flag that indicates if the search should be done by node id or node name.

The function returns an array of neighbors for the given node.

**Example:**

`// Define what to do for current node`

`const visitFn = node => console.log('Node name: ' + node.name + ' Node ID: ' + node.id);`

`// Call BFS algorithm`

`bfs(graph, startNode, visitFn);`