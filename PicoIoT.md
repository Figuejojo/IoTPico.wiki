# Objective
The PicoIoT project is a modular, scalable, and maintainable development framework designed for the Raspberry Pi Pico W. It focuses on a library-centric architecture, where core libraries (e.g., for sensors, actuators, communication) are reusable across multiple projects. The project uses FreeRTOS for multitasking and unit testing to ensure reliability and maintainability. The goal is to provide a flexible, testable baseline for various IoT-based projects.

## Structure
```
IoTPico/
├── libs/                         # Core reusable libraries
│   ├── sensors/                  # Sensor drivers (e.g., temperature, humidity)
│   ├── actuators/                # Actuator helpers (e.g., motors, servos)
│   ├── communication/            # Communication protocols (e.g., I2C, SPI, WiFi)
│   └── utilities/                # General helpers (e.g., delays, logging)
│   └── CMakeLists.txt            # Build configuration for libraries
├── tests/                        # Unit tests to validate libraries
│   ├── unity/                    # Unity testing framework (submodule)
│   ├── libs/                     # Tests for each library module
│   │   ├── test_sensors.c        # Unit tests for sensors
│   │   ├── test_actuators.c      # Unit tests for actuators
│   │   ├── test_communication.c  # Unit tests for communication
│   └── CMakeLists.txt            # Build configuration for tests
├── projects/                     # Full-scale applications integrating libraries
│   ├── Sandbox/                  # Fast prototyping and MVPs.
│   └── .                         # Add new projects using Sanbox as example.
├── FreeRTOS/                     # FreeRTOS kernel and configuration (submodule)
├── pico-sdk/                     # pico-SDK for Raspberry Pi Pico W (submodule)
├── CMakeLists.txt                # Root build configuration
└── README.md                     # Project documentation
└── .
```