There are several different programming languages and tools that can be used to program ICS systems, including:

1.  Ladder logic: This is a graphical programming language commonly used in programmable logic controllers (PLCs), an ICS system. Ladder logic is based on electrically charged wires that can be either on or off and is used to create logical control circuits.

2.  Structured text: This is a high-level programming language similar to C or Pascal, often used to program PLCs and other ICS systems. Structured text is more flexible than ladder logic, allowing for more complex control logic to be implemented.

3.  Function block diagrams: This graphical programming language is used to program PLCs and other ICS systems. Function block diagrams are similar to ladder logic but are more flexible and allow for more complex control logic to be implemented.

4.  HMI software: HMI stands for "human-machine interface," It is software used to create the interface between the ICS system and the operator. HMI software displays the system's status and allows the operator to control and monitor the process.

[Here's](https://github.com/Paiet/Capstone/blob/master/Tempcheck.ld) an example of ladder logic. The code reads the current and desired temperature (setpoint) from sensors and then compares them. If the temperature is below the setpoint, it turns on the heater. If the temperature is at or above the setpoint, it turns off the heater. The status of the heater is then written to an output device.

The code we provided is an example of ladder logic, a graphical programming language commonly used in programmable logic controllers (PLCs) and other industrial control systems (ICS). Ladder logic is based on electrically charged wires that can be either on or off and is used to create logical control circuits.

Ladder logic is not a traditional programming language like C or Python. Still, it is a way of representing control logic in a graphical format that is easy for people to understand. Ladder logic programs are typically created using specialized software tools for programming PLCs and other ICS systems.

In the example code that we provided, the `VAR` keyword is used to declare variables, the `READ_TEMPERATURE()` and `READ_SETPOINT()` functions are used to read the temperature and setpoint values from sensors, and the `IF` and `END_IF` keywords are used to create a conditional statement. The `WRITE_HEATER()` function is used to write the heater's status to an output device. These are all specific to ladder logic and are not part of any traditional programming language.

## Sources
- Wikimedia Foundation. (2022, December 23). Function block diagram. Wikipedia. Retrieved December 30, 2022, from https://en.wikipedia.org/wiki/Function_block_diagram#:~:text=The%20Function%20Block%20Diagram%20(FBD,to%20blocks%20by%20connection%20lines. 

- Wikimedia Foundation. (2022, November 30). Structured text. Wikipedia. Retrieved December 30, 2022, from https://en.wikipedia.org/wiki/Structured_text 

- Wikimedia Foundation. (2022, October 17). Ladder logic. Wikipedia. Retrieved December 30, 2022, from https://en.wikipedia.org/wiki/Ladder_logic 