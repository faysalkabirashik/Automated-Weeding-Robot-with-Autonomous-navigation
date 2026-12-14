# Automated Weeding Robot with Autonomous Navigation

An experimental agricultural robot prototype designed for field mobility, obstacle-distance monitoring, and mechanical weed removal. The platform combines an Arduino Mega for hardware control with an ESP8266 for Wi-Fi communication and a browser-based control interface.

> **Implementation status:** The repository contains multiple firmware versions. `MegaFullCode.ino` provides motor control, four ultrasonic distance readings, blade control, and serial command handling. `Initial Arduino Mega Code.ino` contains an earlier, basic obstacle-avoidance routine.
## Project overview

The robot uses a four-wheel drive platform and ultrasonic sensors to measure distances around the chassis. An ESP8266-hosted web page allows an operator to send movement and blade commands over Wi-Fi. The Arduino Mega receives those commands over serial and controls the motor-driver modules, sensors, and cutting mechanism.

### Key features

- Wi-Fi-based browser control through an ESP8266 web server.
- Forward, reverse, left, right, and stop commands using **W/A/S/D** or the arrow keys.
- Separate commands to turn the cutting blade on and off.
- Four-direction ultrasonic distance sensing (front, rear, left, and right).
- Serial communication between the ESP8266 and Arduino Mega.
- A four-wheel mobile chassis with a separate mechanical weed-cutting mechanism.
- Manual/automatic mode commands exposed in the web interface; see the implementation note above for the current automatic-mode limitation.

## Hardware components

The table lists the main components used or identified in the prototype. No prices are included because component prices vary by supplier and date. Quantities should be checked against the final assembled wiring before reproducing the build.

| Component | Specification / description | Quantity | Function |
|---|---|---:|---|
| Main controller | Arduino Mega 2560 | 1 | Reads sensors and controls drive and cutting hardware |
| Wireless controller | ESP8266 Wi-Fi module | 1 | Hosts the web interface and exchanges commands/data with the Mega |
| Ultrasonic sensors | HC-SR04 | 4 | Measures distances around the robot |
| Motor-driver modules | BTS7960 | 2–3 (verify final wiring) | Drives the DC motors |
| Drive motors | 25GA, 12 V, 300 RPM DC geared motors | 4 | Moves the robot |
| Cutting motor | DC 775 motor (as listed in the component inventory) | 1 | Drives the weed-cutting mechanism |
| Cutting blade | Mechanical metal blade | 1 set | Cuts unwanted plants |
| Battery | LiPo, 7.4 V, 2200 mAh (shown in the design documentation) | 1 | Supplies portable power |
| GPS module | NEO-6M | 1 (optional / verify integration) | Intended for location data; GPS-based navigation is not claimed as implemented |
| Chassis | Custom-built wooden/platform frame | 1 | Supports the electronics and mechanical assembly |
| Wheels and bearings | Drive wheels and associated bearings | 1 set (4 wheels) | Supports robot mobility |
| Battery charger | B3 Pro LiPo charger | 1 | Charges the battery |
| Wiring and connectors | Power and signal wiring | As required | Connects the controllers, sensors, drivers, and power system |

**Quantity note:** The component inventory lists two BTS7960 drivers, while the project block diagram labels three motor-driver modules. Confirm the final hardware revision and update this row if necessary. The GPS module appears in the project design/materials.

## System architecture

The ESP8266 hosts the browser interface and receives keyboard commands over HTTP. It translates the inputs into serial commands for the Arduino Mega. The Mega controls the motor drivers and cutting motor, reads the ultrasonic sensors, and sends sensor readings back over serial for display in the browser.

```text
Browser controls
(W/A/S/D, arrows, Space, B, O, 1, 0)
             |
            Wi-Fi
             |
     ESP8266 web server
       |             ^
 Serial commands  Sensor readings
       |             |
       v             |
      Arduino Mega --+
       |       |       |
    Sensors  Drive   Cutting
             motors  motor
       |       |       |
       +-- Motor drivers
```

### Browser controls and commands

| Browser input | Serial command | Intended action |
|---|---|---|
| W / Up arrow | `FWD` | Move forward |
| S / Down arrow | `BWD` | Move backward |
| A / Left arrow | `LFT` | Turn left |
| D / Right arrow | `RGT` | Turn right |
| Space | `STP` | Stop drive motors |
| B | `BON` | Turn blade on |
| O | `BOF` | Turn blade off |
| 1 | `AUTO` | Request automatic mode |
| 0 | `MANU` | Request manual mode |

