# 2DOF-Flutter-Analysis
A 2-DOF pitch-plunge aeroelastic flutter analysis using MATLAB and Simulink.
This project implements a classical two degree of freedom aeroelastic flutter model for a wing section that can pitch and plunge. The model captures the coupled structural dynamics of the wing under quasi-steady aerodynamic forcing and identifies the airspeed beyond which oscillations become unstable, called as the critical flutter speed.
## Background
Flutter is an aeroelastic instability where aerodynamic forces couple with structural vibration modes, which causes the oscillations to grow beyond a critical airspeed. In this model, pitch and plunge motions are coupled through the static moment term S, which represents the offset between the wing's center of mass and its elastic axis. The inertial coupling is the fundamental mechanism driving classical binary flutter.
## Parameters
Mass m= 10kg| Moment of inertia I_a= 0.5kg.m^2| Plunge Stifness k_h= 1000N/m| Pitch Stiffness k_theta= 50N.m/rad| Static moment S= 0.5kg.m| Air density rho= 1.225kg/m^3.
## Methodology
Two Independent analysis methods were used to identify flutter speed. 
Method one: Time-Domain simuation on simulink. The equations of motion were implemented as a Simulink Block diagram. Airspeed was swept from 1 to 10 m/s. Flutter onset as identified as transition to growing oscillations to an intial pitch disturbance.
Method two: MATLAB Eigenvalue Analysis. The second order equations were reformulated as a first order state-space system. The 4x4 system matrix was assembled from structural and aerodynamic mass, damping and stiffness matrices. Flutter speed was identified as the airspeed at which the real part of the leading eigenvalue crosses zero.
## Results
Flutter speed is identified at 4.4m/s by both methods.
## Tools
Simulink, MATLAB, Eigenvalue analysis, quasi-steady aerodynamic modelling.
