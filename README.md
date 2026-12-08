# TOF Sensor Library

A lightweight UART-based Time-of-Flight (ToF) distance sensor library written in C++ for Arduino-compatible microcontrollers.

Developed by **Priyanshu Waghdhare**.

![License](https://img.shields.io/badge/License-MIT-green.svg)
![Language](https://img.shields.io/badge/Language-C%2B%2B-blue.svg)
![Version](https://img.shields.io/badge/Version-1.0.0-orange.svg)
![Communication](https://img.shields.io/badge/Communication-UART-blue.svg)

## Sensor Overview

<p align="center">
  <img src="image/tof-laser-range-sensor-d.jpg" width="350" alt="ToF laser distance sensor">
</p>

The TOF Sensor library simplifies the integration of compatible UART-based laser distance sensors into robotics, automation, and embedded systems projects.

The library handles incoming serial data, frame validation, distance extraction, and moving average filtering.

## Features

- Lightweight C++ implementation.
- HardwareSerial-based UART communication.
- Configurable baud rate.
- Automatic 16-byte data frame parsing.
- Frame header and function mark validation.
- Checksum-based data validation.
- Built-in 10-sample moving average filter.
- Non-blocking distance reading.
- Simple and reusable programming interface.
- Basic and continuous distance reading examples.

## Microcontroller Compatibility

The library is designed for Arduino-compatible boards that provide a compatible HardwareSerial interface.

Potential platforms include:

- Arduino Mega
- Teensy
- ESP32
- STM32
- RP2040-based boards with a compatible Arduino core

UART availability and initialization may vary between boards. Compatibility has not been independently verified for every platform.

## Wiring

| ToF Sensor | Microcontroller |
|---|---|
| VCC | Sensor-rated power supply |
| GND | GND |
| TX | Hardware UART RX |

Check your sensor's supply voltage and UART logic levels before connecting it to the microcontroller.

The sensor and microcontroller must share a common ground.

## Installation

### Arduino IDE

1. Download this repository using Code > Download ZIP.
2. Open Arduino IDE.
3. Select Sketch > Include Library > Add .ZIP Library.
4. Select the downloaded ZIP file.
5. Restart Arduino IDE if necessary.

Alternatively, extract the library folder into your Arduino libraries directory.

## Basic Usage

The following example uses a dedicated hardware UART for the sensor and Serial for debugging.

```cpp
#include <TOF_Sensor.h>

TOFSensor tof(Serial1);

void setup() {
  Serial.begin(115200);
  tof.begin(115200);
}

void loop() {
  float distance;

  if (tof.readDistance(distance)) {
    Serial.print("Distance: ");
    Serial.print(distance / 10.0);
    Serial.println(" cm");
  }
}
```

Select the appropriate hardware UART for your microcontroller.

The sensor baud rate must match the configured baud rate of your sensor.

## Library API

| Function | Description |
|---|---|
| `TOFSensor(HardwareSerial &serial)` | Creates a sensor object using the selected hardware UART. |
| `begin(uint32_t baud)` | Initializes UART communication at the specified baud rate. |
| `readDistance(float &distance)` | Reads incoming data and returns true when a valid distance frame is received. |

The distance value returned by the library is expressed in millimeters, according to the supplied implementation examples.

Divide the value by 10.0 to display centimeters.

## Communication Protocol

The current implementation supports the following 16-byte UART frame format:

| Byte Position | Description |
|---|---|
| 0 | Frame header (0x57) |
| 1 | Function mark (0x00) |
| 8-10 | Distance data |
| 15 | Checksum |

The checksum is calculated from bytes 0 through 14.

Only frames that pass the validation checks are processed.

This library is intended for sensors using this specific communication protocol. It is not a universal driver for all ToF sensors.

## Moving Average Filter

A built-in moving average filter processes up to 10 valid distance samples to reduce fluctuations in the sensor output.

The filter automatically updates whenever a valid data frame is received.

## Example Programs

| Example | Description |
|---|---|
| [BasicRead](examples/BasicRead/) | Reads and displays distance measurements. |
| [ContinuousFilteredRead](examples/ContinuousFilteredRead/) | Demonstrates continuous filtered distance monitoring with timed serial output. |

Select the correct hardware UART in the example programs before uploading them to your board.

## Applications

- Mobile robotics
- Obstacle detection
- Distance measurement
- Proximity monitoring
- Embedded automation
- Robotics research and development
- Educational engineering projects

## Repository Structure

```text
TOF_Sensor/
├── examples/
│   ├── BasicRead/
│   │   └── BasicRead.ino
│   └── ContinuousFilteredRead/
│       └── ContinuousFilteredRead.ino
├── image/
│   └── tof-laser-range-sensor-d.jpg
├── src/
│   ├── TOF_Sensor.cpp
│   └── TOF_Sensor.h
├── library.properties
├── LICENSE
└── README.md
```

## Development Tools

| Parameter | Details |
|---|---|
| Programming Language | C++ |
| Development Environment | Arduino IDE |
| Communication | Hardware UART |
| Library Version | 1.0.0 |
| License | MIT |

## Author

**Priyanshu Waghdhare**

Robotics and Artificial Intelligence

- [GitHub](https://github.com/priyanshuwaghdhare)
- [LinkedIn](https://www.linkedin.com/in/priyanshuwaghdhare/)

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 Priyanshu Waghdhare.
