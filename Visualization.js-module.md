# About module
As it was already written in the text about [D3.js library](https://github.com/zarko-ned/graph-visualization-JS/wiki/About-D3.js) Data visualization is the process of transforming data into graphical or visual representations, such as charts, graphs, and maps. The goal of data visualization is to make it easy for people to understand complex data by providing a clear and concise way to view it.
This module actually visualizes the graph, and all its components. Graph, node and link visualization is separated for better manipulation.

# Force simulation graph
The function `forceSimulation()` is used to create a force simulation of a graph using the d3.js library. The function takes in a `graph` object and `linkLength`. Graph contains two properties: `nodes` and `links`. The nodes property should be an array of objects representing the nodes in the graph, while the `links` property should be an array of objects representing the links between the nodes. Integer value `linkLength` defines the length of the links, but default value is 50.

The function first creates two forces, a `forceLink` and a `forceManyBody`, using the `d3.forceLink()` and `d3.forceManyBody()` methods respectively. The `forceLink` is used to create a force that links the nodes in the graph based on their connections, while the `forceManyBody` is used to create a force that pushes or pulls the nodes based on the strength of the charge.

The function then creates a `simulation` object using the `d3.forceSimulation()` method and passing in the `graph.nodes` array. The simulation object is used to add the previously created forces to the simulation using the `.force()` method. The function also adds a center force to the simulation using the `d3.forceCenter()` method.

The simulation object has a tick event that updates the positions of the links and nodes in the graph, by updating the `x1`, `y1`, `x2`, `y2` attributes of the link and the `cx`, `cy` attributes of the node.

It also updates the position of the text associated with each node by updating the `x`, `y` attributes of the text element.

Also, this function gives all nodes a default color as a node property.

Finally, the function returns the simulation object, which can be used to start and stop the simulation and to update the properties of the forces.

**How to use:**

`const graph = createGraph();`

`const simulation = forceSimulation(graph);`

`// Simulate a graph where length of link is 150px`

`const simulation = forceSimulation(graph, 150);`

# Simulation a link in a graph
The function, called `simulationLink`, takes in a graph object and two optional parameters, a CSS color and a line width. The function appends a `g` element to the SVG, with a class of "links", and then binds data from the graph's links array to the line elements. It then enters the line elements and appends them to the SVG, setting the stroke color to the CSS color passed in or, if none was passed, the default color of orange. The line width is set by either the value passed in as the `lineWidth` parameter or, if none was passed, by the value returned from calling the `getLineWidth` function. The `getLineWidth` function takes in the weight of a link and returns a value for the width based on a range of values for the weight. The line elements also have an "arrow" marker added to the end of them. The function returns the line elements.

**How to use (with examples):**

`const graph = createGraph();`

`const svg = d3.select("#mySvg");`

`// Simulate a links with blue color and link width 5`

`const link = simulationLink(graph, 'blue', 5);`

![Link 1](https://i.ibb.co/j3Y2pH6/image.png)

`// Simulate a links with default orange color and link width 10`

`const link = simulationLink(graph, 'orange', 10);`

![Links 2](https://i.ibb.co/B6grV3v/image.png)

# Simulation a node in a graph

The `simulationNode` function is used to create and append circle elements to an SVG element, representing the nodes of a graph. It takes in two arguments:

* `graph`: an object containing the data for the graph, including the nodes and links.
* `cssColor` (optional): a string representing the color of the circles in CSS format (default is 'red').
The function starts by creating a new group element in the SVG and binding the data of the graph's nodes to it. It then appends a circle element for each node in the data, with the radius of the circle determined by the size of the node. The color of the circles is set to the cssColor provided or to the default value of red.

The function also calls the d3 drag behavior, which allows the user to drag the nodes around in the SVG. The behavior is applied to the circle element, and three drag events are defined: "start", "drag", and "end". These events can be used to perform actions when the user starts dragging a node, while dragging a node, or after dragging a node.

The function returns the node group element, which can be used to further manipulate or style the nodes in the graph.

**How to use (with examples):**

`const graph = createGraph();`

`const svg = d3.select("#mySvg");`

`// Simulate a nodes with a blue color`

`const node = simulationNode(graph, 'blue');`

![Nodes 1](https://i.ibb.co/8s76w5Y/image.png)

`// Simulate a nodes with default red color`

`const node = simulationNode(graph);`

![Nodes 2](https://i.ibb.co/4mpTzpj/image.png)

# Show nodes names

The function `showNodeName(graph)` also simulates nodes, but instead of circles, nodes are represented by given names.  Either `showNodeName(graph)`  or `simulationNode(graph)` function is used, **not both**. The function takes in the graph data and appends group elements to the SVG. Then, it selects all existing node elements, binds the data and creates new elements for each node in the data.

The function then calls the D3 drag behavior on these new elements, with three event listeners: "start", "drag" and "end". The start listener sets the target alpha for the simulation and restarts it, as well as sets the fixed x and y positions for the node. The drag listener updates the fixed x and y positions of the node as it is being dragged. And the end listener sets the target alpha back to 0 and sets the fixed x and y positions to null.

It also appends a circle element and a text element to the group elements. The text element displays the name of the node and the circle element is used to show the node.

The drag functions `dragstarted(d)`, `dragged(d)`, and `dragended(d)` are called by the drag behavior and are used to update the position of the node as it is being dragged.

**How to use (with examples):**

`const node = showNodeName(graph);`

![Node name](https://i.ibb.co/QYPXnzC/image.png)

# Change the size to all nodes in a graph
The function `changeNodesSize(graph, size)` is used to update the size of all nodes in a given graph. The function takes in two arguments, the first being the 'graph' object, which contains the nodes whose size needs to be updated. The second argument is 'size', which is a number that represents the new size of the nodes. The function iterates over **all the nodes** in the graph and updates their size to the value of the 'size' argument. This function can be useful for visualizing the graph with different node sizes based on certain criteria.

**Example:**

![Nodes 2](https://i.ibb.co/4mpTzpj/image.png)

`// This will change all the node size on the graph to 40`

`changeNodesSize(graph, 20);`

![Changes nodes size](https://i.ibb.co/3YS26hx/image.png)

#  Change the size of a specific node in a graph
This function, `changeNodeSize`, is used to change the size of a specific node in a graph. The function takes in four arguments:

* `graph`: The graph object that contains the nodes.
* `nodeName`: The name or ID of the node whose size needs to be changed.
* `size`: The new size for the node.
* `byNodeId`: (optional) A boolean flag that indicates whether the `nodeName` argument is the name of the node or its ID. If set to true, the function will search for the node by ID, otherwise it will search by name.

The function first checks whether it should search for the node by ID or by name based on the value of the `byNodeId` argument. If the node is found, the function updates the size property of the node with the new size. If the node is not found, the function throws an error indicating the node was not found.

**Example**

`// This will change the size of the node with name "Node 2" to 20`

`changeNodeSize(graph, "Node 2", 20)`

# Change the color of a specific node in a graph
The function `changeNodeColor()` takes in four parameters:

* `graph`: an object that represents the graph data
* `nodeNameOrId`: a string that represents the name or ID of the node that needs to have its color changed
* `cssColor`: a string that represents the new color in CSS format (e.g. "red", "#ff0000", "rgb(255, 0, 0)")
* `byNodeId`: a boolean value that indicates whether the nodeNameOrId parameter represents the node's ID (`true`) or name (`false`). Default value is false.
The function starts by searching the `graph.nodes` array for a node that matches the `nodeNameOrId` parameter, based on whether `byNodeId` is `true `or `false`. If a matching node is not found, the function throws an error.

Next, it selects the appropriate SVG element(s) that correspond to the node, and sets the "fill" attribute to the new color specified by the `cssColor `parameter. Finally, it updates the node's `color `property to the new color.

**How to use (with examples)**

`//Change the color of a node with the name "Node A" in the graph object to red`

`changeNodeColor(graph, 'Node A', 'red');`

`//Change the color of a node with the ID 9 in the graph object to blue`

`changeNodeColor(graph, 9, 'blue');`

# Change the color of a specific node in a graph for a time
The function `changeNodeColorTime `takes in five parameters:


* `graph`: an object that represents the graph data
* `nodeNameOrId`: a string that represents the name or ID of the node that needs to have its color changed
* `cssColor`: a string that represents the new color in CSS format (e.g. "red", "#ff0000", "rgb(255, 0, 0)")
* `miliseconds`: an integer that represents the time in miliseconds that the node should remain the new color before reverting back to its original color
* `byNodeId`: a boolean value that indicates whether the `nodeNameOrId` parameter represents the node's ID (`true`) or name (`false`). Default value is `false`.
The function starts by searching the `graph.nodes` array for a node that matches the `nodeNameOrId` parameter, based on whether `byNodeId` is `true` or `false`. If a matching node is not found, the function throws an error.

Next, it records the original color of the node using `svg.selectAll(".nodes").selectAll("circle").filter(d => d[byNodeId ? 'id' : 'name'] == nodeNameOrId).attr("fill")`. Then it selects the appropriate SVG element(s) that correspond to the node, and sets the "fill" attribute to the new color specified by the `cssColor `parameter.

Then, it schedules a new function using `setTimeout `to change the color back to the original color after `miliseconds `has passed.

**Example:**

`changeNodeColorTime(graph, "Node A", "red",3000);`

![Changing node color](https://s3.gifyu.com/images/ezgif-4-ed160bd05d.gif)

# Converting undirected graph to directed
The `directedGraph` function is used to create a directed graph (a graph in which edges have a direction) in an SVG (Scalable Vector Graphics) element. The function takes in one parameter, `svg`, which is the SVG element in which the graph will be rendered.

The function starts by appending a 'defs' element to the SVG element. A 'defs' element is used to define reusable elements that can be used later in the SVG.

Then, it appends a 'marker' element to the 'defs' element. This 'marker' element is used to create the arrowhead that will be used to indicate the direction of the edges in the graph.

The 'marker' element is given several attributes to set its appearance and behavior. These include:

* `id`: a unique identifier for the marker, used to reference it later
* `markerWidth `and markerHeight: the width and height of the marker
* `refX `and `refY`: the coordinates of the point on the marker that will be aligned with the endpoint of the edge
* `orient`: the orientation of the marker
* `markerUnits`: the units used to specify the marker's width and height
Finally, a 'path' element is appended to the marker. This 'path' element defines the shape of the arrowhead using the 'd' attribute. The 'fill' attribute is used to set the color of the arrowhead.

**How to use (with examples)**

`//First define SVG element`

`<svg width="960" height="600"></svg>`

`svg = d3.select("svg");`

`directedGraph(svg);`

![Directed graph 1](https://i.ibb.co/y68Q80C/image.png)

![Directed graph 2](https://i.ibb.co/cFhc05g/image.png)

# Get data about node by clicking it

The `clickedNode` function is a simple function that is intended to be used as an event handler for click events on nodes in a graph.
It takes one parameter, data, which is an object that holds the data of the node that was clicked.

It uses the `alert()` function to display a message box containing the name and ID of the clicked node.

![Clicked node](https://i.ibb.co/MBNvkbz/image.png)

# ❗ ATTENTION ❗
It is recommended to use all functions from this module at the end, and after calling functions: `forceSimulation`, `simulationLink` and `simulationNode`!