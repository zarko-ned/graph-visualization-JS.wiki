# About module
The index page represents the web page that generates the desired graph. This file is an HTML file that uses D3 (d3js.org) and multiple JavaScript files to create a simulation of a graph.

On [this](https://github.com/zarko-ned/graph-visualization-JS/blob/main/index.html) link you can find a simple web page with graph.

# Define graph area 
First, it is necessary to define the graph are, using the `svg` element. For example, create a area for graph with 960px width and 600px height:
`<svg width="960" height="600"></svg>`.

# Including D3.js library
D3.js library including is possible via the `script` tag: `<script src="https://d3js.org/d3.v4.min.js"></script>`.

# Including module modules of a interface
The modules of this interface including is also possible via the `script` tag. For example if you want to include `Visualization.js` module you should type: `<script src="Visualization.js"></script>`. If you want add for example and Algorithms.js module, just type below `<script src="Algorithms.js"></script>`
