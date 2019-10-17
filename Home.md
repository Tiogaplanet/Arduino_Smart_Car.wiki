Welcome to the Arduino_Smart_Car wiki!

Here you will find the documentation for using the library to make programming your Smart Car quick and easy.  But first we'll need to make some minor hardware changes to the car to get this library working.  So follow the guide below and then check out the API.

Table of contents
1. [Requirements](#requirements)
2. [Hardware Changes](#hardware-changes)
3. [Functions](#functions)
4. [Examples](#examples)

## Requirements

### Hardware
In addition to the [VKmaker Smart Car](https://www.amazon.com/gp/product/B01CXVA6IO/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1) kit you will also need an LM393 speed sensor.

## Software
The [Arduino IDE](https://www.arduino.cc/en/Main/Software).

## Hardware Changes
If you follow the instructions provided with the kit will get you a robot that spins both motors at full speed.  For robots operating on tile or hardwood this will result in the robot failing to gain traction on one or both wheels.  If your floors are smooth enough the caster will be a problem too as it won't experience enough rolling friction to track correctly behind the robot.  If the caster doesn't track well behind the robot no amount of tinkering with the drive wheels will keep the robot from veering left or right.  However, we can tackle the problem of the motors spinning at full speed using PWM and we can tackle the motors operating at slightly different speeds using the speed sensors.  

### Pulse Width Modulation
The sketch included with the robot is documented and with some trial and error you can modify it to use PWM allowing better control of the speed of the motors.  Strangely, the schematics provided in the kit don't show you how to send PWM to the motor controller. If you are familiar with Arduino it shouldn't be too difficult to re-wire the connections between the Arduino and the motor controller to enable PWM.

Let's address the wiring schematics provided with the kit and get PWM working correctly.  The instructions recommend connecting the motor controller using the analog connection block of the Sensor Shield v5.0 and they don't provide any instruction on how to connect the PWM-enable lines.  Besides neglecting PWM, the instructions lead us to use the analog pins which are better kept available for actual analog sensors later.  There are plenty of available digital pins available on the Sensor Shield.  Remove the jumpers on ENA and ENB of the motor controller to enable PWM.  Now, let's wire things up like this:

| Sensor Shield | Motor controller |
|--------|------------------|
| 5 | ENA    |
| 6 | IN1    |
| 7 | IN2    |
| 8 | IN3    |
| 9 | IN4    |
| 11 | ENB    |

### Servo
The instructions use pin 11 for the servo but we've used pin 11 for the motor controller.  Let's wire up the servo like this:

| Sensor Shield | Servo |
|---------------|-------|
| V | Red |
| G | Brown |
| 12 | Orange |

##Ultrasonic Sensor
The instructions use pins 8 and 9 for the ultrasonic module but we've used them for the motor controller too.  Let's wire the ultrasonic sensor like this:

| Sensor Shield | Ultrasonic sensor |
|---------------|-------------------|
| V | VCC |
| G | GND |
| 10 | Echo |
| 4 | Trigger |

### Speed Sensors
Next, let's address the issue of matching speeds for the two motors.  Remove the motor controller from the chassis.  It is too close to the cutout for the speed sensor on the right side and the front left brass standoff on the motor controller will interfere with the speed sensor.  Once the standoff is removed from the motor controller you can reinstall the motor controller using the two remaining standoffs and the third that is acting as a support.

The speed sensors can be secured in place with hot glue.  If you chose to screw them in place you will have to drill your own holes in the chassis.  Wire the sensors to pins 2 and 3 as we will need the external interrupts available on those two pins.

| Sensor Shield | Left Speed Sensor | Right Speed Sensor |
|---------------|-------------------|--------------------|
| V | 5V | 5V |
| G | GND | GND |
| 2 | OUT | |
| 3 | | OUT |

## Functions

## Examples
