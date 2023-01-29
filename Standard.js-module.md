# About module
This javascript module contains fundamental functions that represent and manipulate a graph. Using this module, it is possible to easily create a graph, and add nodes and branches to it. Also, it is possible to easily get the number of nodes and edges in the graph and make a copy of it.

# Graph respresentation
Function, `createGraph()`, creates and returns a JavaScript object representing a graph.

The function creates an empty object with two properties: `nodes` and `links`. The `nodes` property is an empty array that will hold the vertices (or nodes) of the graph, and the `links` property is an empty array that will hold the edges (or links) of the graph.

Once the object is created, the `Object.seal()` method is called on it. This method "seals" the object, which means that new properties cannot be added to the object, existing properties cannot be removed, and existing properties cannot be modified. This can be useful for ensuring that the object remains in a consistent state, and that its properties cannot be accidentally modified.

Once the object is sealed, the function returns it. This returned object can be used to add vertices, edges, and other properties to the graph as needed.

The `createGraph()` function can be used as a starting point for building more complex graph data structures, or for creating multiple instances of a graph.

**Example:**

`const myGraph = createGraph();`

# Adding nodes to a graph
The `addNode()` function is used to add a new node (or vertex) to an existing graph. The function takes four parameters:

* `graph`: The graph object to which the new node will be added. This should be the object returned by the createGraph() function or a similar function.
* `nodeName`: A string representing the name of the new node.
* `nodeId`: A unique identifier for the new node. If this parameter is not provided, the function will automatically assign an ID to the node by taking the maximum existing ID + 1.
* `size`: The size of the node, this is an optional parameter with default value 10.

The function starts by creating a new variable `newNode` which will hold the properties of the new node.

If the `nodeId` parameter is `undefined`, the function will assign an ID to the node by taking the maximum existing ID + 1. In this case a new object `newNode` is created with `id`, `name` and `size` properties.

If the `nodeId` parameter is provided, the function will check if a node with the same ID already exists in the `graph.nodes` array. If it does, the function throws an error with a message.
If not, the function creates a new object newNode with id, name and size properties.

Finally, the new node object is added to the `graph.nodes` array using the `push()` method.

This function can be used to add multiple nodes to a graph, as long as each node has a unique ID. It is important to note that the function doesn't check if the size is a number, it just assigns whatever value is passed to the size parameter to the size property of the node.

**Example:**

`const myGraph = createGraph();`

`// Add a node to the graph with the name "Node 1" and ID 1`

`addNode(myGraph, "Node 1", 1);`

`// Add a node to the graph with the name "Node 2" and ID 2`

`addNode(myGraph, "Node 2", 2);`

`// Add a node to the graph with the name "Node 3" and no specified ID`

`addNode(myGraph, "Node 3");`

# Adding a links to a graph
The `addLink()` function is used to add a new edge (or link) to an existing graph. The function takes five parameters:

* `graph`: The graph object to which the new edge will be added. This should be the object returned by the `createGraph()` function or a similar function.
* `source`: The source node for the new edge. This can be the name or id of the source node, depending on the value of the `byNodeId` parameter.
* `target`: The target node for the new edge. This can be the name or id of the target node, depending on the value of the `byNodeId` parameter.
* `weight`: The weight of the edge, this is an optional parameter with default value 1.
* `byNodeI`d: A boolean value that determines whether the `source` and `target` parameters should be interpreted as node IDs (if true) or node names (if false). This is an optional parameter with default value false.
The function starts by checking if the edge weight is less than 1, if so it will throw an error with a message.

Then it uses the `find()` method to find the source and target nodes in the `graph.nodes` array. If the `byNodeId` parameter is true, it looks for nodes with the matching `id` property; if it's false, it looks for nodes with the matching `name` property. If the `source` or `target` node is not found or the source or target node has multiple nodes with the same name, it throws an error with a message.

Once the source and target nodes have been found, the function creates a new object `newLink` with `source`, `target` and `weight` properties. The source and target properties are assigned the `sourceNode` and `targetNode `respectively. Finally, the new edge object is added to the `graph.links` array using the `push()` method.

This function can be used to add multiple edges to a graph, as long as each edge has a unique combination of source and target nodes. The function is designed to be flexible and can take both node names and node ids as the source and target parameters. It also allows the user to specify the weight of the edge.

It is important to note that the function does not check if the source and target nodes are already connected by an edge. It just adds the new edge, which could lead to multiple edges between the same source and target nodes if not handled properly.

**Example:**

`const myGraph = createGraph();`

`// Add some nodes to the graph`

`addNode(myGraph, "Node 1", 1);`

`addNode(myGraph, "Node 2", 2);`

`addNode(myGraph, "Node 3", 3);`

`// Add a link between Node 1 and Node 2 with a weight of 2`

`addLink(myGraph, 1, 2, 2, true);`

`// Add a link between Node 2 and Node 3 with a weight of 3`

`addLink(myGraph, "Node 2", "Node 3", 3);`

`// Add a link between Node 2 and Node 3 with default weight of 1`

