# About module
This module contains all the necessary functions related to one node in the graph.

# Getting a node by node ID
The `getNodeById` function is a utility function for retrieving a node from a graph object, based on its `id`. The function takes two arguments as input: `graph` object and `id`. It searches the `nodes` array of the `graph` object for a node with a matching `id` property, and returns that node.

If a node with the specified id is not found in the graph, the function throws an error with the message.

The `getNodeById` function can be used to retrieve a specific node from a graph, making it easier to access its properties and manipulate it as needed.

**Example:**

`cont someNode = getNodeById(graph, 2);`

# Getting a node or list of nodes by node name
The `getNodesByName` function is a utility function for retrieving nodes from a `graph` object, based on their `name` property. The function takes two arguments as input: `graph` and `name`. It filters the `nodes` array of the `graph` object for nodes with a matching `name` property, and returns the found nodes.

If no nodes with the specified `name` are found in the graph, the function throws an error with the message.

If only one node with the specified `name` is found, the function returns that single node. If multiple nodes with the specified `name` are found, the function returns an array of all those nodes.

The `getNodesByName` function can be used to retrieve one or multiple nodes from a graph, based on their `name` property, making it easier to access their properties and manipulate them as needed.

**Example:**

`addNode(graph, 'A', 0);`

`addNode(graph, 'A', 1);`

`addNode(graph, 'B');`

`const x = getNodesByName(graph, 'A');`

`const y = getNodesByName(graph, 'B');`

`console.log(x instaceof Array); //Output: true`

`console.log(y instaceof Array); //Output: false`

# Get a node degree
The `getNodeDegree` function takes a graph object and a node identifier (`nodeName`) as input parameters. It also takes an optional parameter `byNodeId`, which determines whether the node identifier is a node name (default) or a node id.

The function iterates over the `links` property of the graph object and checks if the node identifier (`nodeName`) matches either the source or target of a link. If the `byNodeId` parameter is set to `true`, the function will look for a node with the same id as `nodeName` in the `nodes` property of the graph object. If the `byNodeId` parameter is not set or is set to `false`, the function will look for a node with the same name as `nodeName`. If a node with the specified identifier is not found, the function throws an error.

The function keeps track of the number of links that have the node identifier (`nodeName`) as their source or target and stores this count in the `degree` variable.

Finally, the function returns the `degree` of the node, which is the number of links that are connected to it.

**Example:**

`addNode(graph, 'A');`

`addNode(graph, 'B');`

`addNode(graph, 'C');`

`addLink(graph, 'A', 'C');`

`addLink(graph, 'A', 'B');`

`console.log(getNodeDegree(graph, 'A'); //Output: 2`