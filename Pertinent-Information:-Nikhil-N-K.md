# PROBLEM STATEMENT: AUTOMATIC PAPER CUP CRUSHING MACHINE.
## DESIGN IMAGE:
![e48571c4-7841-4d06-b4a1-2c8978e9588c](https://user-images.githubusercontent.com/105209294/170804319-e4d65fc6-348a-4596-9af0-236125b984e3.jpg) 

## The machine is designed to crush the cups using the following parts:
1. The cup mover[rotator] which is elevated to some height, moves the cups to the dropper and and drops the cups to the next section.
2. The slider crank box, is the section where the cups are crushed.
3. The next section comes the dispensory box where the crushed cups will be dispensed.

## Machine components:
1. DC Helical geared motor.
2. Servo motor.
3. Jumper wires.
4. Arduino mega.
5. Ultra sonic sensor.
6. Relay module.
7. LCD display.
8. LED lights.
9. Switches.
10. Power adaptor.

## Materials required to design the machine:
1. Acrylic sheets.
2. Foam boards.
3. Ball bearings.
4. Wheel.
5. Crank.

## Working process:
1. The cups are placed in the hollow sections of the elevated mover disc controlled by a gear mator. These cups are dragged to the disc base slot and 
   dropped down.
2. The section below is a box where the crank and wheel mechanism in-acts by crushing the cup horizontally 3-times in a row. The crushing action starts 
   as soon as a signal from the ultasonic sensor placed inside the box, is transmitted to the arduino. The base floor of the box is controlled by a servo 
   motor which acts as a gate and drops[slides] the crushed cups to the dispensory box.
3. The ultrasonic sensor on the dispensory box senses the opening of the gate and opens its lid so that the cup is dropped in it. As the lid is opened 
   the arduino reads the signals from the sensor and counts the number of cups dropped in it and displays it on to the LCD display screen. 

 