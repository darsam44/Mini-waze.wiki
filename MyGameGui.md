This class represents the gui graph that we initalize , every MyGameGui have :
* public  graph graph; - graph object
* public Hashtable<Point3D, Fruit> fruits; - hashtable for the fruits
* public Hashtable<Integer, Robot> robots; - hashtable for the robots
* public LinkedList<Point3D> points = new LinkedList<Point3D>(); - linked list of points
* public double X_min = Integer.MAX_VALUE; - the x min value in the frame
* public double X_max = Integer.MIN_VALUE; - the x max value in the frame
* public double Y_min = Integer.MAX_VALUE; - the y min value in the frame
* public double Y_max = Integer.MIN_VALUE; - the y max value in the frame

### The main function in MyGameGui are: 
* Playautomatic()- This function is playing the automatic game by open a object of  Automatic (this class include all the algoritms for automatic game) and set her this (my game gui).All the algorithm that we used is detailed in the Automatic section.
* setXY(double x , double y)- This function get the point that the user clicked on it the frame from the StdDraw lib that we made (g_StdDraw ).
* PlayManual()- This function is playing the manual game by open a object of Manual (this class include all the algoritms for manual  game) and set her this (my game gui).All the algorithms that we used is detailed in the Manual section.