---
layout: project
title: Wind Turbine Blade Design
description: Fluids and Heat Transfer Lab Final Report
technologies: [CAD, LabVIEW, Wind Tunnel Testing, Aerodynamic Modelling]
image: /assets/images/naca-6412.png
---

As part of my Fluids and Heat Transfer Laboratory course, my team was tasked with designing a small wind turbine blade to improve mechanical power extraction under a prescribed wind velocity distribution. Using a Weibull probability distribution, we identified 4.78 m/s as the most probable wind speed and designed our blade around this operating condition while satisfying the geometric, manufacturing, and rotational speed constraints of the wind tunnel.

<figure style="text-align: center;">
  <img src="{{ '/assets/images/weibull.png' | relative_url }}"
       alt="Weibull Probability Distribution of Wind Velocity"
       style="width: 80%;">
  <figcaption>
    Figure 1. The Weibull probability distribution of the wind velocity with the peak at 4.78 m/s.
  </figcaption>
</figure>

Drawing upon previous laboratory experiments, we selected an existing blade geometry with favorable taper, twist, and camber characteristics as the foundation of our design. To investigate the influence of airfoil camber on power production, we replaced the original NACA 4412 airfoil with a NACA 6412 profile, increasing the maximum camber while maintaining the remaining geometric characteristics. Our design decision was supported by lift-to-drag ratio comparisons and blade element momentum theory, which established the relationship between aerodynamic forces, torque, and mechanical power output.

<figure style="text-align: center;">
  <img src="{{ '/assets/images/cad-comparison.png' | relative_url }}"
       alt="Wind turbine CAD model"
       style="width: 80%;">
  <figcaption>
    Figure 2. Comparison between the NACA 6412 blade (left) and the NACA 4412 blade (right).
  </figcaption>
</figure>

The fabricated blades were tested in the Big Blue wind tunnel at wind speeds ranging from 3 to 6 m/s. Using LabVIEW, we collected and analyzed power curves by varying the braking torque applied to the rotor. Compared to the original blade, our design demonstrated a 5.3% increase in maximum measured power and a 118% increase in the measured rotational speed range at comparable wind speeds. However, differences in testing conditions and fluctuations in wind velocity limited our ability to attribute these improvements solely to increased camber.

<figure style="text-align: center;">
  <img src="{{ '/assets/images/power-curve-comparison.png' | relative_url }}"
       alt="Power Curves of NACA 6412 and NACA 4412"
       style="width: 80%;">
  <figcaption>
    Figure 3. Comparison between the NACA 6412 blade and the NACA 4412 blade's power curves at a similar wind speed.
  </figcaption>
</figure>

My individual contributions included blade design, aerodynamic calculations, and loading calculations. Through this project, I gained hands-on experience applying aerodynamic theory to engineering design, conducting experimental performance assessments, and critically evaluating the relationship between theoretical predictions and experimental results.