By default, graphlib functions and objects are exposed under the `graphlib` namespace.

The API is divided into the following elements:

* [Graphs](#graphs)
* [Algorithms](#algorithms)

## Graphs

Graphlib comes packaged with four graph types:

* `graphlib.Digraph` - a [simple](https://en.wikipedia.org/wiki/Graph_(mathematics)#Simple_graph) [directed graph](https://en.wikipedia.org/wiki/Directed_graph) that allows for self-loops.
* `graphlib.Graph` - a [simple](https://en.wikipedia.org/wiki/Graph_(mathematics)#Simple_graph) [undirected graph](https://en.wikipedia.org/wiki/Graph_(mathematics)#Undirected_graph) that allows for self-loops.
* `graphlib.CDigraph` - a [simple](https://en.wikipedia.org/wiki/Graph_(mathematics)#Simple_graph) [directed graph](https://en.wikipedia.org/wiki/Directed_graph) that can contain subgraphs.
* `graphlib.CGraph` - a [simple](https://en.wikipedia.org/wiki/Graph_(mathematics)#Simple_graph) [undirected graph](https://en.wikipedia.org/wiki/Graph_(mathematics)#Undirected_graph) that can contain subgraphs.

Much of the graphlib API is the same for all of these graphs. This portion of the API is described in [Common Graph API](#common-graph-api). Functions specific to compound graphs can be found in [Compound Graph API](#compound-graph-api). The API for a specific graph type can be found by following the links in the list above.

### Common Graph API

#### Graph Functions

<a name="getGraph" href="#getGraph">#</a> graph.**getGraph**()

<a name="setGraph" href="#setGraph">#</a> graph.**setGraph**(*label*)

<a name="updateGraph" href="#updateGraph">#</a> graph.**updateGraph**(*fn*)

<a name="isDirected" href="#isDirected">#</a> graph.**isDirected**()

<a name="nodeCount" href="#nodeCount">#</a> graph.**nodeCount**()

<a name="nodeIds" href="#nodeIds">#</a> graph.**nodeIds**()

<a name="nodes" href="#nodes">#</a> graph.**nodes**()

<a name="sources" href="#sources">#</a> graph.**sources**()

<a name="sinks" href="#sinks">#</a> graph.**sinks**()

<a name="edgeCount" href="#edgeCount">#</a> graph.**edgeCount**()

<a name="edges" href="#edges">#</a> graph.**edges**()

<a name="copy" href="#copy">#</a> graph.**copy**()

<a name="filterNodes" href="#filterNodes">#</a> graph.**filterNodes**(*predicate*)

#### Node Functions

<a name="hasNode" href="#hasNode">#</a> graph.**hasNode**(*v*)

<a name="getNode" href="#getNode">#</a> graph.**getNode**(*v*)

<a name="setNode" href="#setNode">#</a> graph.**setNode**(*v*, *[label]*)

<a name="updateNode" href="#updateNode">#</a> graph.**updateNode**(*v*, *fn*)

<a name="removeNode" href="#removeNode">#</a> graph.**removeNode**(*v*)

<a name="predecessors" href="#predecessors">#</a> graph.**predecessors**(*v*)

<a name="successors" href="#successors">#</a> graph.**successors**(*v*)

<a name="neighbors" href="#neighbors">#</a> graph.**neighbors**(*v*)

<a name="inEdges" href="#inEdges">#</a> graph.**inEdges**(*v*)

<a name="outEdges" href="#outEdges">#</a> graph.**outEdges**(*v*)

<a name="nodeEdges" href="#nodeEdges">#</a> graph.**nodeEdges**(*v*)

#### Edge Functions

<a name="hasEdge" href="#hasEdge">#</a> graph.**hasEdge**(*v*, *w*)

<a name="getEdge" href="#getEdge">#</a> graph.**getEdge**(*v*, *w*)

<a name="setEdge" href="#setEdge">#</a> graph.**setEdge**(*v*, *w*, *[label]*)

<a name="updateEdge" href="#updateEdge">#</a> graph.**updateEdge**(*v*, *w*, *fn*)

<a name="removeEdge" href="#removeEdge">#</a> graph.**removeEdge**(*v*, *w*)

### Compound Graph API

#### Graph Functions

<a name="getNestingTree" href="#getNestingTree">#</a> graph.**getNestingTree**()

#### Node Functions

<a name="getParent" href="#getParent">#</a> graph.**getParent**(*v*)

<a name="getChildren" href="#getChildren">#</a> graph.**getChildren**(*v*)

<a name="setParent" href="#setParent">#</a> graph.**setParent**(*v*, *parent*)

## Algorithms

<a name="alg-components" href="#alg-components">#</a> alg.**components**(*graph*)

<a name="alg-dfs" href="#alg-dfs">#</a> alg.**dfs**(*graph*, *vs*, *order*, *fn*, *successors*)

<a name="alg-dijkstra-all" href="#alg-dijkstra-all">#</a> alg.**dijkstraAll**(*graph*, *weightFn*, *edgeFn*)

<a name="alg-dijkstra-all" href="#alg-dijkstra-all">#</a> alg.**dijkstraAll**(*graph*, *weightFn*, *edgeFn*)

<a name="alg-find-cycles" href="#alg-find-cycles">#</a> alg.**findCycles**(*graph*)

<a name="alg-floyd-warshall" href="#alg-floyd-warshall">#</a> alg.**floydWarshall**(*graph*, *weightFn*, *edgeFn*)

<a name="alg-greedy-fas" href="#alg-greedy-fas">#</a> alg.**greedyFAS**(*graph*, *weightFn*)

<a name="alg-is-acyclic" href="#alg-is-acyclic">#</a> alg.**isAcyclic**(*graph*)

<a name="alg-postorder" href="#alg-postorder">#</a> alg.**postorder**(*graph*, *vs*, *fn*, *successorsFn*)

<a name="alg-preorder" href="#alg-preorder">#</a> alg.**preorder**(*graph*, *vs*, *fn*, *successorsFn*)

<a name="alg-prim" href="#alg-prim">#</a> alg.**prim**(*graph*, *weightFn*)

<a name="alg-tarjan" href="#alg-tarjan">#</a> alg.**tarjan**(*graph*)

<a name="alg-topsort" href="#alg-topsort">#</a> alg.**topsort**(*graph*)