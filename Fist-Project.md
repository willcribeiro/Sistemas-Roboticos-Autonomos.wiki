##  **Resume** 

The objective of this project is to simulate a mobile robot with differential drive and develop a kinematic control system that allows it to execute movements specified in obstacle-free space using Matlab.

##  **Introduction**

The V-REP (Virtual Robot Experimentation Platform) is a platform whose functionality is to simulate robots in integrated environments, being able to program their controllers in C / C ++, Python, Java, Lua, MATLAB, etc, therefore being very versatile in their use and ideal for multiple applications. V-REP is used for the rapid development of algorithms, simulation of factory automation, rapid prototyping and verification, education related to robotics, remote monitoring, etc. This report will present the development of a kinematic control system to simulate robots with a differential drive.

## **Communication with Matlab**  

To communicate with Matlab is very simple, you must add a small command in the robot script in Vrep:
```Lua
  if (sim_call_type==sim_clidscriptcall_initialization) then
    simExtRemoteApiStart(19999)
```
 and also in the Matlab code:
```Matlab
    vrep=remApi('remoteApi'); % using the prototype file (remoteApiProto.m)
    vrep.simxFinish(-1); % just in case, close all opened connections
    clientID=vrep.simxStart('127.0.0.1',19999,true,true,5000,5);

    if (clientID>-1)
       disp('Connected to remote API server');
```

Also, you should access the V-Rep programming -> remoteApiBindings folder and you will find all the languages ​​that V-Rep supports through its API. As we are using Matlab, we will enter your folder and copy its files to our workbook, where the V-Rep simulation is.

And lastly, we will need another file, which is within remoteApiBindings, which we have accessed before, only this time we will not choose Matlab, we will go to lib -> lib to choose the type of your system, whether it is 32 or 64 bits and we will copy the file inside the folder, name of "remoteApi.so" and we will also add the main folder of our project. That done, all the configuration of the communication between v-rep and Matlab is finished.

