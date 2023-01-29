# About module
In graph theory, a connected component is a subgraph in which there exists a path between every pair of vertices, i.e., every vertex is reachable from every other vertex. Connected components are used to determine the structure of a graph and are used in algorithms such as finding bridges and articulation points.

In this module, you could find the functions that find connected components in graph, number of connected components and subgraph by connected component. 

# Find a connected components in a graph
This function `connectedComponents` computes the connected components of a graph represented as an object with nodes and links. The input graph is first transformed into an adjacency list representation, where each node has a list of its neighboring nodes.

The function then performs a depth-first search (dfs) on each node in the graph, marking visited nodes as it goes. When a new component is encountered, a new component array is created and nodes are added to it during the dfs. The final result is an array of connected component arrays, where each component array contains the nodes that belong to the same component.

The `visited` object keeps track of which nodes have been visited, and the `dfs` function performs the depth-first search. The `getNodeByI`d function is used to retrieve a node object from the graph based on its id.

**Example:**

`addNode(graph, 'Node A');`

`addNode(graph, 'Node B');`

`addNode(graph, 'Node C');`

`addNode(graph, 'Node D');`

`addLink(graph, 'Node A', 'Node B');`

`addLink(graph, 'Node A', 'Node C');`

`console.log(connectedComponents(graph)); //Output: Array of length 2`