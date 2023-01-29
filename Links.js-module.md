# About module
This module contains all the necessary functions related to one links in the graph.

# Finding a link
The function `findLink` finds a link in a graph between a source and target node, given the graph and the source/target node's identifier.

The function takes four parameters:

* `graph`: a graph object, containing nodes and links
* `source`: a source node identifier, either node id or node name
* `target`: a target node identifier, either node id or node name
* `byNodeId`: a boolean indicating whether to search for the node by id (default is false, searching by node name)

The function first finds the source and target nodes in the graph's nodes array, based on either the node id or name, depending on the value of `byNodeId`.

If either the source or target node is not found, an error will be thrown indicating the node does not exist.

The function then returns the link in the graph's links array that has both source and target properties equal to the source and target nodes respectively.

**Example:**

`addNode(graph, 'Node A', 0);`

`addNode(graph, 'Node B', 1);`

`addNode(graph, 'Node C', 3);`

`addLink(graph, 'Node A', 'Node B');`

`addLink(graph, 1, 3, true);`

`console.log(findLink(graph, 0, 1, true)); //Output: Object with source node 'Node A' and ID 0, target node 'Node B' with ID 1 and link weight`

`console.log(findLink(graph, 'A', 'C')); //Output: Object with source node 'Node A' and ID 0, target node 'Node C' with ID 2 and link weight`