---
layout: default
title: Titan Sea Drone (TIDE) - Stability and Control
---

# Titan Sea Drone (TIDE) — Stability and Control

**Senior Design Project · The University of Alabama · August 2026–Present**

**Role:** Stability and Control Lead  
**Team Size:** 7 Members  
**Status:** Preliminary Design Review Completed · Development in Progress  
**Planned Software and Hardware:** MATLAB, Simulink, ArduPilot, Holybro Pixhawk 6C Mini

[View Individual Stability and Control Report (PDF)](/TIDE_SC_EOS.pdf)

---

## Project Overview

TIDE is a four-rotor vertical takeoff and landing (VTOL) drone designed to explore the hydrocarbon seas of Titan, Saturn's largest moon. The vehicle is intended to fly through Titan's atmosphere, land and float on its seas, and collect liquid samples for scientific analysis.

The design uses battery-powered flight and a radioisotope thermoelectric generator (RTG) to recharge the batteries between flights.

Our team is also developing a scaled Earth demonstrator to evaluate the vehicle's flight characteristics, control system, and water takeoff and landing capabilities.

![TIDE Mission Profile](/TIDE_Mission.png)

*Figure 1. Proposed TIDE mission profile, including surface operations, takeoff, forward flight, descent, and landing. Source: Team Preliminary Design Review.*

### Key Mission Requirements

- Travel at least 10 km one way on a single battery charge.
- Perform vertical takeoffs and landings on Titan's hydrocarbon seas.
- Remain stable while floating on the surface.
- Collect and analyze at least one liquid sample and return composition data.

## My Contributions

As the Stability and Control Lead, I am responsible for developing the control system and evaluating the vehicle's stability throughout takeoff, hover, forward flight, descent, and landing.

My contributions during the first semester included:

- Developing the preliminary stability and control subsystem design.
- Establishing flight dynamics modeling requirements and identifying necessary inputs from other subsystem leads.
- Conducting a qualitative trade study between PID and LQR control.
- Calculating preliminary hover thrust requirements for the Earth demonstrator.
- Developing the proposed closed-loop control architecture.
- Establishing preliminary verification methods and identifying subsystem risks.
- Contributing to the team's Mission Concept Review and Preliminary Design Review.

## Preliminary Vehicle Design

Following an evaluation of single-rotor, four-rotor, and eight-rotor configurations, our team selected a quadcopter configuration with twin pontoons for flotation.

The preliminary Earth demonstrator specifications are summarized below.

| Parameter | Preliminary Specification |
|---|---|
| Rotor configuration | Quadcopter |
| Vehicle mass | 2.75 kg |
| Flotation system | Twin pontoons |
| Frame materials | Depron XPS and PLA |
| Flight controller | Holybro Pixhawk 6C Mini |
| Flight software | ArduPilot Copter |
| Battery | 6S LiPo |
| Estimated maximum thrust-to-weight ratio | 3.7:1 |
| Endurance requirement | 15 minutes |

## Preliminary Hover Analysis

I calculated the thrust required to maintain steady, level hover using the preliminary Earth demonstrator mass and an equal distribution of thrust among the four rotors.

Assuming a symmetric rotor configuration and a centered center of gravity, the total thrust must balance the vehicle's weight.

| Parameter | Calculated Value |
|---|---:|
| Vehicle mass | 2.75 kg |
| Gravitational acceleration | 9.81 m/s² |
| Total required hover thrust | 26.98 N |
| Required thrust per rotor | 6.74 N |
| Estimated percentage of maximum static thrust required | 27% |

The preliminary calculations indicate that the demonstrator should have additional thrust available for maneuvering and responding to disturbances.

Further analysis will determine how shifts in the center of gravity affect individual rotor thrust requirements and the available control authority.

## Controller Selection — PID vs. LQR

I conducted a qualitative trade study comparing proportional-integral-derivative (PID) control and linear-quadratic regulator (LQR) control for attitude and altitude stabilization.