In this [repository](https://github.com/willcribeiro/Sistemas-Roboticos-Autonomos/tree/master/V-rep/Primeira%20SImula%C3%A7ao) will have a simple test simulation. The robot, with the aid of ultrasound, will move on a map with an obstacle.

<a href="https://ibb.co/HhfqQgQ"><img src="https://i.ibb.co/rdRHJyJ/tabuleiro.jpg" alt="tabuleiro" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'></a><br />

## **Path-based on third-degree interpolator polynomial**

The configuration variables x and y are given as a function of a lambda parameter.

<a><img src="https://i.ibb.co/1qCP7F8/Captura-de-tela-de-2020-02-11-14-59-09.png" alt="Captura-de-tela-de-2020-02-11-14-59-09" border="0"></a>

The coefficients are parameters to be determined by the algorithm, although, depending on the restrictions, a_1 and a_2 receive previously defined values, while a_0 will always be q_i, regardless of the constraint.

The algorithm faithfully follows the mathematical procedure, including the conditions of restrictions. It receives two vectors of 3 positions (x, y, and theta) and a step. The first vector concerns the initial x coordinate, initial y, and initial orientation. The second vector concerns the final x coordinate, final y, and final orientation.

The step concerns the lambda variation, that is, how many points the algorithm will interpolate. A high pitch will result in a more straightforward path, while a short pitch will result in a smoother path.

<a><img src="https://i.ibb.co/CvT0L2z/Captura-de-tela-de-2020-02-11-15-04-41.png" alt="Captura-de-tela-de-2020-02-11-15-04-41" border="0"></a>

The graph above was generated using the following parameters: q_i = [-2, -2, 0]; q_f = [2, 2, 45]; step = 0.01. From it, we can verify the intensity of the smoothing in the trajectory from small steps, as there are no sudden variations in the displayed curve. In ad
edition to demonstrating how our path will be displayed on the map.

To use this data to display a path in Vrep, we create a matrix [x y z], where x and y are the values we previously calculated with x (lambda) and y (lambda). For Z, we complete the matrix with a fixed value, so that the path is displayed at a small height greater than the floor level. Using a MatLab function, we save this matrix in a .csv file and import it into MatLab, in the Import .csv file option. After loading the data, the following route will be displayed on our map.

<a><img src="https://i.ibb.co/wJTn7f2/Modelo-Vrep.jpg" alt="Modelo-Vrep" border="0"></a>

The trajectory that is shown in the figure above, is the result of the interpolator polynomial, which I generated through the MatLab, so we can visualize the smoothed trajectory that the robot should execute from the starting point to the end, which was defined in the code. With this path visible in the world, we can check if our robot is in fact, following this path to its final point.

<a><img src="https://i.ibb.co/9hPJZ48/Anota-o-2020-03-30-195054.png" alt="Anota-o-2020-03-30-195054" border="0"></a>

[Here](https://github.com/willcribeiro/Sistemas-Roboticos-Autonomos/blob/master/V-rep/Projeto%201/poli_cubic.m) we have the code that was implemented for this function


## **Path Follower**

The objective of this method is to give a predefined path, with starting and ending points and their respective orientations, converging the robot from the starting position to the final position of the trajectory, without taking into account the temporal restrictions. Only restrictions on the allowable speed range are specified. This path will be generated using route smoothing functions, such as the cubic interpolator.

In this way, we apply Samson's control law about the Serret-Frenet framework, so that we can design a control such that the robot with known differential drive and dynamics follows the desired path without tracking error.

The Serret-Frenet referential relationship is simplified as:

<a><img src="https://i.ibb.co/fp9rqDR/Captura-de-tela-de-2020-02-11-15-19-10.png" alt="Captura-de-tela-de-2020-02-11-15-19-10" border="0"></a>

The control law expresses the errors of following the path as follows, using equation (1) and then

<a><img src="https://i.ibb.co/x3VLTcG/Captura-de-tela-de-2020-02-11-15-20-43.png" alt="Captura-de-tela-de-2020-02-11-15-20-43" border="0"></a>

So, to obtain the angular speed of the robot, using equation (3) we will have to:

<a><img src="https://i.ibb.co/4SYxQQd/Captura-de-tela-de-2020-02-11-15-22-34.png" alt="Captura-de-tela-de-2020-02-11-15-22-34" border="0"></a>

And "u" being our Samson controller as

<a><img src="https://i.ibb.co/28Sz2tb/Captura-de-tela-de-2020-02-11-15-24-04.png" alt="Captura-de-tela-de-2020-02-11-15-24-04" border="0"></a>

Also, the speed parameter 'V' is given as constant. So we just set an arbitrary speed that meets the robot's restrictions. With that, we get all of our parameters that determine our control law
   
  
  In our code, to perform this control, it was necessary to use the interpolating function of the third degree, where it will give us the Lambdas that we will need to find the derivatives of X and Y.
  
  After passing our start and end point to the interpolator polynomial, we collected the X and Y position of the robot at that moment, as well as its orientation. With these data, we use a function called distance2curve, which returns the shortest distance between the robot and the curve.
  
  When generating the interpolator polynomial, we were able to obtain the vector of "a" and "b", coefficients of the polynomial, with them we can find the first and second derivatives X and Y. With them, we can calculate the radius of curvature and curvature the way. Also, calculate the robot's Theta in the Serret-Frenet framework.
  
  Using Samson's controller, we define a constant speed and through the gains and angles we can calculate our controller U, which will be;

<a><img src="https://i.ibb.co/km2yGmh/Captura-de-tela-de-2020-02-11-15-35-14.png" alt="Captura-de-tela-de-2020-02-11-15-35-14" border="0"></a>

And with this controller, we calculate how much is the angular speed of the robot, which will be:

<a><img src="https://i.ibb.co/RDggWnF/Captura-de-tela-de-2020-02-11-15-36-57.png" alt="Captura-de-tela-de-2020-02-11-15-36-57" border="0"></a>

having the angular speed of the robot, we can separate that angular speed for each wheel of the robot, thus ensuring the movement of the same. [Here](https://github.com/willcribeiro/Sistemas-Roboticos-Autonomos/blob/master/V-rep/Projeto%201/Seguidor_de_Caminho.m) we have the code for the Path follower. 

## **Variable reference position controller**

In this controller, the control problem consists in reaching the final position (x *, y *), no matter what direction they point is reached. In this way, theta is chosen as a variable, and the position variable reference is defined (x_r*, y_r*).

<a><img src="https://i.ibb.co/Rh6sLYz/Anota-o-2020-03-30-195054.png" alt="Anota-o-2020-03-30-195054" border="0"></a> 

The errors of delta theta orientation and delta displacement L are obtained by:

<a><img src="https://i.ibb.co/n8sPbYX/Anota-o-2020-03-30-195054.png" alt="Anota-o-2020-03-30-195054" border="0"></a><br />
<a><img src="https://i.ibb.co/f8ZZvbY/Anota-o-2020-03-30-195054.png" alt="Anota-o-2020-03-30-195054" border="0"></a>

Delta L being the module of the position variables Delta x, Delta y, and theta * = atan (Delta x / Delta y).

In this way, the desired final position is informed to the position controller. The first step is to compare, in the variable reference calculation block, this desired position with the current feedback position, thus generating Delta theta and Delta L for the decoupled controller. This, in turn, generates the necessary torque on the robot's wheels.

<a><img src="https://i.ibb.co/L6SB3tr/Anota-o-2020-03-30-195054.png" alt="Anota-o-2020-03-30-195054" border="0"></a>

When passing to Matlab code, the formulas described above were implemented step by step, with a slight peculiarity in the implementation of Delta x and Delta y, the final positions x, y will be constant, defined a priori by the programmer, while the current positions of the robot and its orientation angle will be acquired in real-time through the V-Rep. At the end of the code, a proportional controller will be added for the linear speed 'v', with again 'kl', defined a priori, which multiplies Delta L, and for the angular speed 'w', with gain 'k_theta', also defined previously, by multiplying Delta theta.

Then these controllers will be replaced in the formula for the angular speeds of the robot's right (wd) and left (we) wheel:

    wd = (v/rd) + (B/(2*rd))*w 
    we = (v/re) - (B/(2*re))*w 

The proportional controller was not so good for the control of our robot, therefore, an Integral Proportional controller will also be implemented, which will decrease the error of the regime of our robot.

<a><img src="https://i.ibb.co/bNhnZcp/Anota-o-2020-03-30-195054.png" alt="Anota-o-2020-03-30-195054" border="0"></a>