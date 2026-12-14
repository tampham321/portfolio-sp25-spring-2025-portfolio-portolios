---
layout: project
title: MAE 4272 Wind Turbine Design
description: Turbine blades design for small wind tunnels.
technologies: [Fusion360, Labview VI, MatLAB]
image: /assets/images/Screenshot 2026-12-14 at 12.06.25 AM.png
---

**Project Overview**

As part of a four-person engineering team, I designed on Fusion360 and experimentally tested a three-bladed horizontal-axis wind turbine blade with the objective of maximizing mechanical power output around 1,000 RPM. The project required balancing aerodynamic efficiency, structural integrity, manufacturing constraints, and the operating limitations of an existing wind tunnel assembly by making sure the dimensions were within limits.

**Design Process**

Our team selected the NACA 4412 airfoil based on previous experiments and modeled ten cross-sections along the blade span. We incorporated variable blade twist and chord taper to accommodate changes in relative airflow velocity, as tip speed increased as you go down the span, and direction from root to tip. These cross-sections were lofted into a continuous 3D CAD model in Fusion360. Prior to submitting for manufacturing, we performed structural calculations using Euler–Bernoulli beam theory to evaluate bending stresses and verify that the blades could withstand anticipated aerodynamic loads. In the end, we found that the blades had a factor of safety well over 50, however, our model does not take into account many engineering factors due to simplicity.

**Experimental Testing & Results**

We evaluated the fabricated blades in a wind tunnel using a torque brake and LabVIEW data acquisition. By varying wind speed and braking torque, we characterized the relationship between rotational speed, mechanical power, and aerodynamic efficiency. The turbine achieved a maximum recorded power output of 1.97 W, approaching the braking system’s continuous thermal 2 watt limit. Experimental results also demonstrated that optimizing around tip speed ratio would provide a more effective design approach than targeting a fixed rotational speed.

**My Contribution**

I contributed to the full wind turbine blade design, engineering calculations, and the slide presentation in lab section. My work focused on developing a set of coordinates that accounted for good wind turbine blade design: high pitch angle near the root to little/none at the tip, reducing the chord as span increases, and ensuring that engineering limits are met.

