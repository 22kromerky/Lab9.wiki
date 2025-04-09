Lab 9: Take Control: The PID Controller 
- By Kyler Kromer 
- Submitted: 4/9/25

Introduction: 
The main idea of this lab is to use a PID controller to keep the robot on wheels a certain distance from an object. A PID controller works by calculating an error between the desired value for the process (setpoint), and the measured value. After this, the error is fed into three blocks: an amplifier, an integrator, and a differentiator. The outputs are summed and applied to the process actuator. Each of these can increase or decrease the effect in the process. In our case, the process is the control of the robot. In our case, the ultrasonic sensor is the sensor, and the car motors are the actuators. In our case, we found the best values for the three constants, Kp, Ki, and Kd to be 10, 1.4, and 0.3 respectively. These values allowed for the smoothest motion of the robot to keep the specified distance from the object. 

Materials: 
SparkFun's Inventor's kit, RedBoard, ultrasonic sensor, two motors, motor driver, battery pack, and a computer to run the Arduino IDE. 

Methods: 
For this lab, we will be using the built motor that we used in previous labs (lab 6, lab 8 except for the Bluetooth option). Therefore, the robot should already be built. Below is a few pictures of the final product and how the robot should look prior to starting this lab. 

![image](https://github.com/user-attachments/assets/04c01895-a1e2-47a2-a8fb-3e91aa705354)
Figure 1: This picture shows the build of the robot that is being used in this lab. The robot should have been built in prior labs, which is why there is no tutorial on the build. 

![image](https://github.com/user-attachments/assets/912059fb-f1b3-4659-b29c-464802510c9b)
Figure 2: This picture shows the undercarriage of the robot, with the motors stuck onto the RedBoard and the battery pack. 



