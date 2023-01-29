# About module
This module contains all the necessary functions related to one links in the graph.

# Finding a link
The function `findLink `finds a link in a graph between a source and target node, given the graph and the source/target node's identifier.

The function takes four parameters:

* `graph`: a graph object, containing nodes and links
* `source`: a source node identifier, either node id or node name
* `target`: a target node identifier, either node id or node name
* `byNodeId`: a boolean indicating whether to search for the node by id (default is false, searching by node name)

The function first finds the source and target nodes in the graph's nodes array, based on either the node id or name, depending on the value of `byNodeId`.

If either the source or target node is not found, an error will be thrown indicating the node does not exist.

The function then returns the link in the graph's links array that has both source and target properties equal to the source and target nodes respectively.