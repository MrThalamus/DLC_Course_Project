# In-Out Track System using Digital Logic Circuits

## Overview

The **In-Out Track System** is an automated occupancy counting system designed using digital logic circuits. The system tracks the number of objects entering and exiting a facility using infrared sensors and digital components. It calculates the net occupancy count and displays the result in real-time using a BCD to seven-segment display.

The project demonstrates an efficient, low-cost solution for traffic monitoring and facility occupancy management using standard digital logic components.

## Authors

- MD. SAIKOT HOSSAIN
- MD SHAHRIAR LASKHER
- PROTTOY SARKER DIGANTO
- KHALED MD RAIHAN
- MORSHED ALAM
- SHEIKH RISALAT SANJAN

## Features

- Real-time automated entry and exit counting
- Tracks net occupancy inside a facility
- Uses digital logic-based counting mechanism
- Real-time visual output through a seven-segment display
- Low-cost implementation using commonly available components
- Supports sequential object detection and counting
- Potential for future scalability and remote monitoring integration

## Components Used

- Infrared Sensors
- D-Type Flip-Flops
- Decade Counter
- Subtractor Circuit
- BCD to Seven-Segment Display
- Digital Logic Gates

## Working Principle

The system uses infrared sensors to detect incoming and outgoing objects. The entry and exit signals are processed through D-type flip-flops and counters to maintain the count value.

A subtractor circuit calculates the difference between the total number of entries and exits to determine the current occupancy. The final count is converted into a display format using a BCD to seven-segment display for real-time monitoring.

## Simulation

A digital logic circuit simulation was developed to verify the functionality of the counting mechanism and subtractor logic. The simulation demonstrates correct object detection, sequential counting, and real-time display output.

## Performance

- Counting accuracy: Over 98%
- Supports sequential object handling
- Verified through hardware prototype and simulation testing

## Applications

- Building occupancy monitoring
- Traffic management systems
- Automated entrance tracking
- Room capacity monitoring
- Smart facility management

## Future Improvements

Future enhancements may include:
- Wireless connectivity for remote monitoring
- Cloud-based data storage
- Larger-scale multi-entry tracking
- Integration with IoT-based monitoring systems

## License

This project is developed for academic and educational purposes.
