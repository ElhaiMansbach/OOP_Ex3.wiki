This class represents a directional weighted graph[1].<br/>
It supports over 10^6 vertices, with an average degree of 10.<br/>
The nodes and the edges are implemented in a data structure – Dictionary.<br/>

![alt text](https://upload.wikimedia.org/wikipedia/commons/thumb/0/03/Directed_acyclic_graph_2.svg/1024px-Directed_acyclic_graph_2.svg.png)

## Class objects:

| Object | Description |
| --- | --- |
| nodes | Represents all the node that contains in the graph |
| Neighbors_in | Represents a list that contains all the nodes that get out from a given node |
| Neighbors_out | Represents a list that contains all the nodes that get into a given node |
| count_edges | Represents the number of edges in the graph |
| mc | Represents the number of changes made in the graph |

## Class functions:

| function | Description |
| --- | --- |
| v_size | Returns the number of vertices in this graph |
| e_size | Returns the number of edges in this graph |
| get_all_v | Returns a dictionary of all the nodes in the graph |
| all_in_edges_of_node | Returns a dictionary of all the nodes connected to the given node_id |
| all_out_edges_of_node | Returns a dictionary of all the nodes connected from the given node_id |
| get_mc | Returns the number of changes made in the graph |
| add_edge | Adds an edge to the graph |
| add_node | Adds a node to the graph |
| get_node | Gets a node's key and returns the NodeData |
| remove_node | Removes a node from the graph |
| remove_edge | Removes an edge from the graph |

## Source:
 * https://en.wikipedia.org/wiki/Directed_graph