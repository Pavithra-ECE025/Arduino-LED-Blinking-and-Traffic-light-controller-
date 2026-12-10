# Arduino-LED-Blinking-and-Traffic-light-controller-Project
My first Arduino UNO LED blinking project — blinking an LED using Arduino IDE

Project Overview

This is my first beginner-friendly electronics project using an Arduino UNO. The project makes an external LED blink continuously by turning it ON and OFF at one-second(1000) intervals.

Objectives

- Understand the basics of the Arduino UNO.
- Learn digital output control.
- Control an external LED using Arduino code.
- Learn upload a program using the Arduino IDE.

Components and Software

Hardware Components:
- Arduino UNO — 1
- Breadboard — 1
- LED — 1
- 220 Ω resistor — 1
- Jumper wires (male-to-male) — 2
- USB cable — 1

Software:
- Arduino IDE

Working Principle

1. Arduino UNO receives power through the USB cable.
2. The Arduino sends a HIGH signal to turn the LED ON.
3. The "delay(1000)" function pauses for 1 second.
4. The Arduino sends a LOW signal to turn the LED OFF.
5. The 220 Ω resistor limits the current through the LED.
6. The process repeats continuously, making the LED blink.
7. 
Project Demonstration

![My Arduino LED Blinking Project](arduino-led-blinking.jpeg)

Arduino Code

void setup() {
 pinMode(8, OUTPUT);
}

void loop() {
  digitalWrite(8, HIGH);
  delay(1000);
  digitalWrite(8, LOW);
  delay(1000);
  }
  
  Code Explanation

- "setup()" runs once when the Arduino starts.
- "pinMode(8, OUTPUT)" configures digital pin 8 as an output.
- "loop()" runs repeatedly.
- "digitalWrite(8, HIGH)" turns the LED ON.
- "digitalWrite(8, LOW)" turns the LED OFF.
- "delay(1000)" pauses the program for 1000 milliseconds (1 second).

Result

The external LED connected to breadboard blinks continuously, staying ON for one second and OFF for one second.

Skills Learned

- Arduino IDE basics
- breadboard connections
- Digital output control
- Basic C/C++ programming concepts
- Uploading code to a microcontroller
- Using GitHub to document and share a project

Future Improvements

- Control the blinking speed by changing the delay.
- Connect multiple LEDs with different blinking patterns.
- Build a traffic light controller using red, yellow, and green LEDs.

About This Project

This is my first hands-on electronics project as an ECE–Data Science student. I am learning electronics, embedded systems, and programming through practical projects.
