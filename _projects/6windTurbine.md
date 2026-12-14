---
layout: project
title: Wind Turbine Blade Design, MAE 4272
description: Designed, 3D printed, and wind tunnel tested a three-bladed small wind turbine rotor, producing 1.97 W at 6.85 m/s
technologies: Fusion 360, SLA 3D Printing, Wind Tunnel Testing, LabVIEW, Aerodynamics, Data Analysis
---

*Team project · MAE 4272 Fluids and Heat Transfer Laboratory, Cornell University · Fall 2026*
*Team: Ethan Hernandez, Will Hutter, Thomas Shegogue, Tam Pham*

### Project Overview

Our team was asked to design, 3D print, and wind tunnel test a three-bladed rotor for a small wind turbine, with the goal of maximizing mechanical power near 1,000 RPM. The blades had to fit a 6 inch span, clear the turbine nacelle by staying within 2 inches of depth, attach to a standard hub, and survive testing without failure. The rotor was loaded by an adjustable brake rated for 2 W of continuous heat dissipation, which set the upper limit on how much power could be measured.

### Design Process

We used a NACA 4412 airfoil and split the blade into ten stations from root to tip. At each station, a velocity triangle (blade speed ωr vs. incoming wind) set the local pitch angle, so the blade twists from a steep angle near the hub to nearly flat at the tip. The chord was tapered toward the tip to reduce bending stress while keeping enough area to produce torque. The ten sections were lofted into a solid blade in Fusion 360 and checked for nacelle clearance (1.20 in of the 2 in allowed) and static bending stress (0.159 MPa against the 55 MPa strength of the Accura 25 resin) before being SLA printed.

### Testing Summary

The rotor was tested in a wind tunnel at nominal wind speeds of 5, 6, and 7 m/s. At each speed, brake torque was increased in steps until the rotor stalled, and torque and RPM were logged in LabVIEW to calculate shaft power. The data was used to build power vs. RPM curves, compare measured power to a constant power coefficient (C<sub>p</sub>) prediction, and plot C<sub>p</sub> against tip speed ratio (TSR).

The rotor produced a maximum of **1.97 W at 6.85 m/s**, about 56% more than predicted and right at the brake's 2 W limit, which ended testing before 8 m/s. At 7 m/s, 1,000 RPM delivered about 94% of peak power, but at lower wind speeds the best RPM shifted lower. C<sub>p</sub> peaked at about 0.13 near a TSR of 3 to 4. The main takeaway was that performance depends on tip speed ratio, not a fixed RPM, so a second iteration would design around a target TSR of about 3 using blade element momentum theory.

![RPM vs power curve]({{ "/assets/images/WT_Power_vs_RPM.png" | relative_url }})

*Measured shaft power vs. rotor speed at 5, 6, and 7 m/s. At 7 m/s, power peaks near 900 RPM, close to the 1,000 RPM design target.*

![Tip speed ratio vs power coefficient]({{ "/assets/images/WT_Cp_vs_TSR.png" | relative_url }})

*Power coefficient vs. tip speed ratio for each run, showing peak efficiency near a TSR of 3 to 4.*

### My Contribution

- **Blade CAD geometry:** built the station-by-station blade geometry in Fusion 360 and lofted it into the final printed part
- **Experiment design and execution:** planned the wind tunnel test procedure and ran the brake torque sweeps at each wind speed
- **Data analysis:** processed the LabVIEW data into power, C<sub>p</sub>, and TSR results and compared them to predicted performance
