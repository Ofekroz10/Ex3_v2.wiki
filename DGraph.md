# DGraph
The class DGraph implements graph and Serializable interfaces.

### Constructors
Create empty DGraph.   
`public DGraph()`   
Create empty DGraph contains verNum vertices.   
`public DGraph(int verNum)`   
### Methods   
return the vertex by key, if not exist return null.      
`node_data getNode(int key)`    
return the edge by source vertex and destination vertex, if not exist return null.      
`public edge_data getEdge(int src, int dest)`     
add n to the collection of the vertices of the graph.       
`public void addNode(node_data n)`      
connect source vertex and destination vertex, the weight of the edge is w. If src or dest do not exist throw ArithmeticException.      
`public void connect(int src, int dest, double w)`    
return a collection of all the vertices.      
` public Collection<node_data> getV()   `    
return a collection of a vertex neighbors        
`public Collection<edge_data> getE(int node_id)`     
remove vertex from the graph and all the edges that belong to this vertex   
`public  node_data removeNode(int key)`    
remove specific edge    
`public edge_data removeEdge(int src, int dest)   `   

### Getter And Setter   
`public int nodeSize()   `   
`public int edgeSize()  `  
`public int getMC()  `   
`public String toString()    `
