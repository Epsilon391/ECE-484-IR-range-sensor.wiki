# Infrared Range Sensor
## Project Goal

This project is meant to demonstrate how an IR sensor can be used. It will track how long an object is detected in front of the sensor. The cumulative time of detection will be shown on the display.

## Parts
* IR Sensor
* LCD Screen
* 220 Ohm Resistor
* 10k Potentiometer
* Arduino Uno

### IR Sensor
The sensor that I used (Amazon): https://a.co/d/8SbIBJY

<img src="https://m.media-amazon.com/images/I/71gonEzpcAL._SX522_.jpg" alt="IR sensor" width="500px" height="500px">

### LCD
I used the LCD1602 that usually comes with Arduino kits such as this one: https://a.co/d/0Mk4GIX


## Wiring
<img src="https://github.com/Epsilon391/ECE-484-IR-range-sensor/assets/85028735/60277d7a-aabe-4511-b548-a59f4f126b7e" width="500px" height="500px">

## Notes

* The IR sensor tends to not be able to reliably measure objects that pass in front of it for less than 10 MS. 
* Rounded objects tend to be harder to detect.
* The demo will show how object shape and material can change detectability.

## Demo
https://youtu.be/HABE9nxan50?si=V0afdKeBcF2bgZoQ
