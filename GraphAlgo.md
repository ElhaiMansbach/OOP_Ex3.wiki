### The GraphAlgoInterface interface is implemented in GraphAlgo class.<br/>
**The Graph_Algo object contains a graph to activate the algorithms:**<br/>
| Object | Description |
| --- | --- |
| init| Init the graph on which this set of algorithms operates on|
| get_graph| Return the directed graph on which the algorithm works on |
| load_from_json|Loads a graph from a json file |
| save_to_json|Saves the graph in JSON format to a file |
| shortest_path|Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm |
| connected_component|Finds the Strongly Connected Component(SCC) that node id1 is a part of |
| connected_components|Finds all the Strongly Connected Component(SCC) in the graph |
| plot_graph| Plots the graph|
| clear| Clears the graph  and initializes all the nodes in the graph to their default values|
| dijkstra| Returns the distance and the path between src and dest|
| is_numeric| The method gets a string and checks if its contains a number|
| bfs| Returns a set of src binding components|

