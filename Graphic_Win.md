# Graphic_Win
The class is the gui of the game. 

### Constructors
Create new gui by parameters.   
`public GraphicWin(graph g,Manual_client client) `    
Init gui parameters      
`private void initGui()`    

### Methods      
Paint function  - double buffer  
`public void paint(Graphics g)`        
Paint function    
`protected void paintComponent(Graphics2D g2d)`    
Calculate the range of the screen to scale point func.     
`private Range[] range()`    
Return new point by scaling the point to the screen scales        
`public Point3D scalePoint(Point3D p)`    
The main thread of the gui    
`public void run()`    

### Getter And Setter   
`public void setGraph(graph g) ` 
`public void showResult()`    