| Criterion | PID | LQR |
|---|---|---|
| Development | Individual feedback-loop tuning | State-feedback gain design |
| Model dependency | Lower initial dependency | Requires an accurate state-space model |
| Coupled dynamics | Interactions between loops must be evaluated | Coupling represented in the vehicle model |
| Implementation | Existing ArduPilot functionality | Additional controller development |
| Actuator limitations | Saturation handling required | Actuator limits must be evaluated |

**PID was selected as the preliminary control approach** because it allows individual feedback loops to be tuned incrementally and is supported by ArduPilot's existing flight control software.

LQR remains an alternative for further evaluation as the vehicle's mass properties and flight dynamics become better defined.

## Control System Architecture

The Earth demonstrator will use a Holybro Pixhawk 6C Mini flight controller running ArduPilot Copter.

The proposed control system uses sensor feedback to estimate the vehicle's attitude and altitude. The controller compares these estimates with commanded values and adjusts the individual motor speeds to correct deviations.

<p align="center">
  <img src="/TIDE_Control.png" alt="Proposed TIDE closed-loop stability and control architecture" width="420">
</p>

*Figure 2. Proposed closed-loop stability and control architecture, adapted from the team Preliminary Design Review and presented in my individual end-of-semester report.*

The four rotors will provide control through:

- **Altitude:** Changes in total rotor thrust.
- **Roll:** Differential thrust across the left and right sides.
- **Pitch:** Differential thrust between the front and rear rotors.
- **Yaw:** Changes in the net reaction torque produced by the rotors.

I also investigated ArduPilot's AutoTune functionality as a potential method for refining controller gains once stable hover has been established.

## Modeling and Verification

I plan to develop a parameterized rigid-body flight dynamics model in MATLAB and Simulink. Separate environmental and vehicle parameters will be maintained for the Earth demonstrator and the Titan vehicle.

The planned analysis includes:

- Hover equilibrium and trim calculations.
- Linearization of the nonlinear equations of motion.
- State-space modeling and eigenvalue analysis.
- Controllability analysis.
- Center-of-gravity limits and control authority.
- Controller tracking accuracy, overshoot, and settling time.
- Actuator saturation and disturbance response.

Physical testing will progress through the following stages.

1. Bench testing and sensor calibration.
2. Restrained testing.
3. Low-altitude hover testing.
4. Free-flight testing.
5. Controlled water takeoffs and landings.

Flight data from the Earth demonstrator will be compared with simulation results to evaluate the accuracy of the model. Titan-specific simulations will account for differences in atmospheric density and gravitational acceleration.

## Project Milestones and Technical Reports

### Mission Concept Review — Fall 2026

Established the initial mission requirements, evaluated potential vehicle configurations, and identified the stability and control subsystem requirements.

[View Team Mission Concept Review (PDF)](/TIDE_MCR.pdf)

### Preliminary Design Review — Fall 2026

Established the preliminary vehicle configuration, evaluated controller alternatives, developed the proposed control architecture, and established preliminary verification methods.

[View Team Preliminary Design Review (PDF)](/TIDE_PDR.pdf)

### Individual End-of-Semester Report — December 2026

Documented my stability and control contributions, including controller selection, preliminary hover calculations, mathematical modeling, control architecture, verification planning, and risk assessment.

[View Individual Stability and Control Report (PDF)](/TIDE_SC_EOS.pdf)

## Next Steps — Spring 2027

My next phase of development will focus on completing the flight dynamics models, evaluating stability and controllability, establishing acceptable center-of-gravity limits, and implementing and tuning the control system.

I will also work with the structures and flotation leads to establish acceptable touchdown attitudes and descent rates for water landings.

Additional results, flight-test data, and controller response plots will be added as development progresses.

## Additional Project Documentation

- [Initial Stability and Control Design Plan](/titan-design-plan.pdf)
- [Preliminary Controller Trade Study](/titan-controller-trade-study.pdf)
- [Preliminary Risk Assessment Matrix](/risk-matrix.png)
- [Fall 2026 Development Schedule](/fall-gantt.png)
- [Spring 2027 Development Schedule](/spring-gantt.png)

---

[← Back to Portfolio](/)
