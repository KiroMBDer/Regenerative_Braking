# Regenerative braking for a BLDC drive

Simulink model of a brushless motor drive connected to a battery, so that energy can flow back to the battery during braking.

## What is in the model
- Battery, MOSFET converter and three-phase bridge
- Motor with Hall sensor decoding and gate pulses
- Speed and current controllers
- Voltage controllers for charging and discharging

## Files
- `BLDC_Battery2.slx`: main model
- `BLDC_Battery_2018.slx`: second version, for MATLAB 2018

Needs MATLAB with Simulink and Simscape Electrical.
