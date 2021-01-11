
## Directed Weighted Graph Algorithms and Graph



### this project deals with directed weighted graph and graphics classes.


#### class Node designed to create vertices and edge of the graph
>##### *Node* has 3 main functions:
>>###### 1 add_neighbor(self, dest: int, weight: float)
>>###### 2 remove_neighbor(self, dest: int):
>>###### 3 get_neighbors(self):

##### data structure for this class is Dictionary because each vertices has a unique key and this allows us retrieve information faster.
>###### DiGraph_DS has  main functions:
>>###### 1 *getNode* receives integer, return vertice if he exist in graph.
>>###### 2 *getEdge* receives 2 integer keys , return value of edge if exist edge else return -1.
>>###### 3 *addNode* receives integer, create vertice and adds to grap.
>>###### 4 get_graph(self) -> GraphInterface:
>>###### 5 *removeNode* receives integer key of vertice, removes thats vertice and all edges associated with this vertex.
>>###### 6 *removeEdge* receives 2 integer keys, removes an edge between two vertices.
>>###### 7  e_size(self) -> int:
>>###### 8 get_all_v(self) -> dict:
>>###### 9 all_in_edges_of_node(self, id1: int) -> dict:

#### class GraphAlgo disigned to work with a graph
> ###### GraphAlgo has 8 main functions:
>> ###### 1 getGraph return all vertices of graph.
>> ###### 2 shortestPath receives source key and destanation key, return shortest path using an algorithm(https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)
>> ###### 3 save, return true if managed to create a file using data format Json
>> ###### 4 load, return true if managed to upload a file using data format Json
>> ###### 5 connected_component(self, id1: int) -> list:
>>###### 6 connected_components(self) -> List[list]:
>>###### 7 plot_graph(self) -> None: