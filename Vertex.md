# Vertex
The class Vertex implements node_data and Serializable interfaces.

### Constructors
Create new vertex with given parameters.   
`public Vertex(int key,Point3D location) `    
create new vertex, the key of the vertex is affected by the static counter, the location is random point.   
`public Vertex()`
### Methods      
deep copy of vertex   
`public Vertex copy()`    
return true if the key of o equals to this key.     
`public boolean equals(Object o)  `      
to string function
`public String toString()`   

### Getter And Setter   
`public void setTag(int t)  ` 
`public int getTag()`   
`public void setInfo(String s)`   
`public String getInfo()`   
`public void setWeight(double w)`   
`public double getWeight()`   
`public void setLocation(Point3D p)`   
`public Point3D getLocation()`    
`public int getKey()`   
