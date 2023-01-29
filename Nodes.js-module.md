# About module
This module contains all the necessary functions related to one node in the graph.

# Getting node by Node ID

The `getNodeById` function is a utility function for retrieving a node from a graph object, based on its `id`. The function takes two arguments as input: `graph` object and `id`. It searches the `nodes` array of the `graph` object for a node with a matching `id` property, and returns that node.

If a node with the specified id is not found in the graph, the function throws an error with the message.

The `getNodeById` function can be used to retrieve a specific node from a graph, making it easier to access its properties and manipulate it as needed.

**Example:**

`cont someNode = getNodeById(graph, 2);`