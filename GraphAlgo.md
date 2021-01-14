The GraphAlgoInterface interface is implemented in GraphAlgo class.<br/>
The Graph_Algo object contains a graph to activate the algorithms:**<br/>

| Object | Description |
| --- | --- |
| init | Init the graph on which this set of algorithms operates |
| get_graph | Return the directed graph on which the algorithm works |
| load_from_json |Loads a graph from a JSON file |
| save_to_json |Saves the graph in JSON format to a file |
| shortest_path |Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm |
| connected_component |Finds the Strongly Connected Component(SCC) that node id1 is a part of |
| connected_components |Finds all the Strongly Connected Component(SCC) in the graph |
| plot_graph | Plots the graph |
| clear | Clears the graph and initializes all the nodes in the graph to their default values |
| dijkstra | Returns the distance and the path between src and dest |
| is_numeric | The method gets a string and checks if it contains a number |
| bfs | Returns a set of src binding components |

## plot_graph illustration:
 ![](https://i.ibb.co/q19SNw3/G1.png)

## About the algorithms:
 
### Dijkstra
Dijkstra's[1] algorithm is an algorithm for finding the shortest paths between nodes in a graph.
For a given source node in the graph, the algorithm finds the shortest path between that node and every other.

![](https://thumbs.gfycat.com/DopeyArtisticFinnishspitz-size_restricted.gif)


### BFS
The Breadth-first search (BFS)[2] is an algorithm for traversing or searching tree or graph data structures.
It starts at the given node in the graph and explores all of the neighbor nodes at the present depth prior
to move on to the nodes at the next depth level.

![](https://i1.wp.com/algorithms.tutorialhorizon.com/files/2015/05/Graph-BFS.gif)


 ## Sources:
1. https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm
2. https://en.wikipedia.org/wiki/Breadth-first_search