The `AUTO` and `MANU` commands are exposed by the web interface. In `MegaFullCode.ino`, they currently print status messages rather than activating a complete autonomous navigation routine. The earlier Mega sketch contains basic obstacle-response logic.

## Hardware photographs and design diagrams

Keep the following six image files in the repository root, alongside this README. The filenames below match the uploaded project images.

### Robot prototype

![Robot prototype outdoors](outdoor.jpg)

![Robot chassis and enclosure](body.png)

### Electronics and assembly

![Electronics and wiring assembly](connection.jpg)

![Browser-based RC control and sensor page](rc_sensor data.jpg)

### Design diagrams

![System block diagram](block%20diagram.png)

![Circuit wiring diagram](cirkit%20design.png)

## Repository contents

| File | Description |
|---|---|
| `MegaFullCode.ino` | Arduino Mega firmware for motor control, ultrasonic readings, blade control, and serial command handling. |
| `Initial Arduino Mega Code.ino` | Earlier Arduino Mega firmware containing basic obstacle-avoidance logic. |
| `ESP8266 code.ino` | ESP8266 Wi-Fi web server, browser control page, HTTP command handling, and serial communication. |
| `Circuit Diagram.png` | Circuit diagram included in the repository (if present). |
| `Component List.docx` | Project component inventory (if present). |

## Software and libraries

- Arduino IDE
- Arduino Mega board support package
- ESP8266 Arduino core
- `ESP8266WiFi.h`
- `ESP8266WebServer.h`

## Setup and operation

### 1. Assemble the hardware

Assemble the controller, motor drivers, drive motors, ultrasonic sensors, cutting motor, battery, and chassis according to the circuit diagram and the actual pin assignments in the firmware. Check the motor-driver ratings, battery voltage, polarity, wiring, and common ground before applying power.

### 2. Configure Wi-Fi

Open `ESP8266 code.ino` and configure the Wi-Fi network credentials locally. Do not commit real Wi-Fi passwords, tokens, or other secrets to a public repository. Use placeholders in shared examples. If a real password has already been committed, change it and remove the exposed credential from the repository history as appropriate.

### 3. Upload the firmware

1. Open `ESP8266 code.ino` in the Arduino IDE, select the matching ESP8266 board and port, configure the local Wi-Fi credentials, and upload the sketch.
2. Open the intended Arduino Mega sketch, select **Arduino Mega 2560** and its port, and upload it to the Mega.
3. Ensure the ESP8266-to-Mega serial connection uses the baud rate expected by the sketches (9600 in the supplied code) and compatible logic levels.
4. Do not connect a 5 V Arduino Mega TX signal directly to an ESP8266 RX pin. Use an appropriate logic-level shifter or voltage divider.
5. Check the pin assignments in the exact firmware version being uploaded. The two Mega sketches may use different pin mappings.

### 4. Connect and control the robot

1. Power the robot safely and connect the ESP8266 to the configured Wi-Fi network.
2. Check the ESP8266 serial output for its assigned IP address.
3. Connect a phone or computer to the same network and open that IP address in a web browser.
4. Use the keyboard controls shown on the page to operate the robot and monitor the sonar readings.

Test with the cutting mechanism disabled and the wheels safely lifted before attempting movement. Test the blade separately in a controlled, guarded area.

## Limitations and future improvements

- Implement and validate a complete autonomous navigation state machine in the final Mega firmware.
- Improve obstacle handling beyond the basic threshold-based behavior in the earlier sketch.
- Add sensor-failure detection and calibrated distance thresholds.
- Add motor-speed control, watchdog/failsafe behavior, and a dedicated hardware emergency stop.
- Add safer blade interlocks and clear cutting-status feedback.
- Improve the web interface with connection status and clearer sensor visualization.
- Evaluate weed-removal effectiveness, navigation reliability, and battery runtime under field conditions.
- GPS-based localization and Bangla offline voice control may be explored as future extensions.
  
## Author

**Md. Foysal Kabir Ashik**

Computer Science and Engineering (CSE)  
Independent University, Bangladesh (IUB)

**Project:** Automated Weeding Robot with Autonomous Navigation

- [Project overview and design documentation](https://sites.google.com/view/robitcs6webview/project-overview)
- [Project website](https://sites.google.com/view/robitcs6webview)
- [GitHub repository](https://github.com/faysalkabirashik/Automated-Weeding-Robot-with-Autonomous-navigation)

## Safety

This is an experimental mobile robot with rotating cutting hardware. Keep people, hands, loose clothing, and cables away from moving wheels and the blade. Use a physical power cutoff and test in a controlled area. 
