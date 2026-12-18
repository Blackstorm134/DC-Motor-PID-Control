# DC-Motor-PID-Control
Python-based simulation of DC motor speed control using a PID controller, with mathematical modelling and performance visualization.
# DC Motor Speed Control Using PID Controller

## Project Overview
This project simulates the speed control of a DC motor using Python and a PID (Proportional–Integral–Derivative) controller.

The objective is to study DC motor behaviour, implement a mathematical motor model, and investigate how PID control can regulate motor speed.

## Objectives
- Develop a mathematical model of a DC motor.
- Simulate motor speed and armature current.
- Implement a closed-loop PID controller.
- Compare open-loop and closed-loop motor responses.
- Investigate the effect of changing PID gains.

## Technologies Used
- Python
- NumPy
- Matplotlib
- SciPy
- Google Colab

## Mathematical Model

Electrical equation:

V = L(di/dt) + Ri + Keω

Mechanical equation:

J(dω/dt) + bω = Kt i

Where:
- V = Input voltage
- R = Armature resistance
- L = Armature inductance
- i = Armature current
- Ke = Back EMF constant
- Kt = Torque constant
- J = Moment of inertia
- b = Friction coefficient
- ω = Angular velocity

## PID Controller

The controller uses three components:

- Proportional (P): Responds to current speed error.
- Integral (I): Accounts for accumulated error.
- Derivative (D): Responds to the rate of change of error.

The controller adjusts motor input voltage to move the motor towards the desired speed.

## Motor Parameters

| Parameter | Value |
|---|---:|
| Armature Resistance | 2 Ω |
| Armature Inductance | 0.5 H |
| Torque Constant | 0.1 Nm/A |
| Back EMF Constant | 0.1 V/(rad/s) |
| Moment of Inertia | 0.02 kg·m² |
| Friction Coefficient | 0.2 Nm·s/rad |

## Project Implementation
1. Imported the required Python libraries.
2. Defined the DC motor mathematical model.
3. Simulated open-loop motor behaviour.
4. Implemented a PID controller.
5. Simulated closed-loop motor behaviour.
6. Compared different PID gain settings.
7. Generated performance graphs.

## Results
The project generates graphs showing:
- Motor speed response.
- Armature current response.
- PID-controlled speed response.
- Controller output voltage.
- Comparison of original and modified PID settings.

## Future Improvements
- Implement more advanced PID tuning methods.
- Study the effects of external load disturbances.
- Investigate motor performance under different operating conditions.
- Extend the simulation towards real-time hardware implementation.

## Author
Mechatronics Engineering Student

**Project Type:** Control Systems / Simulation  
**Status:** Initial simulation completed; further validation and tuning in progress.
