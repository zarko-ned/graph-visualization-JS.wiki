# About module
In graph theory, a connected component is a subgraph in which there exists a path between every pair of vertices, i.e., every vertex is reachable from every other vertex. Connected components are used to determine the structure of a graph and are used in algorithms such as finding bridges and articulation points.

![Components](https://i.ibb.co/1QCPR8q/image.png)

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

`console.log(connectedComponents(graph)); //Output: Two arrays. Array 1: ['Node A', 'Node B', 'Node C'], Array 2: ['Node 2']`

![Simple components](https://i.ibb.co/LQMgjD5/image.png)

# Get number of connected components in graph
The `numberOfConnectedComponents` calculates the number of connected components in a given graph. The input `graph` is an object that contains nodes and links, which are used to form an adjacency list representation of the graph.

The function starts by initializing an adjacency list `adjList` to store the graph structure, as well as a `visited` object to keep track of the nodes that have already been processed.

The main logic of the function is performed in a loop that iterates over all nodes in the graph. For each node, if it has not been visited yet, the function increments the `componentCount` and performs a depth-first search (DFS) starting from the current node.

The DFS function is implemented as a separate function `dfs`, which takes a node as its argument and visits all its neighbors by recursively calling `dfs` on each unvisited neighbor.

Finally, the function returns the number of connected components, which is stored in the `componentCount` variable.

**Example:**

`addNode(graph, 'Node A');`

`addNode(graph, 'Node B');`

`addNode(graph, 'Node C');`

`addNode(graph, 'Node D');`

`addLink(graph, 'Node A', 'Node B');`

`addLink(graph, 'Node A', 'Node C');`

`console.log(numberOfConnectedComponents(graph)); //Output: 2`

# Get subgraph of a graph by connected component
The `getSubgraph` function returns a subgraph of the input graph graph, consisting of a given connected component `connectedComponent`. The output subgraph is an object with two properties, `nodes` and `links`, that store the nodes and links of the subgraph, respectively.

The function starts by initializing an empty subgraph `subgraph`.

Next, it adds all nodes in the connected component `connectedComponent` to the `subgraph.nodes` array.

Finally, it adds all links from `graph.links` that have both their source and target in the connected component to the `subgraph.links` array.

The function returns the `subgraph` object as its result.

**Example:**

`addNode(graph, 'Node A');`

`addNode(graph, 'Node B');`

`addNode(graph, 'Node C');`

`addNode(graph, 'Node D');`

`addLink(graph, 'Node A', 'Node B');`

`addLink(graph, 'Node A', 'Node C');`

`let components = connectedComponents(graph);`

`Get new graph object`

`let subraph = getSubgraph(g, components[0]);`