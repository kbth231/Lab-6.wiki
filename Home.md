# Laboratory Report for Lab 6 of BAE305 Spring 2024 

# Lab 6 – Moving with Purpose: Sensing and Mobility

*By: Kynady Thomas, Natalie Cupples, and Chloe Osborne*

**Submitted 3/12/2025** 

# Introduction/Summary 

The goal of Lab 6- Moving with a Purpose is to learn how to understand and slightly change code given to you to reach a result. There are two parts to this Lab, one part focusing on using the Ultrasonic Sensor, then part 2 is advancing using your motors with the Ultrasonic Sensor. Part 1 was creating the circuit with the Ultrasonic Sensor, and using the code the Arduino IDE website provided. Then, we measured how accurate the readings are from the sensor to our real life readings with a ruler. Part 2 was creating a different circuit with the motors and code provided on Arduino IDE website, with this code given we had to adjust it to run our motors differently. The second part of Part 2 was connecting the motors and the Ultrasonic Sensor, making the motor turn off when it reached a specific distance. We learned the basics of coding and being able to start with declarations, then the setup, then the loop you want. Understanding this order and establishing our declarations as a string or integer was a big part of this lab. The outcome(s) are presented in the code we provide in this report in the Results section, showing how we learned to change inputs and outputs to control our motors by entering speed, as well as using the ultrasonic sensor to control the motor functions of starting and stopping.  

# Materials/Testing Equipment 

* A Computer running Arduino IDE 

* SparkFun Inventor’s kit 

   • RedBoard 

   • Ultrasonic sensor 

   • Two motors 

   • Motor Driver 

