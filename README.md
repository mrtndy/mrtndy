# Mert Aydin

Control & Automation Engineer at Komatsu Mining, based in Bowral, NSW, Australia.

Integration testing and commissioning of machine control systems on real hardware, with a background in robotics research (three publications) and ongoing side projects in motor control.

At work I test, commission, and troubleshoot control systems on underground mining machinery: PLC-based platforms, distributed I/O, and safety-related control functions, tied together over EtherNet/IP, TCP/IP, and CAN bus. I build the test tooling and validation workflows around them in C, C++, and Python.

Before that I built autonomous robots and soft robotic systems as a research assistant at the University of Wollongong (2019 to 2023). Studying for a Master of Science in Computer Science at Georgia Tech (OMSCS), online, first term Fall 2026.

## Projects

- [GIM6010-48 Motor Calibration Tool](https://github.com/mrtndy/Steadywin-GIM6010-48-Calibration-Tool): desktop tool for calibrating and tuning GIM6010-48 gear motors over RS485 and CAN bus (MIT-mode impedance control), with guided PI tuning, step-response tests, live telemetry plotting, and an emergency stop across both interfaces
- DAMIAO Motor CAN Tools: Python command-line tools for configuring, testing, and characterising DAMIAO DM-J4310P joint motors over CAN bus, with motion tests, a live telemetry dashboard, and auto-tuning. Bench characterisation of two motors measured Coulomb friction, rotor inertia, and a command-to-torque delay of 10.8 to 16.0 ms
- [Cycloidal Reducer Design Tool](https://github.com/mrtndy/Cycloidal-Reducer-Design-Tool): browser-based parametric cycloidal drive designer with a live mesh visualizer, curvature and pressure-angle checks, and DXF export for manufacturing

## In progress

- Wheel-Legged Robot Testbed (in build): two-wheeled robot with five-bar legs, driven by six GIM6010-8 gear motors, four in the legs and two in the wheels. A first version was printed and assembled; the current redesign, made to be faster to assemble and modify, is being printed now, with bench testing next
- 7-Axis Robot Arm (in design): 610 mm reach on seven DAMIAO joint motors, with one 3D-printed bone per link. Complete in CAD (47 parts) and collision-checked in Fusion. Calculated payload in any posture: 1.5 kg at rated motor torque, 5.8 kg at peak. Nothing is printed yet; printing and bench testing next. [3D payload and sag map](https://mrtndy.github.io/arm-payload.html)
- Teensy 4.1 Controller Platform (in progress): configurable controller base on the Teensy 4.1. Firmware base built and running; Ethernet, CAN, CAN FD and USB interfaces in design

## Publications

- Aydin, M. et al. [Novel Soft Haptic Biofeedback: Pilot Study on Postural Balance and Proprioception](https://doi.org/10.3390/s22103779). *Sensors* 2022, 22, 3779.
- Aydin, M. et al. [Variable Stiffness Improves Safety and Performance in Soft Robotics](https://doi.org/10.1109/ICM54990.2023.10102076). In Proc. IEEE International Conference on Mechatronics (ICM), 2023. [arXiv 2302.02534](https://arxiv.org/abs/2302.02534)
- Beldek, C.; Cunningham, J.; Aydin, M.; et al. [Sensing-based Robustness Challenges in Agricultural Robotic Harvesting](https://doi.org/10.1109/ICM62621.2025.10934824). In Proc. IEEE International Conference on Mechatronics (ICM), 2025.

## Links

- CV: [mrtndy.github.io](https://mrtndy.github.io)
- LinkedIn: [linkedin.com/in/mert-aydin-au](https://www.linkedin.com/in/mert-aydin-au)
- Email: mrtndy@outlook.com
