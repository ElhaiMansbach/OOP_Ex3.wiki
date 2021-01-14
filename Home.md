## Welcome to the OOP_Ex3 wiki!

![](https://media1.tenor.com/images/ac9cf136a3c0f857e436c32561e9b6e8/tenor.gif?itemid=16957606)

### The wiki includes five parts:
1. Home - Here you can read about the performance of this project compare to other projects.
2. NodeData - There you can read about the NodeData class and learn how to use its functions.
3. DiGraph - There you can read about the DiGraph class and learn how to use its functions.
4. GraphAlgo - There you can read about the GraphAlgo class and learn how to use its functions.
5. How To Run - There you can read how to install the libraries and run the project on your computer.



# Performance Comparison 
![](https://d2gg6r00gcsudy.cloudfront.net/img/f/charts.jpg)                      	

To examine our implementation in this project we had to test and compare our project to two other implementations:
1. Our previous project whose goal in the first part was to implement a weighted directed graph in Java[1].
2. NetworkX implementation[2].


### The functions that have been tested:
1. Shortest_path.
2. connected_component*.
3. connected_components.

*Note: NetworkX does not include the connected_component function.


### Behind the testing process:

We loaded six different graphs in JSON format from the data directory and tested those three functions multiple times
on random inputs, then we calculated the average result of each function of each implementation.
Then all the data that we collected moved automatically to the chart generator that we built(using matplotlib library[3]).
The generator makes six-bar chart tables that visualize the data.


### Results :hourglass_flowing_sand::

![image](https://user-images.githubusercontent.com/74247437/104635832-20864980-56ab-11eb-9792-1c7203eb31a0.png)

### Results Table:
| Networkx | Python | Java |
| --- | --- | --- |
Function: Shortest graph
|0.0|0.0|0.0024046|
|0.0|0.000997304916381836|0.0020393|
|0.006987333297729492|0.006011009216308594|0.0286995|
|0.0534055233001709|0.1446092128753662|0.3990609|
|0.14162373542785645|0.42589616775512695|0.5003517|
|0.3590433597564697|0.531064510345459|0.2987889|
Function: Connected component
|0.0|0.0|0.0001906|
|0.0|0.0|0.000615|
|0.0|0.003973722457885742|0.0005584|
|0.0|0.05385613441467285|0.0255793|
|0.0|0.11421012878417969|0.0330737|
|0.0|0.1765305995941162|0.0009482|
Function: Connected components
|0.0|0.0|0.0001255|
|0.0|0.0010056495666503906|0.00016747|
|0.0|0.010968923568725586|0.0255405|
|0.0009975433349609375|1.3703408241271973|0.2244528|
|0.015958070755004883|9.55138897895813|0.757112|
|0.058843374252319336|29.563491582870483|0.9485512|


### Conclusions :bookmark_tabs:	:

##### Shortest path:
* The python implementation gives a knockout in the smaller graphs(not more than 100 vertices and 800 edges)
but shows average results in the bigger graphs.
* The java implementation shows the worse results in the small graphs but improves in the bigger graphs.


##### Connected component:
* The java implementation has a little advantage over python.

##### Connected components:
* NetworkX is the most efficient implementation to find the connected components in the graph.
* In the small graphs (not more than 1,000 vertices and 8,000 edges) the python implementation is more efficient than java,
but in the bigger graphs, java is more efficient.




### Tested on :desktop_computer::

* OS: Microsoft Windows 10 pro 64 bit.
* RAM Memory: 20 GB.
* Processor: Intel(R) Core(TM) i7-85500U @ 1.8GHz, 8 cores.


### References :books: :
1. https://github.com/Lioo7/OOP_Ex2-Pokmon_game
2. https://networkx.org/
3. https://matplotlib.org/
