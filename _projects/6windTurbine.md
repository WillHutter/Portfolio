---
layout: project
title: Small Wind Turbine Blade Design, MAE 4272
description: Designed, 3D printed, and wind tunnel tested a three-bladed wind turbine rotor targeting maximum power near 1,000 RPM
technologies: Fusion 360, SLA 3D Printing, Wind Tunnel Testing, LabVIEW, Aerodynamics, Data Analysis
---

*Group 124 · Ethan Hernandez, Will Hutter, Thomas Shegogue, Tam Pham · MAE 4272 Fluids and Heat Transfer Laboratory, Cornell University · Fall 2026*

## Executive Summary

We designed, fabricated, and tested a three-bladed wind turbine that maximizes mechanical power near 1,000 revolutions per minute. The rotor had multiple constraints it had to meet: fit inside the existing wind tunnel hub, clear the nacelle after each revolution, and stay under the limits of the torque brake. The highest power our team recorded was approximately 1.97 W at a wind speed of 6.85 m/s, just under the brake's 2 W continuous rating.

The NACA 4412 airfoil was selected and divided into ten stations along the span of the blade. A slight taper was added, but there was still chord near the tip. In addition, there was a gradual decrease in pitch angle to accommodate the change in relative flow direction from the root to the tip. Once we had these ten stations with their unique angles and chord sizes, we lofted the sections in CAD and checked the resulting geometry for clearance and bending stress before printing the blades.

In the wind tunnel, we varied brake torque at different wind speeds and calculated shaft power from torque and rotational speed. At a nominal wind speed of 7 m/s, the rotor produced about 1.6 W at 1,000 RPM. The power curve peaked at approximately 1.7 W near 900 RPM. Our chosen speed gave near-peak performance in that run, and peak performance at our spec would occur between wind speeds of 6 and 7 m/s.

The power coefficient reached approximately 0.13 in the 6 m/s run, exceeding our initial estimate of 0.075. The brake's 2 W continuous rating kept us from establishing the rotor's maximum sustained output, so we had to stop testing at 7 m/s. For a second iteration, we would select a target tip speed ratio and adjust rotational speed with wind speed, and find a better way to optimize pitch angle and chord distribution along the blade. Our initial design followed basic wind turbine design principles: no pitch angle at the tip and a tapered chord to minimize stress.

## Context, Objectives, and Design Constraints

### Design Context

The wind tunnel supplied the airflow, and an adjustable brake applied torque to the turbine shaft. With little braking applied, the rotor spins rapidly while delivering little torque. Since power is torque times angular velocity, we needed to find the setting that maximizes that product. The design goal was to sustain enough torque near 1,000 RPM to do this.

The blade geometry influenced this balance along its entire span. At a given speed, a section near the tip travels faster than a section near the hub, so the relative wind approaches at different angles along the blade. This variation motivated the use of twist to match the change in optimal angle, within the space available between the rotor and the nacelle.

![Wind turbine velocity triangle]({{ "/assets/images/WT_Velocity_Triangle.png" | relative_url }}){: style="max-width:400px; display:block; margin:0 auto;"}

*Fig 1. Wind Turbine Velocities. Moving toward the tip of the blade, ωr grows, causing U<sub>eff</sub> to flatten and reducing the need for a high pitch angle.*

### Performance Objectives

To assess whether we had chosen an effective design speed, we compared the power at 1,000 RPM with the highest power measured at the same wind speed. Comparing points within each run isolated the effect of changing the brake load from the increase in available power that comes with higher wind speed. We also evaluated our preliminary assumption of a constant power coefficient of 0.075. The power coefficient is the fraction of the wind power passing through the rotor's area that the rotor captures. We compared it across operating points using the tip speed ratio (blade tip speed over incoming wind speed). Increasing the wind speed lowers the tip speed ratio even when shaft speed stays the same.

### Geometric and Structural Constraints

The course specifications limited the blade length to 6 inches from root to tip, excluding the attachment piece. Our Fusion 360 model measured 5.40 inches over this span. To prevent contact with the nacelle, the distance from the wind-facing surface to the blade's furthest downstream point had to stay under 2 inches. The design occupied 1.20 inches, leaving plenty of room. Each blade also required an attachment piece matching the geometry given by the course so the rotor could be assembled. More work could have been done on this part, since a substantial amount of clay was needed to keep the snap-fit attachment in place.

Only one blade was available for testing due to time constraints, so we had to make sure it would not fail once the wind tunnel started. At the 8 m/s design check, the static model predicted a stress of 0.159 MPa, well below the 55 MPa strength used for Accura 25. This calculation only covered steady aerodynamic loading and left fatigue under repeated loading unverified. The model was very simplified, so we expected a high safety factor.

### Brake Operating Limits

The B5Z brake data sheet specifies a maximum torque of 3.5 N·cm, a maximum speed of 3,500 RPM, and a continuous heat dissipation limit of 2 W. At 1,000 RPM (104.7 rad/s), the continuous limit corresponds to a torque of 1.91 N·cm. Applying the full rated torque at that speed would dissipate 3.67 W. Heat dissipation was therefore the tighter constraint on sustained testing, which we did not originally expect to become a major factor.

## Performance Assessment and Approach

### Main Goal

The main objective was to experimentally evaluate mechanical power across a range of wind velocities and rotational speeds, and to determine whether the turbine achieved maximum power at the intended operating speed of 1,000 RPM. We compared these results to theoretical predictions to check whether our aerodynamic assumptions held up.

### Process and Analysis Procedure

