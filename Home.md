## Lab 8 - Transistors and Transistor Switches
***
### By Julia Parker, Nicholas Henry, and Mollye Malone
***
## Summary
The purpose of this lab was to establish control of transistors and switches using control devices. There were five parts to this lab, each with a different circuit design according to the image below. 

![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/IMG_2804.JPG?raw=true)

In ascending order, these were the prominent features of the circuits: a switch LED, a transistor switch LED, a current control LED, a transistor motor, and a current controlled motor. This culminated to the design of an Arduino program which would allow us to control the fan attached to the fifth and final circuit and vary the speed. 

## Materials
* 270 Ohm, 1 kOhm, and 2.2 kOhm resistors
* Breadboard
* Potentiometer (1k)
* LED
* Button
* Power Generator
* Wires
* Fan motor, from Minebea
* SparkFun RedBoard
 
## Assembly Procedures
Create the following five circuits according to the diagram above. Your circuits should look similar to ours below. 

### Circuit 1 - Switch LED
![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/IMG_7975.JPG?raw=true)

### Circuit 2 - Transistor Switch LED
![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/IMG_0756.JPG?raw=true)

### Circuit 3 - Current Control Transistor LED


### Circuit 4 - Transistor Switch Motor
![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/IMG_3475.JPG?raw=true)

### Circuit 5 - Current Control Transistor Motor and Arduino Code
![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/IMG_0312.JPG?raw=true)


## Test Equipment
* Fluke Multimeter
* Computer with Arduino program

## Test Procedures
For parts 1-5, measure and record all resistor values and the voltage difference across each component in the circuit. Determine the current through several pieces when necessary.

## Test Results
### Circuit 1 - Switch LED
![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/Circuit%201.png?raw=true)

### Circuit 2 - Transistor Switch LED
![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/Circuit%202.png?raw=true)

### Circuit 3 - Current Control Transistor LED
![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/Circuit%203.png?raw=true)

### Circuit 4 - Transistor Switch Motor
![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/Circuit%204.png?raw=true)

### Circuit 5 - Current Control Transistor LED and Arduino Code
![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/Circuit%205.png?raw=true)

![](https://github.com/mkma246/BAE305-Sp19-Lab8/blob/master/lab8.png?raw=true)

## Discussion Questions
**How does the current through the button compare between circuits 1 and 2?**

The current through the button on circuit 1 was calculated to be 0.0076 A, while the current through circuit 2 was calculated to be 0.002 A, thus the current through circuit 1 was larger.

**What is the voltage drop (VCE) across the transistor (Q1) when the LED is on? How does your measured VCE compare to the ideal or the maximum listed in the datasheet?**

Our "on" measurement for the VCE (S1) was 0.001V. The maximum voltage available on the datasheet for the LED is 1.2V, while our maximum measured voltage (in the off position) was 3.47V.

**What is the voltage drop (VCE) across the transistor (Q1) when the motor is on? How does this compare to the circuit that switched the LED?**



**How much current is going through the motor? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required?**

**How does the gain and saturation voltage vary between the circuit configurations?**