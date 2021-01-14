This class represents the data of a node(vertex) in a directed weighted graph.

## Class objects:

| Object | Description |
| --- | --- |
| key | The unique id of the node |
| weight | The weight of the node, use for the Dijkstra algorithm to contain the value of the distance till that node |
| pos | The position(coordinate) of the node |
| tag | Used for the Dijkstra algorithm to mark a node that has been visited |
| info | Used for the Dijkstra algorithm to contain the path till that node |


## Class functions:

| function | Description |
| --- | --- |
| get_key | Returns the node's key |
| get_pos | Returns the node's position |
| set_pos | Sets the node's position |
| get_weight | Returns the node's weight |
| get_tag | Returns the node's tag |
| set_tag | Sets the node's tag |
| get_info | Returns the node's info |
| set_info | Sets the node's info |
