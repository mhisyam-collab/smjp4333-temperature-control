# Room Temperature Control – SMJP4333 Sensor and Actuator System

Closed-loop room temperature control with fan actuator (Simulink, R2025b).

[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=mhisyam-collab/smjp4333-temperature-control&file=sensor_actuator_temperature_model.slx)

Click the button above to open and run the model in your browser. Sign in with your MathWorks account using your UTM email.

## Model
- Setpoint: 25 °C
- Controller: proportional gain Kp = 2
- Actuator: fan, saturated 0–100 %
- Plant: room dynamics 1/(10s + 1)
- Disturbance: +5 heat step at t = 5 s
- Simulation time: 30 s

Requires MATLAB/Simulink R2025b or later.
