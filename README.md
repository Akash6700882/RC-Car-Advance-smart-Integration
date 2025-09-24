Arduino Obstacle Avoidance and Bluetooth Control Robot with NodeMCU

This project is a multi-mode robotic car that combines automatic obstacle avoidance with manual Bluetooth control using an Android device. It also integrates a NodeMCU (ESP8266 WiFi module) for wireless connectivity and possible IoT extensions. The robot is designed as a versatile prototype for smart vehicles, automation projects, and robotics learning.

📌 Features

Dual Control Modes

Automatic Mode: The car detects obstacles using an ultrasonic sensor mounted on a servo motor, scans its surroundings, and takes decisions to avoid collisions.

Manual Mode: The car can be controlled via Bluetooth commands (through an HC-05 module) using voice commands or a mobile app.

Sensor Integration

Ultrasonic sensor (HC-SR04) for distance measurement.

Servo motor for dynamic scanning of left, right, and forward paths.

Motor Driver Control

L298N / Motor Shield used to drive DC motors for movement (forward, backward, left, right, stop).

Bluetooth Control

HC-05 Bluetooth module connected to Arduino for wireless mobile control.

Supports simple commands like "forward", "backward", "left", "right", "stop".

WiFi Connectivity with NodeMCU

NodeMCU (ESP8266) used for WiFi communication and future expansion into IoT applications.

Can be extended to support remote monitoring and web-based control.

🔧 Hardware Used

Arduino Uno (main controller)

NodeMCU ESP8266 (WiFi module)

L298N Motor Driver / Adafruit Motor Shield

HC-SR04 Ultrasonic Sensor

SG90 Servo Motor (for sensor rotation)

HC-05 Bluetooth Module

4 DC Motors + Robot Car Chassis + Wheels

Power Supply (battery pack)

⚙️ Working Principle

Obstacle Avoidance Mode

Ultrasonic sensor continuously measures distance.

Servo motor rotates to scan left, front, and right.

Arduino decides the safest direction and drives motors accordingly.

Bluetooth Control Mode

Mobile app or voice commands send instructions via Bluetooth.

Arduino decodes the commands and controls the motors.

NodeMCU Integration

NodeMCU provides WiFi communication for IoT.

Can be expanded to send sensor data to a server, control the car remotely, or integrate with cloud platforms.

📲 Applications

Robotics learning and experimentation

Smart car and autonomous navigation research

IoT-based home automation robots

Prototype for industrial automated guided vehicles (AGVs)

College robotics and embedded systems projects

🚀 Future Enhancements

Line Following Mode using IR sensors.

Web Dashboard Control through NodeMCU.

Data Logging (obstacle detection logs, movement patterns).

AI-based path planning integration.