![Nodes](https://drive.google.com/file/d/18V8FKUkOThOS3QZQjqstW7LeevL95wyp/view?usp=sharing)

`addLink(myGraph, "Node 2", "Node 3";`

# The number of nodes in a graph
The `numberOfNodes()` function is a simple utility function that takes a single parameter graph, which is the graph object for which the number of nodes is to be calculated.

The function returns the length of the `nodes` array of the given graph object. Since the `nodes` array contains all the nodes in the graph, the length of this array represents the number of nodes in the graph.

This function can be used to quickly check how many nodes are in a given graph, without having to manually count the number of nodes or iterate over the array. It can be useful when working with large graphs or when it is necessary to check the size of the graph at different stages of a program.

It is a simple and efficient way to return the number of nodes in a graph. It does not require any additional parameters and can be used in any point of the program where the number of nodes is needed.

**Example:**

`const myGraph = createGraph();`

`// Add some nodes to the graph`

`addNode(myGraph, "Node 1", 1);`

`addNode(myGraph, "Node 2", 2);`

`addNode(myGraph, "Node 3", 3);`

`// Print the number of nodes in the graph`

`console.log(numberOfNodes(myGraph)); // Output: 3`

# The number of the links in a graph
The `numberOfLinks()` function is a simple utility function that takes a single parameter `graph`, which is the graph object for which the number of edges (or links) is to be calculated.

The function returns the length of the `links` array of the given graph object. Since the `links` array contains all the edges in the graph, the length of this array represents the number of edges in the graph.

This function can be used to quickly check how many edges are in a given graph, without having to manually count the number of edges or iterate over the array. It can be useful when working with large graphs or when it is necessary to check the size of the graph at different stages of a program.

It is a simple and efficient way to return the number of links in a graph. It does not require any additional parameters and can be used in any point of the program where the number of edges is needed.

**Example:**

`const myGraph = createGraph();`

`// Add some nodes to the graph`

`addNode(myGraph, "Node 1", 1);`

`addNode(myGraph, "Node 2", 2);`

`addNode(myGraph, "Node 3", 3);`

`// Add some links to the graph`

`addLink(myGraph, "Node 1", "Node 2", 3, false);`

`addLink(myGraph, "Node 2", "Node 3", 4, false);`

`addLink(myGraph, "Node 3", "Node 1", 5, false);`

`// Print the number of links in the graph`

`console.log(numberOfLinks(myGraph)); // Output: 3`

# Creating the copy of a graph
The `copyGraph()` function is a utility function that takes a single parameter `graph`, which is the graph object to be copied.

The function creates a new object `copy` to hold the copied properties of the input graph. It then uses a nested function `copyProperties(obj, copy)` to recursively copy the properties of the graph object.

The `copyProperties()` function iterates over each property of the input object `obj` using a `for...in loop`. For each property, it checks if the property is an object. If it is, it creates a new object for the property, and recursively calls the `copyProperties()` function to copy the properties of the object. If the property is not an object, it simply copies the property.

This function creates a deep copy of the input graph object, which means that the new object is completely independent of the original object and any changes made to the new object will not affect the original object.

It is a useful function when we need to keep a copy of graph and make some changes to it without changing the original graph.

**Example:**

`let originalGraph = createGraph();`

`addNode(originalGraph, 'A', 1);`

`addNode(originalGraph, 'B', 2);`

`addLink(originalGraph, 1, 2);`

`let copiedGraph = copyGraph(originalGraph);`

`addNode(originalGraph, 'C');`

`console.log(numberOfNodes(copiedGraph)); // Output: 2`

`console.log(numberOfLinks(copiedGraph)); // Output: 1`

`console.log(numberOfNodes(originalGraph)); // Output: 3`

# Deleting a node from a graph
The `deleteNode()` function is for delete a node from a graph. The function accepts three parameters:

* `graph`: The graph object which you want to delete the node from.
* `nodeName`: The name of the node to be deleted.
* `byNodeId`: An optional parameter which defaults to `false`. When `true`, `nodeName` is interpreted as the ID of the node to be deleted. When `false`, `nodeName `is interpreted as the name of the node to be deleted.
The function first checks if the node to be deleted exists in the graph by its name or id based on the provided parameter, If not it will throw an error.
Then it will find the index of the node in the graph and then it will splice the node from the graph's node array.
Finally it will filter the links in the graph to remove any links that were connected to the deleted node.

The function does not return any value. It modifies the graph object passed as an argument by removing the specified node and its associated links.

**Example:**

`const myGraph = createGraph();`

`// Add a node to the graph with the name "Node 1" and ID 1`

`addNode(myGraph, "Node 1", 1);`

`// Add a node to the graph with the name "Node 2" and ID 2`

`addNode(myGraph, "Node 2", 2);`

`// Remove a node to the graph with the name "Node 1"

`deleteNode(myGraph, "Node 1");`

`// Remove a node to the graph with the ID 2`

`deleteNode(myGraph, 2 true);`

# Deleting a link from a graph
The `deleteLink()` function is for deleting a link from a graph. The function accepts two parameters:

* `graph`: The graph object which you want to delete the link from.
* `link`: The link object to be deleted from the graph.
The function first finds the index of the link in the graph's links array.
Then it will splice the link from the graph's links array.

The function does not return any value. It modifies the graph object passed as an argument by removing the specified link.

**Example:**

`const someLink = findLink(graph, 'A', 'B');`

`deleteLink(graph, someLink);`