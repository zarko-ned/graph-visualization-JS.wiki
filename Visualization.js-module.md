As it was already written in the text about [D3.js library](https://github.com/zarko-ned/graph-visualization-JS/wiki/About-D3.js) Data visualization is the process of transforming data into graphical or visual representations, such as charts, graphs, and maps. The goal of data visualization is to make it easy for people to understand complex data by providing a clear and concise way to view it.

# Force simulation graph
The function `forceSimulation(graph)` is used to create a force simulation of a graph using the d3.js library. The function takes in a `graph` object, which should contain two properties: `nodes` and `links`. The nodes property should be an array of objects representing the nodes in the graph, while the `links` property should be an array of objects representing the links between the nodes.

The function first creates two forces, a `forceLink` and a `forceManyBody`, using the `d3.forceLink()` and `d3.forceManyBody()` methods respectively. The `forceLink` is used to create a force that links the nodes in the graph based on their connections, while the `forceManyBody` is used to create a force that pushes or pulls the nodes based on the strength of the charge.

The function then creates a `simulation` object using the `d3.forceSimulation()` method and passing in the `graph.nodes` array. The simulation object is used to add the previously created forces to the simulation using the `.force()` method. The function also adds a center force to the simulation using the `d3.forceCenter()` method.

The simulation object has a tick event that updates the positions of the links and nodes in the graph, by updating the `x1`, `y1`, `x2`, `y2` attributes of the link and the `cx`, `cy` attributes of the node.

It also updates the position of the text associated with each node by updating the `x`, `y` attributes of the text element.

Finally, the function returns the simulation object, which can be used to start and stop the simulation and to update the properties of the forces.

**How to use:**

`const graph = createGraph();`

`const simulation = forceSimulation(graph);`

# Simulation link in a graph
The function, called `simulationLink`, takes in a graph object and two optional parameters, a CSS color and a line width. The function appends a `g` element to the SVG, with a class of "links", and then binds data from the graph's links array to the line elements. It then enters the line elements and appends them to the SVG, setting the stroke color to the CSS color passed in or, if none was passed, the default color of orange. The line width is set by either the value passed in as the `lineWidth` parameter or, if none was passed, by the value returned from calling the `getLineWidth` function. The `getLineWidth` function takes in the weight of a link and returns a value for the width based on a range of values for the weight. The line elements also have an "arrow" marker added to the end of them. The function returns the line elements.

**How to use (with examples):**

`const graph = createGraph();`

`const svg = d3.select("#mySvg");`

`//Simulate link with blue color and link width 5`

`const line = simulationLink(graph, 'blue', 5);`

`//Simulate link with default orange color and link width 10`

`const line = simulationLink(graph, 10);`