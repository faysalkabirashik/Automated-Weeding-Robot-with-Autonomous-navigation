# Automated Weeding Robot with Autonomous Navigation

A prototype agricultural robot developed to support field mobility, obstacle-distance monitoring, and mechanical weed removal. The platform combines an Arduino Mega for low-level hardware control with an ESP8266 for Wi-Fi connectivity and a browser-based control panel.

> **Implementation note:** The repository contains more than one Arduino Mega sketch. The current `MegaFullCode.ino` includes motor-driver control, four ultrasonic distance readings, blade control, and command handling. Its `AUTO` command is currently a placeholder; it does not yet implement a complete autonomous navigation algorithm. The earlier `Initial Arduino Mega Code.ino` contains a basic threshold-based obstacle-avoidance routine. Refer to the relevant sketch before describing a behavior as implemented.

## Project at a glance

- **Main controller:** Arduino Mega
- **Wireless/web controller:** ESP8266 (`ESP8266WiFi` and `ESP8266WebServer`)
- **Sensing:** Four ultrasonic sensors (front, rear, left, and right)
- **Drive:** Four DC geared motors arranged as left and right drive sides
- **Motor control:** BTS7960 motor-driver modules
- **Weeding mechanism:** DC cutting motor with a mechanical blade
- **Interface:** ESP8266-hosted web page with keyboard controls and sonar readings
- **Power:** On-board LiPo battery (the project block diagram specifies a 7.4 V, 2200 mAh pack)

## Features

- Browser-based control over the robot's Wi-Fi connection.
- Forward, reverse, left, right, and stop commands using **W/A/S/D** or the arrow keys.
- Separate blade on/off commands.
- Manual/automatic mode commands exposed by the web interface.
- Periodic ultrasonic distance readings sent from the Mega to the ESP8266 and displayed on the web page.
- Separation between wireless commands and low-level motor/sensor control.

## System architecture

The ESP8266 hosts the web interface and receives keyboard commands over HTTP. It translates those inputs into short serial commands and sends them to the Arduino Mega. The Mega reads the ultrasonic sensors, reports readings over serial, and controls the drive and cutting motor drivers.

```text
Browser (W/A/S/D, arrows, Space, B, O, 1, 0)
                    |
                 Wi-Fi
                    |
        ESP8266 web server (HTTP)
          |                   ^
    Serial commands      Sonar readings
          |                   |
          v                   |
             Arduino Mega
          |       |        |
       Sensors  Drive    Blade
       (4x sonar) motors  motor
          |       |        |
          +--- Motor drivers+
```

### Command mapping

| Browser input | Serial command | Action |
|---|---|---|
| W / Up arrow | `FWD` | Move forward |
| S / Down arrow | `BWD` | Move backward |
| A / Left arrow | `LFT` | Turn left |
| D / Right arrow | `RGT` | Turn right |
| Space | `STP` | Stop drive motors |
| B | `BON` | Blade on |
| O | `BOF` | Blade off |
| 1 | `AUTO` | Request automatic mode |
| 0 | `MANU` | Request manual mode |

**Mode limitation:** The web interface sends `AUTO` and `MANU`. In `MegaFullCode.ino`, these commands only print status messages; autonomous navigation is not implemented in that sketch. The earlier `Initial Arduino Mega Code.ino` contains a simple obstacle-response routine. These are different code versions.

## Hardware and project photographs

The following images are included in the repository root with their original filenames. Keep them next to this README for the images to render on GitHub.

### Robot prototype

![outdoor.jpg](outdoor.jpg)

![body.png](body.png)

### Electronics and assembly

![connection.jpg](connection.jpg)

![rc_sensor data.jpg](rc_sensor%20data.jpg)

### Design diagrams

![block diagram.png](block%20diagram.png)

![cirkit design.png](cirkit%20design.png)

## Repository contents

| File | Description |
|---|---|
| `MegaFullCode.ino` | Arduino Mega sketch with BTS7960 motor control, four ultrasonic sensors, blade control, and serial command handling. |
| `Initial Arduino Mega Code.ino` | Earlier Mega sketch with basic obstacle-avoidance logic. |
| `ESP8266 code.ino` | ESP8266 Wi-Fi web server, browser control page, HTTP command handling, and serial communication with the Mega. |
| `Circuit Diagram.png` | Circuit diagram included in the repository. |
| `Component List.docx` | Project component list. |

## Getting started

### 1. Hardware preparation

Assemble and check the robot's controller, motor drivers, drive motors, ultrasonic sensors, cutting motor, and battery connections against the circuit diagram and actual hardware wiring. Confirm motor-driver ratings, battery voltage, polarity, and common ground before powering the system.

### 2. Configure ESP8266 Wi-Fi

Open `ESP8266 code.ino` and set the Wi-Fi credentials for the network you intend to use. **Do not commit real Wi-Fi passwords or other secrets to a public repository.** Keep credentials in a private local configuration file or use placeholders in shared examples. If credentials have already been committed, change that Wi-Fi password and remove the exposed secret from tracked source/history as appropriate.

### 3. Upload the firmware

1. Open the ESP8266 sketch in the Arduino IDE, select the matching ESP8266 board and port, configure credentials locally, and upload it to the ESP8266.
2. Open the intended Arduino Mega sketch, select **Arduino Mega 2560** and its port, and upload it to the Mega.
3. Ensure the serial connection uses the expected baud rate (**9600** in the supplied sketches) and compatible logic levels. Do not connect a 5 V Mega TX signal directly to an ESP8266 RX pin without appropriate level shifting.
4. Verify pin assignments against the exact sketch being uploaded. The two Mega sketches use different pin mappings.

### 4. Connect and operate

1. Power the robot safely and connect the ESP8266 to the configured Wi-Fi network.
2. Check the Arduino IDE serial monitor for the ESP8266's assigned IP address.
3. Open that IP address in a browser on a device connected to the same network.
4. Use the keyboard controls shown on the page. Releasing movement keys sends a stop command. Use **B** and **O** to switch the blade on and off.

Test with the cutting mechanism disabled and the wheels safely lifted before attempting movement. Test the blade separately in a controlled, guarded area.

## Software and libraries

- Arduino IDE
- Arduino Mega core
- ESP8266 Arduino core
- `ESP8266WiFi.h`
- `ESP8266WebServer.h`

## Current limitations and future work

- Implement and validate a complete autonomous navigation state machine in the final Mega firmware.
- Improve obstacle handling beyond the basic threshold-and-turn behavior in the earlier sketch.
- Add robust sensor-failure handling and calibrated distance thresholds.
- Add speed control, watchdog/failsafe behavior, and safer blade interlocks.
- Improve the web interface with connection status and clearer sensor visualization.
- Evaluate weed-removal effectiveness, navigation reliability, and battery runtime under field conditions.
- A Bangla offline voice-control interface is described as a possible research extension on the project website; it is not represented as an implemented feature of the code in this repository.

## Project documentation

- [Project overview and design documentation](https://sites.google.com/view/robitcs6webview/project-overview)
- [Project website](https://sites.google.com/view/robitcs6webview)
- [GitHub repository](https://github.com/faysalkabirashik/Automated-Weeding-Robot-with-Autonomous-navigation)

---

**Safety:** This is an experimental mobile robot with rotating cutting hardware. Keep people, hands, loose clothing, and cables away from moving wheels and the blade. Use a physical power cutoff and test in a controlled area. The software stop command should not be treated as a substitute for a hardware emergency stop.
