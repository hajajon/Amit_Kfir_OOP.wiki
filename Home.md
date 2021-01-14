Welcome to the Amit_Kfir_OOP wiki!
in this project we will implement a class that represnt a directed graph, and another that perform some algorith, on it.
this project is written in python and make compare results with the same Java project.

# info about the algorithm's

## CSS
we implement the algorith of Korasaju for finding the strongly connected component in the graph.
it gets the graph as input and return a list of lists.
moreover, there is two ways to call this function. the first called by `connected_component(node_id)` that get an id and returns the strongly connected component of this node_id. the second one is called by `connected_components` that returns the all of the graph strongly connectd components.

## Shortest path

this method, with the help of dijksra's algorithm, we find the shortest path between two giben node.
we call this method with `shortest_path(src_node, dest_node)` and it will return a tuple of the weigh of the path and the list of node on path. 


# visual comparison 

the main task is to compare between three different approaches for implementing the method above.
in here we will show the graph that represent the comparison between the three different approach.

![SCC scores](https://i.ibb.co/ftzsmgm/SCC.jpg)

![shortest_path scores](https://i.ibb.co/Y0pd4YV/SP.jpg)

Note: i only give only one time table for SCC because connect_component(node_id) is calling to connect_components so they share the time table.

# info about the computer
processor: i7 
RAM: 16 GB
Memory: 512 GB