Three manufactured blades were mounted onto the wind turbine hub. A zero wind speed voltage measurement was recorded to establish a baseline for velocity. For each selected wind velocity, we incrementally increased the brake torque, decreasing the rotational speed until the rotor stalled. Measurements were collected in LabVIEW and exported to CSV for post-processing.

From this data we developed three main performance plots:

- **Mechanical power vs. rotational speed** to check whether the 1,000 RPM design objective was met
- **Experimental maximum power vs. wind velocity** to check whether the theoretical predictions were accurate
- **Power coefficient vs. tip speed ratio** to identify which operating conditions gave the best aerodynamic efficiency and guide future designs

## Results and Discussion

### Experimental Power Output

- Maximum measured power: 1.97 W at 6.85 m/s, just under the brake's 2 W continuous rating
- Power increased consistently with wind speed, peaking at about 0.38 W at 5 m/s, 0.75 W at 6 m/s, and 1.7 W at 7 m/s (Fig 2)
- At 5 and 6 m/s, power was still rising when the blade stalled near 750 RPM, so the true peak at those speeds wasn't captured

![RPM vs power curve]({{ "/assets/images/WT_Power_vs_RPM.png" | relative_url }})

*Fig 2. RPM vs Power. Measured mechanical power at nominal wind speeds of 5, 6, and 7 m/s.*

### Design Speed Evaluation

- At 7 m/s the rotor produced about 1.6 W at 1,000 RPM, about 94% of that run's peak of 1.7 W near 900 RPM
- At 5 and 6 m/s, 1,000 RPM gave only about 65 to 75% of the maximum power. The design speed was near optimal only at the highest wind speed, which shows that the best RPM shifts with wind speed

### Comparison to Predicted Performance

- Using C<sub>p</sub> = 0.075, we predicted 1.26 W at 6.85 m/s
- The measured 1.97 W beat this by about 56%, and three of the four runs exceeded the prediction (Fig 3)
- Because our estimate was conservative, the brake's 2 W limit was reached sooner than expected, so we had to stop testing at 7 m/s instead of 8 m/s

![Experimental vs theoretical power]({{ "/assets/images/WT_Power_vs_Wind.png" | relative_url }})

*Fig 3. Experimental vs Theoretical Power. Maximum measured power for each run compared with the theoretical power predicted using C<sub>p</sub> = 0.075. The gap shows that the power coefficient is not constant.*

### Power Coefficient and Tip Speed Ratio

- C<sub>p</sub> was not constant. It peaked at about 0.13 near a TSR of 3 to 4 in the 6 m/s run and dropped toward zero as TSR increased in every run (Fig 4)
- The 5 m/s run never passed about 0.065, likely because of a lower Reynolds number

![Tip speed ratio vs power coefficient]({{ "/assets/images/WT_Cp_vs_TSR.png" | relative_url }})

*Fig 4. Tip Speed Ratio vs Power Coefficient for each run.*

### Performance Over the Weibull Distribution

One of our design criteria was to maximize power for a Weibull wind distribution with k = 5 and c = 5. Because extractable power scales with the cube of wind speed, we calculated the energy-weighted wind speed for this distribution:

U<sub>energy-weighted</sub> = c · [Γ(1 + 3/k)]<sup>1/3</sup> ≈ 4.8 m/s

This falls closest to our 5 m/s run, which was our weakest. C<sub>p</sub> stayed below 0.075, and 1,000 RPM captured only about 75% of the available maximum power. The blade performed best between 6 and 7 m/s, above where most of the wind energy in this distribution falls. While the design maximized peak power, it did not fully meet the Weibull objective.

### Structural Behavior

The blade showed no structural failure or visible deformation during testing, consistent with the static estimate of 0.159 MPa, well under the 55 MPa strength of Accura 25.

### Unexpected Findings

- Experimental power exceeded predictions in most runs
- The two runs near 7 m/s differed by about 0.3 W despite nearly identical wind speeds, which points to repeatability issues
- The brake's thermal limit, not the blade, was the constraint that ended testing

### Strengths of the Design

- All geometric and structural constraints were satisfied
- The blade produced close to the brake's maximum rated power
- 1,000 RPM was near optimal at the wind speed where peak power was produced

### Challenges

- Optimizing around a fixed RPM did not hold up across wind speeds
- Best performance occurred above the Weibull energy-weighted wind speed of about 4.8 m/s
- Peak C<sub>p</sub> of about 0.13 is low compared to the Betz limit of 0.593

### Recommendations for a Second Iteration

- Design around a target TSR of about 3 at the energy-weighted wind speed of 4.8 m/s instead of a fixed RPM
- Use blade element momentum theory (BEMT) to set the pitch and chord at each station for that TSR, instead of the velocity triangle approach used in this design
- Repeat runs at each wind speed and adjust RPM with wind speed during testing
- Redesign the attachment piece for a tighter snap fit so clay is not needed to hold the blade in place

## Conclusion

We designed, built, and tested a wind turbine blade that met every geometric and structural constraint and produced 1.97 W at 6.85 m/s, just under the brake's 2 W limit. It beat our predicted power in most runs, with a peak C<sub>p</sub> of about 0.13. However, the blade performed best above the Weibull energy-weighted wind speed of about 4.8 m/s, so it did not fully meet the Weibull objective.

The biggest lesson was that we optimized around the wrong variable. A fixed 1,000 RPM was near optimal only at the highest wind speed, while performance really depends on tip speed ratio. Future designs will target a TSR near 3 at the energy-weighted wind speed.
