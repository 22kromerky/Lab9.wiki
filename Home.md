## Lab 9: Take Control: The PID Controller 

- By Noah Gallegos, Kyler Kromer 
- Submitted: 4/9/25

## Introduction

The main idea of this lab is to use a PID controller to keep the robot on wheels a certain distance from an object. A PID controller works by calculating an error between the desired value for the process (setpoint), and the measured value. After this, the error is fed into three blocks: an amplifier, an integrator, and a differentiator. The outputs are summed and applied to the process actuator. Each of these can increase or decrease the effect in the process. In our case, the process is the control of the robot. In our case, the ultrasonic sensor is the sensor, and the car motors are the actuators. In our case, we found the best values for the three constants, Kp, Ki, and Kd to be 10, 1.4, and 0.3 respectively. These values allowed for the smoothest motion of the robot to keep the specified distance from the object. 

## Materials

SparkFun's Inventor's kit, RedBoard, ultrasonic sensor, two motors, motor driver, battery pack, a computer to run the Arduino IDE, and an object to test the distance.  

## Methods

For this lab, we will be using the built motor that we used in previous labs (lab 6, lab 8 except for the Bluetooth option). Therefore, the robot should already be built. Below is a few pictures of the final product and how the robot should look prior to starting this lab. 

![image](https://github.com/user-attachments/assets/04c01895-a1e2-47a2-a8fb-3e91aa705354)
Figure 1: This picture shows the build of the robot that is being used in this lab. The robot should have been built in prior labs, which is why there is no tutorial on the build. 

![image](https://github.com/user-attachments/assets/912059fb-f1b3-4659-b29c-464802510c9b)
Figure 2: This picture shows the undercarriage of the robot, with the motors stuck onto the RedBoard.


# Part 1 - PID Use

This section will involve making changes to the Arduino Sketch used back in lab 6 to implement the PID controller, the Arduino Sketch from lab 6 will be located at the bottom of the report below the conclusion, to allow for easy copying since the code is copied straight from the previous lab. 

1. The first step is to install a new library on Arduino IDE. To do this, open the library manager on Arduino IDE by going to Tools and then Manage Libraries and search for "PID_v2". Install the latest library that is by Brett Beauregard. 

Citation for Library: Beauregard, B. (n.d.). PID_v2: A library for implementing PID control on Arduino. Retrieved April 9, 2025. from https://github.com/br3ttb/Arduino-PID-Library. 

2. After the library has been installed, open your Arduino Sketch from lab 6 and modify it following the next steps. 

    a. At the top of the sketch, include the library by writing the following line 
       of code:

             #include <PID_v2.h> 

    b. Define the setpoint, measurement, output, Ki, Kp, Kd, and check variables as 
       type double. You may also set values to these variables, for setpoint set it 
       to 10. The following code line is how to define these, and is done below the 
       inclusion of the library: 

             double setpoint = 10; 

    c. Before the setup function, create the PID instance. Note: The first three have '&' before them because they are pointers. The following 
       line of code will show you how to create this instance, using the variables you 
       declared in the step above:

             PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT); 
        

    d. The next step is to initialize the PID in the setup function. This sets up 
       the initial conditions for the control loop and sets the integral term to 
       zero and also ensures a smooth transition from manual to automatic control. 
       The next two lines of code will show you how to do this:

             myPID.SetTunings(Kp, Ki, Kd);
             myPID.SetMode(AUTOMATIC); 

    e. Next step is to run the PID after the distance value is gathered. This code 
       will be run in the loop function, since it needs to be checked during each 
       iteration to keep the robot the desired distance from the object. This line will 
       compute the output of the PID according to the values that were set and write the
       output to its pointer: 

             myPID.Compute(); 
        

    f. After this, you must write the setpoint, measurement, and output values to 
       the serial port. This will allow you to verify the operation and make sure 
       the code is working correctly. This line was placed in the loop, so the 
       value being printed is changing when the loop runs each time. The following 
       line of code shows how to write a value to the serial port: 

             Serial.print(setpoint); 

    g. Make sure the code is working correctly, by making sure the serial port 
       vales make sense for the setpoint, measurement, and output values. 

# Part 2 - Keep Your Distance

This section will involve using the PID controller to control the robot's movements, moving it forward or back based on the desired distance setpoint from an object. 

3. The first step of part two is to lower the range of the output value from 0 to 255 to the minimum speed needed to run the motors to 255. The library that you installed in Part 1 returns an output value from 0 to 255, but the motor will not move the robot if the speed value is 0. Therefore, you must test different speeds to find the minimum speed that will cause the robot to move. Then, you will use a map function to change the range from 0 to 255 to your desired range. The following shows code needed for the map function where newminValue is the minimum speed to run the robot, newmaxValue is the new fastest speed you want the motor to run at, and check is the variable output of the motor speed: 

             check = map(variable, 0, 255, newminValue, newmaxValue); 

4. The next step is to write the function to indicate the robot to move forward or backward based on the desired distance input. You can do this by using an if-else statement to run the robot forward if the distance is greater than the setpoint, and back if the distance is less than the setpoint. 

5. The last step is to modify the Kp, Ki, and Kd values that you set. You want to set the values so that the robot moves in a smooth motion and does not violently jerk back and forth when it goes from forward to reverse based on the reading. For testing, you can use a laptop back to test the distance reading. You want the robot to come to a smooth stop and then go in the opposite direction to reach the desired distance value. After you believe you have found values that allow for a smooth transition, show the instructor. 


## Test Results

This lab did not accrue any numerical data, but overall, our code was successful in running the robot forward or backward based on keeping the robot a desired distance from an object. Below will be code snippets of the added code to the original Arduino Sketch from previous labs. We also will provide a picture of the serial monitor readings during the running of the code. 


![image](https://github.com/user-attachments/assets/1fdcc68c-4f5d-42b3-a896-8b27a80edea1)
Figure 3: Shows the output of the serial monitor of the measured distance, setpoint, measurement, and output values. 

![IMG_2958](https://github.com/user-attachments/assets/12ffa298-ceb8-4977-800b-b5f8d5142077)
Figure 4: Shows the robot being tested a distance away from the object we chose of the back of a computer as the "wall". 

![image](https://github.com/user-attachments/assets/45912da2-ca5a-48cc-8d11-dc0ce47083a7)
Figure 5: Shows the line of code added that pulls in the library that was installed and uses that library. 

![image](https://github.com/user-attachments/assets/6f5868aa-3cc2-4a3c-a6d6-9fcbb80495da)
Figure 6: Shows the lines of code added that initialize the different variables of type double that are used in the PID controller, along with the desired distance and a map value that changes the speed range. 

![image](https://github.com/user-attachments/assets/e74259e4-9735-4074-a700-c01cece42c57)
Figure 7: Shows the code that creates the PID instance and names it myPID. This will later be used to do things such as set the mode to automatic, set the tunings, and compute. 

![image](https://github.com/user-attachments/assets/5ea73921-353c-4783-8b0b-f8eee99ce880)
Figure 8: Shows the code added to initialize the PID, which sets the parameters and allows the PID controller algorithm to automatically control the output. 

![image](https://github.com/user-attachments/assets/4bd9791a-7d87-4313-8c30-64c03a579e41)
Figure 9: These two lines of code run the PID and then sets the variable check to a scaled down number from the output value of 0-255 to a new check value from 60-255. The reason for 60 is that is the lowest value that runs the wheels. 

![image](https://github.com/user-attachments/assets/91a3b18f-71b7-4d3e-8b9f-81713bf64ab0)
Figure 10: These lines of code say that if the distance value read is less than the setpoint value, then run the robot backwards at the speed of the output mapped to check, and if distance is not less than the setpoint value, then run the robot forward at the speed of the output mapped to check. Also the 3 serial print lines print out the variables, setpoint, measurement, and output. 


## Discussion

There are no proposed questions that need answered, but there are some issues we ran into when doing this lab. First off, it took us a long time to find the correct values for Kp, Ki, and Kd and even after we settled on the values we did, our robot was still not transitioning as smooth as we wanted to. The reasoning behind this we believe, is because we had to borrow motors from Dr. Jarro, therefore, the motors are old and have different strengths. We noticed when testing the minimum value needed to move the wheels that the two were different for each motor, which would cause a problem when the smooth transition tried to be found. From our results, we can learn that finding the perfect value for the PID controller constants is extremely hard, and also many problems arise when using two motors two run two wheels, such as the issue we ran into of different powered motors due to old motors. 

## Conclusion

The main thing learned in this lab is how a PID controller works and how the PID controller can be used in our lives, such as with a robot that is on wheels to keep the robot a desired distance away from an object. This lab allowed us to work with a PID controller and use it in an Arduino IDE sketch. We were able to experiment with different Kp, Ki, and Kd values in order to see how smooth the transition of the robot was from the forward direction to reverse direction and vice versa. The main goal of the lab was to integrate a PID controller into the code used to run the robot, and use that PID controller to keep the robot a desired distance away from an object, by moving either in the forward or backward direction. The values we found that worked best were 10 for Kp, 1.4 for Ki, and 0.3 for Kd. 

Overall, this lab did a good job of introducing us to PID controllers, and allowed us to see in a simple example of how the different constants affect the output which in our case was the robot moving forward or backward. It also helped us understand the loop that is involved in a PID controller. 















Code From lab 6: 

![image](https://github.com/user-attachments/assets/48097507-c46f-4fee-9460-4008a7afd312)
![image](https://github.com/user-attachments/assets/b8729245-8446-4ddf-bb47-dafe9faf73de)
![image](https://github.com/user-attachments/assets/5787cfd0-527f-45c1-8e96-1fcf44425e99)
![image](https://github.com/user-attachments/assets/f8b45fee-0e00-4bc8-9213-4444a3882b90)
![image](https://github.com/user-attachments/assets/a07ad990-ae5a-4102-a64e-e09be4aab015)
![image](https://github.com/user-attachments/assets/2f50a785-cc23-4eda-8792-80cbfa4a0f77)

Figures 11-16: These figures show the code used from lab 6 as source code that was added onto in this lab. Since this code was written by our group we do not need to cite any author. 




