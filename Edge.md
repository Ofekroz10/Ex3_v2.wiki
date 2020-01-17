# Edge
The class Edge implements edge_data and Serializable interfaces.

### Constructors
Create edge by given parameters     
`public Edge(int src,int dest,double weight)`      
Create new edge: src=-1,dest=-1, weight= infinity.   
`public Edge()`   
### Methods   
deep copy of edge.      
`public Edge copy()`    
return true if o.src and o.dest are equals to this.src and this.dest        
`public boolean equals(Object o)`        

### Getter And Setter   
`public int getSrc()   `   
`public int getDest()  `  
`public double getWeight()  `   
`public void setInfo(String s)    `   
`public int getTag()`       
`public void setTag(int t)`   
