# About module
This module contains the necessary algorithms for graph manipulation.

# BFS (Breadth - First Search) algorithm
BFS (Breadth - First Search) is a graph traversal algorithm that visits all the vertices of a graph in breadth-first order.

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

`//Define what to do for current node`

`const visitFn = (node) => {
  console.log('Visited node: ' + node.name + ' ' + node.id);
};`

`//Call BFS algorithm`

`bfs(graph, startNode, visitFn);`

# DFS (Depth - First Search) algorithm
The `dfs` function is an implementation of the depth-first search algorithm for a graph data structure.

The function takes three parameters:

* `graph`: An object representing the graph. It must contain a `nodes `property that is an array of nodes, and a `links` property that is an array of links between nodes.
* `startNode`: The node to start the search from. It can be either a node object with a name property or a string representing the node `name`.
* `visitFn`: A callback function that will be called for each visited node.

The function also uses an inner `findNeighbors` function to get an array of neighbors for a given node. The `findNeighbors` function takes two parameters:

* `graph`: The graph object.
* `nodeName`: The node name or node id.

The `dfs` function creates a stack for storing the nodes to visit and a set for storing the visited nodes. The start node is added to the stack and marked as visited.

While the stack is not empty, the function pops the top node from the stack, calls the visit function on the node, and gets the neighbors of the current node. For each neighbor of the current node, if it has not been visited, the neighbor is added to the stack and marked as visited.

The algorithm continues until all nodes have been visited.

**Example:**

`// Define what to do for current node`

`const visitFn = (node) => {
   console.log('Visited node: ' + node.name + ' ' + node.id);
};`

`// Call DFS algorithm`

`dfs(graph, startNode, visitFn);`