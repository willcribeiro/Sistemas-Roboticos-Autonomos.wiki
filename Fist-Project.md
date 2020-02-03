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

## **IN DEV**