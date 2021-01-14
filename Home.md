## Welcome to the OOP_Ex3 wiki!

### The wiki includes five parts:
1. Home - Here you can read about the performance of this project compare to other projects.
2. NodeData - There you can read about the NodeData class and learn how to use its functions.
3. DiGraph - There you can read about the DiGraph class and learn how to use its functions.
4. GraphAlgo - There you can read about the GraphAlgo class and learn how to use its functions.
5. How To Run - There you can read how to install the libraries and run the project on your own PC.



# Performance Comparison 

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
The generator makes six bar chart tables that visualize the data.


### Results:

![image](https://user-images.githubusercontent.com/74247437/104609911-38020a00-568c-11eb-80e4-2b5dccd5e187.png)



### Conclusions:


### Tested on:

* OS: Microsoft Windows 10 pro 64 bit.
* RAM Memory: 20 GB.
* Processor: Intel(R) Core(TM) i7-85500U @ 1.8GHz, 8 cores.




### References:
1. https://github.com/Lioo7/OOP_Ex2-Pokmon_game
2. https://networkx.org/
3. https://matplotlib.org/