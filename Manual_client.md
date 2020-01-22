# Manual_client
This class represents a client.

<h3>About the automatic algorithm</h3>
The algorithm iterate all over the robots. For each robot, it calculates the "time" that the robot have to spend to get this fruit, by this formula: DISTANCE = TIME * SPEED. After this, the "special" value for each fruit calculates by this way: <br>   

****(CONSTANT /time) *(time_percent) + (score_percent * fruit.value)****
<br>  <br>
 Usually, the time_percent = 0.8, and score_percent =0.2, the reason is to increase the speed of the robot. 
<br><br>


### Constructors
Create new client, by given parameters.      
`public Manual_client(int game_id, boolean authomatic)`    

### Methods      
Init from json file robot list,fruit list, gui and more...   
`public void init() `    
Read from json the number of the robots    
`private int getNumOfRobots(String s) throws JSONException`
set to each fruit, the edge.    
` private void findFruitSource(List<Fruit> fruits)`
Update the list of the fruit, by reading the json     
`public List<Fruit> update_fruits()`    
Update the score of the fruit by edge    
`private void update_score_by_edge()`    
Init Dgraph from json    
`public void initGraph(String s) throws JSONException `    
Init robot from json    
`public void initRobot(String s) throws JSONException`    
Calculate the distance between 2 point    
`private double distance(Point3D p1, Point3D p2) `    
Set source to robot by algorithm     
`private void setSrcToRobot(Robot r)`    
Set destination to each robot by algorithm    
`private void setDestToAllRobots()`    
Update robot list by json    
`public void update_robot_list()`    
Main thread of the client    
`public void run() `     
Calculate the time between path to robot   
`private double calcTime(List<node_data> path, double speed)`    


### Getter And Setter   
`public void setGraphicWin(GraphicWin w)  `    
`public double get_timer()`   
`public double get_score()`   
`public Logger_KML getKML()`   


