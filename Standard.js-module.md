# About module
This javascript module contains fundamental functions that represent and manipulate a graph. Using this module, it is possible to easily create a graph, and add nodes and branches to it. Also, it is possible to easily get the number of nodes in the graph and make a copy of it.

# Graph respresentation
Function, `createGraph()`, creates and returns a JavaScript object representing a graph.

The function creates an empty object with two properties: `nodes` and `links`. The `nodes` property is an empty array that will hold the vertices (or nodes) of the graph, and the `links` property is an empty array that will hold the edges (or links) of the graph.

Once the object is created, the `Object.seal()` method is called on it. This method "seals" the object, which means that new properties cannot be added to the object, existing properties cannot be removed, and existing properties cannot be modified. This can be useful for ensuring that the object remains in a consistent state, and that its properties cannot be accidentally modified.

Once the object is sealed, the function returns it. This returned object can be used to add vertices, edges, and other properties to the graph as needed.

The `createGraph()` function can be used as a starting point for building more complex graph data structures, or for creating multiple instances of a graph.

# Adding node to graph
The `addNode()` function is used to add a new node (or vertex) to an existing graph. The function takes four parameters:

* `graph`: The graph object to which the new node will be added. This should be the object returned by the createGraph() function or a similar function.
* `nodeName`: A string representing the name of the new node.
* `nodeId`: A unique identifier for the new node. If this parameter is not provided, the function will automatically assign an ID to the node by taking the maximum existing ID + 1.
* `size`: The size of the node, this is an optional parameter with default value 3.

The function starts by creating a new variable `newNode` which will hold the properties of the new node.

If the `nodeId` parameter is `undefined`, the function will assign an ID to the node by taking the maximum existing ID + 1. In this case a new object `newNode` is created with `id`, `name` and `size` properties.

If the `nodeId` parameter is provided, the function will check if a node with the same ID already exists in the `graph.nodes` array. If it does, the function throws an error with a message.
If not, the function creates a new object newNode with id, name and size properties.

Finally, the new node object is added to the `graph.nodes` array using the `push()` method.

This function can be used to add multiple nodes to a graph, as long as each node has a unique ID. It is important to note that the function doesn't check if the size is a number, it just assigns whatever value is passed to the size parameter to the size property of the node.

# Adding link to graph
