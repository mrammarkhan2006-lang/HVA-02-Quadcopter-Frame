# HVA-02 Quadcopter Frame

Structural design and validation of a custom 3D-printed PETG quadcopter airframe.

### Key Specs
- Design weight: 3 kg
- Printed frame mass: 613 g
- Measured total thrust (4 motors): 3.7 kg
- Material: PETG

### What was done
The frame was designed fully parametrically using Python and CadQuery, then analyzed in SolidWorks Simulation (linear static).

The following load cases were evaluated:
- Flight loads on the arms and lower deck
- Landing / impact loads on the legs and lower deck
- Stress and displacement on the standoffs

Results include stress distribution (von Mises), displacement, and factor of safety for the critical parts.

### Files in this repository
- Full engineering report (PDF) with all simulation results and discussion
- Assembly view of the frame

Feedback and suggestions for improvement are welcome.