![image](https://github.com/user-attachments/assets/b30a420f-abac-472e-b3e3-1d0926fb9ebc)

> Figure 1; Arduino IDE software on computer

![image](https://github.com/user-attachments/assets/63e056bf-2ae1-460f-bbff-4db061ddb43e)

> Figure 2; SparkFun Inventor’s kit 

# Assembly/Test Procedures

## Part 1- Ultrasonic Sensor with distance measuring
1. Build the circuit shown in Figure 3.
![image](https://github.com/user-attachments/assets/d808ecb6-031a-46a7-acd9-7ab9f470b70f)

> Figure 3; Circuit built for using Ultrasonic Sensor
2. Connect the RedBoard to the computer and open the Arduino IDE software. 
3. The following algorithm was used to read the distance from the sensor and send the value over serial communications:

`const int trigPin = 6;`
`const int echoPin = 7;`

`float duration, distance;`

`void setup() {`
  `pinMode(trigPin, OUTPUT);`
  `pinMode(echoPin, INPUT);`
  `Serial.begin(9600);`
`}`

`void loop() {`
  `digitalWrite(trigPin, LOW);`
  `delayMicroseconds(2);`
  `digitalWrite(trigPin, HIGH);`
  `delayMicroseconds(10);`
  `digitalWrite(trigPin, LOW);`

  `duration = pulseIn(echoPin, HIGH);`
  `distance = (duration*.0343)/2;`
  `Serial.print("Distance: ");`
  `Serial.println(distance);`
  `delay(100);`
`}`

4. Use a ruler to test the algorithm.
## Part 2- Controlling Motor Speed
1. Build the circuit shown in Figure 4. The ultrasonic sensor connections should be moved to pins 6 and 7 on the RedBoard. 

![image](https://github.com/user-attachments/assets/83c4f57d-120d-4ef5-b02a-fdf2929041f1)

> Figure 4; Circuit built for changing motor speed
2. Write a program to control the movement of both motors. The code found at https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot was modified to the following:

`//the right motor will be controlled by the motor A pins on the motor driver`
`const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor`
`const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor`
`const int PWMA = 11;            //speed control pin on the motor driver for the right motor`

`//the left motor will be controlled by the motor B pins on the motor driver`
`const int PWMB = 10;           //speed control pin on the motor driver for the left motor`
`const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor`
`const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor`

`int switchPin = 7;             //switch to turn the robot on and off`

`//int speed = 30;`

`//int motorPin = 9;`

`//const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch`
  
  
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches`

`const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree`
                                //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate
`String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)`
`String Strspeed;               //the speed to travel at in each direction`
`int Intspeed;`


`/********************************************************************************/`

`void setup()`
`{`
  `pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped`

  `//set the motor control pins as outputs`
  `pinMode(AIN1, OUTPUT);`
  `pinMode(AIN2, OUTPUT);`
  `pinMode(PWMA, OUTPUT);`

  `pinMode(BIN1, OUTPUT);`
  `pinMode(BIN2, OUTPUT);`
  `pinMode(PWMB, OUTPUT);`

  `Serial.begin(9600);           //begin serial communication with the computer`

  `//prompt the user to enter a command`
  `Serial.println("Enter a direction followed by a speed of 100, 200, or 255.");`
  `Serial.println("f = forward, b = backward, r = turn right, l = turn left");`
  `Serial.println("Example command: f 100");`
`}`

`/********************************************************************************/`
`void loop()`
`{`
  `//analogWrite(motorPin, speed);`
  `if (digitalRead(7) == LOW)`
  `{                                                     //if the switch is in the ON position`
    `if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard`
    `{`
      `botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space`
      `Strspeed = Serial.readStringUntil(' ');            // changed to speed ADDED`
                              `//read the characters in the command until you reach the second space`

       


      //print the command that was just received in the serial monitor
       Serial.print(botDirection);
       Serial.print(" ");
       (Strspeed.toInt());
       Intspeed = Strspeed.toInt();



      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(Intspeed);                                //drive the right wheel forward
        leftMotor(Intspeed);  
        delay (10000);
        rightMotor(0);                                  //turn the right motor off
       leftMotor(0);                                //drive the left wheel forward
                                      //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-Intspeed);                               //drive the right wheel forward
        leftMotor(-Intspeed); 
        delay (10000); `
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                               //drive the left wheel forward
                   //drive the motors long enough travel the entered distance
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-Intspeed);                               //drive the right wheel forward
        leftMotor(255);    
        delay (10000);
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                              //drive the left wheel forward
                   //drive the motors long enough turn the entered distance
                                //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-Intspeed); 
        delay (10000);
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                //drive the left wheel forward
                  //drive the motors long enough turn the entered distance`
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
    }
  `}`
  `else`
  `{`
    `rightMotor(0);                                  //turn the right motor off`
    `leftMotor(0);                                   //turn the left motor off`
  `}`

  
`}`

`/********************************************************************************/`
`void rightMotor(int motorSpeed)                       //function for driving the right motor`
`{`
  `if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)`
  `{`
    `digitalWrite(AIN1, HIGH);                         //set pin 1 to high`
    `digitalWrite(AIN2, LOW);                          //set pin 2 to low`
  `}`
  `else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)`
  `{`
    `digitalWrite(AIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(AIN2, HIGH);                         //set pin 2 to high`
  `}`
  `else                                                //if the motor should stop`
  `{`
    `digitalWrite(AIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(AIN2, LOW);                          //set pin 2 to low`
  `}`
  `analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed`
`}`

`/********************************************************************************/`
`void leftMotor(int motorSpeed)                        //function for driving the left motor`
`{`
  `if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)`
  `{`
    `digitalWrite(BIN1, HIGH);                         //set pin 1 to high`
    `digitalWrite(BIN2, LOW);                          //set pin 2 to low`
  `}`
  `else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)`
  `{`
    `digitalWrite(BIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(BIN2, HIGH);                         //set pin 2 to high`
  `}`
  `else                                                //if the motor should stop`
  `{`
    `digitalWrite(BIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(BIN2, LOW);                          //set pin 2 to low`
  `}`
  `analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed`
`}`

3. Insert commands via serial port to move both motors at three different speeds (slow, medium, and fast).
4. Upload the program to the Arduino IDE to test the program. The motors should move as if the robot were turning right, turning left, and going backward at any speed. 
## Part 2.2- Using Ultrasonic Sensor distance measuring to manipulate Motor Speed

![image](https://github.com/user-attachments/assets/484afd45-512a-4d0f-b561-1e201217e56c)

> Figure 5; Circuit built for Ultrasonic Sensor and Motors working together

5. The code was modified to make the motors stop when the measured distance was less than 10 cm. The following code was added to the program from Part 2 step 2:
`const int trigPin = 6;`
`const int echoPin = 7;`

`float duration, distance;`
was added prior to the setup section

 ` pinMode(trigPin, OUTPUT);`
  `pinMode(echoPin, INPUT);`
  `Serial.begin(9600);`

 was added immediately after void setup

`digitalWrite(trigPin, LOW);`
  `delayMicroseconds(2);`
  `digitalWrite(trigPin, HIGH);`
  `delayMicroseconds(10);`
  `digitalWrite(trigPin, LOW);`
  `delayMicroseconds(20);`
  
  `duration = pulseIn(echoPin, HIGH);`
  `delay(10);`
  `distance = (duration*.0343)/2;`
  `Serial.print("Distance: ");`
  `Serial.println(distance);`

  `//analogWrite(motorPin, speed);`
 `if (distance > 10)`
  `{                                                     //if the switch is in the ON position`
    `if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard`
    `{`
      `botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space`
      `Strspeed = Serial.readStringUntil(' ');            // changed to speed ADDED`
                              `//read the characters in the command until you reach the second space`

was added to the loop

# Results 
### Part 1- Ultrasonic Sensor with distance measuring
* The sensor read 29.17 cm at 30 cm away.
* The sensor read 28.78 cm at 29 cm away.
* The sensor read 3.98 cm at 4 cm away.

### Part 2- Controlling Motor Speed
* The right and left motors moved in opposite directions, which was first noticed when testing f 60.

These results show that the Ultrasonic Sensor was not exactly right on its measurements, but got more accurate as we got closer to the Sensor. This is common when working with devices, because nothing is ever perfectly going to measure something, and different measuring devices. Also, the code that we had to change was a learning curve, but aided in our learning of how to declare and reference an integer versus a string. The motors were able to meet all of the requirements of the lab, but the motors spun opposite ways.

# Discussion 

### Part 1 Discussion Questions:

What is the resolution of this sensing system? 

We found that the resolution of the sensing system is 1/100 of a cm. This means that the sensor can read values up to two decimal places (e.g. 5.68 cm).

Try to move your obstacle by a millimeter and determine qualitatively how precise it is. 

After playing around with different materials and various distances, we determined that the ultrasonic sensor is very precise. When we placed an object at 30 cm, it read 29.17 cm, giving an error value of only 2.8%. We got similar results when placing the object at 29 cm (0.7% error) and 4 cm (0.5% error). 

### Part 2 Discussion Questions:

What is the minimum speed number for the motors to move forward?

The minimum speed for the motors to move forward is around 30 on the PWM scale. 

# Conclusion 

In summary, all parts of the lab were completed and recorded. In Part 1, we learned how to connect an ultrasonic sensor to a RedBoard and write a code to operate it. We ultimately determined that the resolution of the sensor is 1/100 cm and that the system is very precise. For Part 2 of the lab, we connected two different motors to the RedBoard (while keeping the ultrasonic sensor on), and wrote a code that can change the speed of both elements. We determined that that the minimum speed the motors could rotate is about 30 and the maximum is 255. In addition to the electrical components, ultrasonic sensor, and motor controlling we learned and troubleshooted the code to be able to rearrange and change many inputs components in the loop. Overall, we learned how to control various components from the SparkFun Inventors' Kit and how to edit and manipulate code to operate them. 
