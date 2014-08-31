By default, graphlib functions and objects are exposed under the `graphlib` namespace.

The API is divided into the following elements:

* Graphs
* Algorithms

## Graphs

Graphlib comes packaged with four graph types:

* `graphlib.Digraph` - a [simple](https://en.wikipedia.org/wiki/Graph_(mathematics)#Simple_graph) [directed graph](https://en.wikipedia.org/wiki/Directed_graph) that allows for self-loops.
* `graphlib.Graph` - a [simple](https://en.wikipedia.org/wiki/Graph_(mathematics)#Simple_graph) [undirected graph](https://en.wikipedia.org/wiki/Graph_(mathematics)#Undirected_graph) that allows for self-loops.
* `graphlib.CDigraph` - a [simple](https://en.wikipedia.org/wiki/Graph_(mathematics)#Simple_graph) [directed graph](https://en.wikipedia.org/wiki/Directed_graph) that can contain subgraphs.
* `graphlib.CGraph` - a [simple](https://en.wikipedia.org/wiki/Graph_(mathematics)#Simple_graph) [undirected graph](https://en.wikipedia.org/wiki/Graph_(mathematics)#Undirected_graph) that can contain subgraphs.

Much of the graphlib API is the same for all of these graphs. This portion of the API is described in [Common Graph API](#common-graph-api). Functions specific to compound graphs can be found in [Compound Graph API](#compound-graph-api). The API for a specific graph type can be found by following the links in the list above.

### Common Graph API

### Compound Graph API

## Algorithms