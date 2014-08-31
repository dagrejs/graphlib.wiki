This page provides a small example of how to use graphlib.

```js
var Digraph = require("graphlib").Digraph;

// Create a new empty graph
var g = new Digraph();

// Add node "a" to the graph with no label
g.setNode("a");

// This returns true
g.hasNode("a");

// Add node "b" to the graph with a String label
g.setNode("b", "b's value");

// Prints `b's value`
console.log(g.getNode("b"));

// Add node "c" to the graph with an Object label
g.setNode("c", { k: 123 });

// Prints `[ 'a', 'b', 'c' ]`
console.log(g.nodeIds());

// Add a directed edge from "a" to "b", but assign no label
g.setEdge("a", "b");

// Add a directed edge from "c" to "d" with an Object label.
// Since "d" did not exist prior to this call it is automatically
// created with an undefined label.
g.setEdge("c", "d", { k: 456 });

// Prints `[ { v: 'a', w: 'b' },
//           { v: 'c', w: 'd', label: { k: 456 } } ]`.
console.log(g.edges());

// Which edges leave node "a"? This prints `[ { v: 'a', w: 'b' } ]`
console.log(g.outEdges("a"));

// Which edges enter and leave node "d"? This prints
// `[ { v: 'c', w: 'd', label: { k: 456 } } ]`
console.log(g.nodeEdges("d"));
```