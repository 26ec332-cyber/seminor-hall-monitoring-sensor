# seminor-hall-monitoring-sensor
i created a smart seminor hall monitoring sensor using ESP32 sensor when we enter the seminor hall it counts and when we leave the seminor hall it detects and shown in the OLED display
# Seminar Hall Monitoring Sensor Project

A low-cost embedded system prototype that counts people entering and leaving a seminar hall and shows the current count and status. Two infrared (IR) sensor modules provide the movement signals. An ESP32 DevKit V1 processes those signals and updates an OLED display, status LEDs, and a buzzer.

## Problem

Manual counting can be slow and inaccurate, and organizers may not know how many people are currently in the hall. This project provides a basic real-time occupancy indication to reduce manual counting and help organizers notice the hall's status.

## Features

- Detects movement at entry and exit using two IR sensor modules.
- Uses the sequence of the two sensor signals to identify entry versus exit.
- Increases the people count for an entry and decreases it for an exit.
- Displays the current people count and system status on a 0.96-inch OLED.
- Uses green, yellow, and red LEDs to indicate different conditions.
- Activates a buzzer when a programmed alert condition is reached.
- Provides basic occupancy indication for seminar halls, classrooms, small meeting rooms, and training centres.

> The presentation does not specify the exact meaning of each LED state or the buzzer alert threshold. Document those values after confirming them in the code or prototype.

## Hardware

| Component | Quantity | Purpose |
|---|---:|---|
| ESP32 DevKit V1 development board | 1 | Reads the sensor signals and controls the display and alerts |
| IR sensor module | 2 | Detects movement at the entry and exit points |
| 0.96-inch OLED display | 1 | Shows the current people count and system status |
| Red LED | 1 | Status indication |
| Yellow LED | 1 | Status indication |
| Green LED | 1 | Status indication |
| Buzzer | 1 | Audible alert when the programmed alert condition is reached |
| 220 Ω resistor | As needed | Current limiting for LEDs; use one resistor per LED |
| Breadboard | 1 | Prototype circuit assembly |
| Jumper wires | As needed | Component connections |

## Software

- **Controller:** ESP32 DevKit V1
- **Program behavior:** Reads two IR sensor inputs, determines direction from sensor sequence, updates the count, and controls the OLED, LEDs, and buzzer.
- **Programming language, IDE, and library versions:** Not specified in the project presentation. Add the actual values used by your project here.

## Working principle

1. The two IR sensors detect a person moving through the monitored path.
2. The ESP32 reads the sensors through separate GPIO pins.
3. The program checks which sensor is triggered first to identify entry or exit.
4. The count increases for entry and decreases for exit.
5. The OLED shows the current count and status; the LEDs and buzzer respond to the programmed conditions.

## Wiring

The project presentation includes a wiring diagram, but the pin labels are not listed in its text. Add a clear wiring image or schematic to `docs/wiring.png` and fill in the GPIO mapping below from the actual circuit/code.

| Component signal | ESP32 pin | Notes |
|---|---|---|
| Entry IR sensor output | [GPIO number] | Confirm sensor logic and voltage compatibility |
| Exit IR sensor output | [GPIO number] | Confirm sensor logic and voltage compatibility |
| OLED SDA | [GPIO number] | Confirm interface and board wiring |
| OLED SCL | [GPIO number] | Confirm interface and board wiring |
| Red LED | [GPIO number] | Use a 220 Ω series resistor |
| Yellow LED | [GPIO number] | Use a 220 Ω series resistor |
| Green LED | [GPIO number] | Use a 220 Ω series resistor |
| Buzzer control | [GPIO number] | Confirm buzzer type and drive requirements |
| Power and ground | [pins] | Follow the component and ESP32 board ratings |

## Setup and run

The presentation does not name the IDE, source filename, or required libraries. Once those are added to the repository:

1. Install the ESP32 development toolchain used by the project.
2. Install the libraries listed in the project source or dependency notes.
3. Wire the components according to the completed wiring diagram and GPIO table.
4. Open the main source file, select the ESP32 DevKit V1 board, and select the connected port.
5. Upload the program and check that both sensors, the OLED, LEDs, and buzzer respond as expected.

## Calibration and limitations

- Position the two IR sensors so their detection zones occur in a clear sequence as someone passes through the monitored path.
- Calibrate sensor placement and software timing for the actual doorway and ambient conditions.
- The count depends on detecting the two sensor events in the expected order. Missed or overlapping detections may produce an incorrect count.
- The presentation does not specify a maximum capacity value, alert threshold, count reset behavior, or persistence after power loss. Add these details once implemented.
- The described prototype provides local indication. Wi-Fi monitoring and data storage are possible future improvements, not listed as current features.

## Repository structure

```text
docs/       wiring diagram and project documentation
src/        ESP32 source code
README.md   project overview, hardware, and setup
```

## Team

Add team member names and roles here.

## References and credits

List any libraries, component datasheets, tutorials, or external designs used by the implementation.

## License

No license has been selected. Add a `LICENSE` file if you want to grant others permission to reuse or redistribute this project.

