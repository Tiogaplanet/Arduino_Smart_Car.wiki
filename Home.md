Welcome to the Arduino_Smart_Car wiki!

Here you will find the documentation for using the library to make programming your Smart Car quick and easy.  But first we'll need to make some minor hardware changes to the car to get this library working.  So follow the guide below and then check out the API.

Table of contents
1. [Requirements](#requirements)
2. [Hardware Changes](#hardware-changes)
3. [Functions](#functions)
4. [Examples](#examples)

## Requirements

### Hardware
In addition to the (VKmaker Smart Car)[https://www.amazon.com/gp/product/B01CXVA6IO/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1] kit you will also need an LM393 speed sensor.

## Software
The [Arduino IDE](https://www.arduino.cc/en/Main/Software).

## Hardware Changes
If you follow the instructions provided with the kit will get you a robot that spins both motors at full speed.  For robots operating on tile or hardwood this will result in the robot failing to gain traction on one or both wheels.  The sketch included with the robot is documented and with some trial and error you can modify it to use Pulse Width Modulation (PWM) allowing better control of the speed of the motors.  Strangely, the schematics provided in the kit don't support sending PWM to the LN298. If you are familiar with Arduino it shouldn't be too difficult to re-wire the connections between the Arduino and the LN298 to enable PWM however you would still be left with a robot that spins each motor at slightly different speeds thereby preventing the robot from moving in a straight line.  The following is a description of the modifications necessary to use PWM and match the speeds of the two motors for straight line tracking.

## Functions

## Examples
