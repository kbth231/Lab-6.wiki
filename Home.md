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
2. Write a program to control the movement of both motors. The code found at https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot was modified by adding: 

## Part 2.2- Using Ultrasonic Sensor distance measuring to manipulate Motor Speed

![image](https://github.com/user-attachments/assets/484afd45-512a-4d0f-b561-1e201217e56c)

> Picture 5; Circuit built for Ultrasonic Sensor and Motors working together



 
# Results 

### Part 1- Ultrasonic Sensor with distance measuring

### Part 2- Controlling Motor Speed

### Part 2.2- Using Ultrasonic Sensor distance measuring to manipulate Motor Speed


### Overall  Results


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

In summary, all parts of the lab were completed and recorded. In Part 1, we learned how to connect an ultrasonic sensor to a RedBoard and write a code to operate it. We ultimately determined that the resolution of the sensor is 1/100 cm and that the system is very precise. For Part 2 of the lab, we connected two different motors to the RedBoard (while keeping the ultrasonic sensor on), and wrote a code that can change the speed of both elements. We determined that that the minimum speed the motors could rotate is about 30 and the maximum is 255. Overall, we learned how to control various components from the SparkFun Inventors' Kit and how to write code to operate them.
