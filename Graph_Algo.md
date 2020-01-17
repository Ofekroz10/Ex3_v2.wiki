# Graph_Algo
The class Graph_Algo implements graph_algo and Serializable interfaces.

### Constructors
default constructor      
`public Graph_Algo()`        

### Methods   
init the collection in the graph algo class using graph g.      
`public void init(graph g)`    
init the graph_algo instance from file (.graph format).     
`public void init(String file_name)`        
save the graph in .graph format          
`public void save(String file_name)`         
return true if the graph is strongly connected         
`public boolean isConnected()`       
return the distance between src and dest. if there is no path between src to dest, return int.MAXVALUE         
` public double shortestPathDist(int src, int dest)    `    
return the shortestPath between src to dest, using Dijkstra's algorithm implements with priority queue.          
`public List<node_data> shortestPath(int src, int dest)`     
update the weight of the vertex using for Dijkstra's algorithm    
`private void hakala(node_data v,PriorityQueue<node_data> q) `    
computes a relatively short path which visit each node in the targets List.   
Note: this is NOT the classical traveling salesman problem,    
as you can visit a node more than once, and there is no need to return to source node -     
just a simple path going over all nodes in the list.        
`public List<node_data> TSP(List<Integer> targets)   `      
deep copy of graph    
`public graph copy() `    
return true if the graph is strongly connected from src vertex   
`private boolean isConnectedFrom(int src)`   
return the graph   
`public graph getGraph() `   
update the graph_algo's collections.   
`private void initCollections()`   
