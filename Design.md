Welcome to the obstacle-avoidance-rpi wiki!
## Components
### Sensors

* Ultrasonic sensors

### Motion enablers

* Motor controller
* Forward/Back motors
* Direction motors

### The Brain

* Raspberry Pi (Model 3)

### Connections

* Breadboard
* Wires (M-M,M-F,F-F)
* Resistors (1K Ohms)

## Basic Design
[Basic design on Google drive](https://drive.google.com/open?id=0Bwp4zCnQ0Cd7RG12cGg5ZDNCbzRRNkpGUHZmRXhiUy10MWEw)
## Wiring up
### Ultrasonic sensors
[Ultrasonic Sensor Connection diagram](https://drive.google.com/open?id=0Bwp4zCnQ0Cd7anpfb2VfTEM2enNFeG9KSjl3cHBiQk4tTU93)

1. The GPIO pin of RPi has to be connected between 2 1K Ohm resistors, one connected the echo pin of sensor and other connected connected to the GND. This is done to reduce the 5V to 2.5V because GPIO pin cannot handle 5V.
2. Trigger pin has to be connected to one of the GPIO pins in RPi (GPIO pin to be configured as output)
3. VCC and GND of the sensor should be connected to the VCC and GND of the RPi3 respectively.

### Motors
[Motor connections](https://drive.google.com/open?id=0Bwp4zCnQ0Cd7MExQRXJ4dGNPNkdqT19tdVc1X21kZmF4dzBR)

Motor controller acts as a gateway of voltage supply to the motors. The gateway is controlled by the ENA1, ENA2, IN1, IN2 which are connected to the RPi GPIO pins (per motor)
Before a motor can be controlled its corresponding ENA pins need to be set to high. By switching high / low to the IN1 and IN2 pins the motors can be made to spin in forward or backward directions