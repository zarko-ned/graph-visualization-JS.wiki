# About module
This javascript module contains fundamental functions that represent and manipulate a graph. Using this module, it is possible to easily create a graph, and add nodes and branches to it. Also, it is possible to easily get the number of nodes in the graph and make a copy of it.

# Graph respresentation
Function, `createGraph()`, creates and returns a JavaScript object representing a graph.

The function creates an empty object with two properties: `nodes` and `links`. The `nodes` property is an empty array that will hold the vertices (or nodes) of the graph, and the `links` property is an empty array that will hold the edges (or links) of the graph.

Once the object is created, the `Object.seal()` method is called on it. This method "seals" the object, which means that new properties cannot be added to the object, existing properties cannot be removed, and existing properties cannot be modified. This can be useful for ensuring that the object remains in a consistent state, and that its properties cannot be accidentally modified.

Once the object is sealed, the function returns it. This returned object can be used to add vertices, edges, and other properties to the graph as needed.

The `createGraph()` function can be used as a starting point for building more complex graph data structures, or for creating multiple instances of a graph.