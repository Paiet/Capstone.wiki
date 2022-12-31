There are several different programming languages and tools that can be used to program ICS systems, including:

1.  Ladder logic: This is a graphical programming language commonly used in programmable logic controllers (PLCs), an ICS system. Ladder logic is based on electrically charged wires that can be either on or off and is used to create logical control circuits.

2.  Structured text: This is a high-level programming language similar to C or Pascal, often used to program PLCs and other ICS systems. Structured text is more flexible than ladder logic, allowing for more complex control logic to be implemented.

3.  Function block diagrams: This graphical programming language is used to program PLCs and other ICS systems. Function block diagrams are similar to ladder logic but are more flexible and allow for more complex control logic to be implemented.

4.  HMI software: HMI stands for "human-machine interface," It is software used to create the interface between the ICS system and the operator. HMI software displays the system's status and allows the operator to control and monitor the process.

[Here's](https://github.com/Paiet/Capstone/blob/master/Tempcheck.ld) an example of ladder logic. The code reads the current and desired temperature (setpoint) from sensors and then compares them. If the temperature is below the setpoint, it turns on the heater. If the temperature is at or above the setpoint, it turns off the heater. The status of the heater is then written to an output device.