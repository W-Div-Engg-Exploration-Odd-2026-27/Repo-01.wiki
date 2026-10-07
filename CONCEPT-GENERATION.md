## 1.Establishing Functions

| TEAM1 | Functions from User Perspective | Functions from Designer perspective |
| :---: | :--- | :--- |
| 1 | Delivers and holds small desk items and documents hands-free | Convert electrical power into smooth movement via precision mechanical motors |
| 2 | Displays visual reminders for meetings, tasks, and breaks | Detect table edges and obstacles using ultrasonic sensors. |
| 3 | Navigates across the desk safely without spilling or falling | Process sensor data onboard to calculate safe navigation paths |
| 4 | Responds instantly to simple touch taps and button presses | Execute pre-programmed motion routines for educational automation demos |
| 5 | | Grip and release small desk items using a soft end-effector |
| 6 | | Interface with users via a touchscreen and tactile buttons |
| 7 | | provide alerts and schedules wirelessly via a Bluetooth module |
| 8 | | Regulate internal heat to ensure safe surface touch temperatures |
| 9 | | Limit motor torque and speed to prevent accidental pinching or spills |
| 10 | | Suppress motor noise using sound-dampening mounts |
| 11 | | Manage power distribution to maximize battery life |
| 12 | | Transition automatically into low-power sleep mode during idle periods |

## 2.Function Tree
<img width="956" height="445" alt="Screenshot 2026-10-07 225500" src="https://github.com/user-attachments/assets/6cbdcbf6-a074-4211-a1ee-b6cd5478ee92" />

## 3.Morphological Chart
<img width="1475" height="528" alt="Screenshot 2026-10-07 225642" src="https://github.com/user-attachments/assets/5da4df0a-a855-40ca-8559-169b70e3b818" />
<img width="1475" height="285" alt="Screenshot 2026-10-07 231212" src="https://github.com/user-attachments/assets/9588b5cd-8649-4c7c-a082-1e3e4c944e75" />

## 4.Generated Concepts
| Serial No. | Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4 | Concept 5 |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Main controling board | esp32 | arduino uno r3 | rasberry pi pico | esp8266 | esp32 |
| 2 | Sensing the table and obstacles | IR Sensor | Ultrasonic sensor | LDR | microphone | Ultrasonic dist. sensor |
| 3 | Moving the robot and mechanical arm | Micro Servo Motor | servo motor | BO Motor | metal gearmotor | N20 Micro Metal Gearmotor & MG996R servo motor |
| 4 | Displaying reminders and information | LCD Module | OLED | TFT Display | LED display | OLED 0.96 inch |
| 5 | Movement based on wheels/drivebelt | BO Wheels | Mecanum wheels | Timing belts and pulley | off road n20 wheels | GT2 Timing Belts and Pulley |
| 6 | Powering the robot | Li-Ion Cell | NiMH cells | lipo3,7 | power through laptop | power through laptop |
| 7 | Identifying objects | ov2640 | ov3640 | ov5640 | ov7670 | ov7725 |
| 8 | Assisting with voice for reminders | speaker | 8 ohm 0.25w speaker | 8 ohm 10w | buzzer | 4 Ohm 3W Speaker |

## 5.Sketch of generated concepts 
<img width="1200" height="1600" alt="WhatsApp Image 2026-10-07 at 6 31 28 PM" src="https://github.com/user-attachments/assets/a81e95f5-4a71-4f5b-9f8a-93965c9e8cf0" />
