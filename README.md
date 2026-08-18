# CS-350-Portfolio

## Project Summary

The CS 350 project focused on developing an embedded thermostat system using a Raspberry Pi and several hardware components. Throughout the project, I worked with GPIO-controlled LEDs and buttons, an AHT20 temperature and humidity sensor, a 16x2 LCD display, state machines, and serial communication. The overall problem the project was solving was how to create an interactive hardware system that could monitor temperature, allow a user to control a thermostat setting, display useful information, and communicate its status to another system.

Two artifacts that best represent my work are `TemperatureSensorIntegration.py` from Module Six and `Thermostat.py` from Module Seven. The temperature sensor integration demonstrated how to combine sensor input with a display and state machine to allow the user to switch between Celsius and Fahrenheit. The final thermostat application expanded on those concepts by combining temperature monitoring, user input, LED output, LCD messaging, state management, and serial communication into one system.

## What I Did Particularly Well

I did particularly well at integrating multiple hardware and software components into a single application. Instead of treating each component independently, the final thermostat uses the temperature sensor, buttons, LEDs, LCD display, and serial connection as parts of the same system.

The use of state machines was especially valuable. The thermostat has three primary operating states: off, heat, and cool. This provides a structured way to manage the system's behavior and makes the program easier to reason about than relying on a large collection of conditional statements. I also used state management for temperature scale selection in the temperature sensor integration.

Another area I did well was organizing hardware functionality into reusable components. For example, the `ManagedDisplay` class encapsulates the setup, clearing, updating, and cleanup of the LCD display. This makes the display functionality easier to reuse and keeps some of the hardware-specific implementation details separated from the rest of the application.

## Where I Could Improve

One area I could improve is the overall organization and modularity of the final thermostat application. Although the program successfully combines many different components, several responsibilities are still contained within a single Python file. A larger application would benefit from separating the display, temperature sensor, thermostat state management, hardware controls, and serial communication into separate modules or classes.

I could also improve error handling and configuration management. Hardware-specific settings such as GPIO pins, the serial port, and the baud rate are defined directly in the source code. Moving these settings into a configuration section or separate configuration file would make the application easier to adapt to different hardware setups.

Testing could also be improved. Much of the testing in the project was performed with the physical Raspberry Pi and connected components. In a future project, I would like to create more unit tests and simulated hardware interfaces so that more of the application's logic could be tested without requiring the physical hardware.

## Tools and Resources I Am Adding to My Support Network

This project expanded my experience with several tools and libraries that I can continue using in future projects. The `gpiozero` library provided a straightforward way to interact with buttons, LEDs, and PWM-controlled LEDs. I also gained experience with Adafruit libraries for interacting with hardware sensors and the LCD display.

I became more comfortable using Python's serial communication capabilities through the `pyserial` library and learned how a Raspberry Pi can communicate with another system through a serial interface. I also gained experience with state-machine concepts and the Python StateMachine library.

In addition to these libraries, the Raspberry Pi documentation, Python documentation, library documentation, and hardware datasheets are resources I can use when troubleshooting or designing future embedded systems. Working through the project also reinforced the importance of using documentation to understand how software interfaces with physical hardware.

## Transferable Skills

One of the most transferable skills from this project is learning how to break a larger system into smaller components. The thermostat required me to think about input, processing, output, communication, and state management as separate concerns that had to work together.

I also developed experience with event-driven programming, hardware interfaces, serial communication, state machines, and concurrent operations. These concepts can apply beyond Raspberry Pi projects to other embedded systems, Internet of Things applications, automation systems, and software applications that interact with external devices.

Another transferable skill is troubleshooting. Hardware projects require identifying whether a problem originates in the physical wiring, the hardware configuration, the library being used, or the application logic. Learning to isolate these problems is useful for virtually any software development project.

## Maintainability, Readability, and Adaptability

I worked to make the project maintainable by using descriptive variable and method names, comments, and logical separation of functionality. The project code includes comments explaining the purpose of hardware components, configuration settings, state-machine behavior, and important sections of the application. The `ManagedDisplay` class is an example of separating reusable functionality from the main application logic.

The use of state machines also contributes to readability because the possible thermostat states and transitions are explicitly represented. This makes it easier to understand how the thermostat should respond to user input and temperature conditions.

The project is adaptable because the hardware components are accessed through software libraries rather than being implemented at the lowest hardware level. For example, the use of `gpiozero` provides an abstraction for buttons and LEDs, while the sensor and LCD libraries provide interfaces for their respective hardware. With additional refactoring, the system could be made even more adaptable by moving hardware configuration into a separate configuration file and separating the major system components into their own modules.

Overall, this project gave me practical experience building a complete embedded system rather than working with software in isolation. It demonstrated how software architecture, hardware interfaces, user interaction, and communication can be combined to solve a real-world problem.
