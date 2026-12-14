---
layout: default
title: "Fluids and Heat Transfer Lab"
description: Fluids and Heat Transfer Lab
category: class
---


# Wind Turbine Blade Design & Validation
Cornell University | MAE 4272 – Fluids and Heat Transfer Laboratory | Fall 2026

My Role: Mechanical Design, CAD, Experimental Testing & Data Acquisition

Tools: Fusion 360, MATLAB, SLA 3D Printing, Wind Tunnel Testing

## Project Overview:

As part of a four-person engineering team, I helped design, manufacture, and experimentally validate a three-bladed horizontal-axis wind turbine. Our objective was to maximize mechanical power extraction at a wind speed of 4.78 m/s, determined from a prescribed Weibull wind distribution. The design required balancing aerodynamic efficiency, structural integrity, manufacturing feasibility, and mechanical limitations imposed by the testing equipment.

## Design Constraints:

- Maximum blade length	6.00 in
- Maximum axial depth	2.00 in
- Maximum operating speed	2,000 RPM
- Maximum shaft torque	3.5 N·cm
- Hub radius	1.00 in


## Aerodynamic Design & CAD Development: 

Our team developed a MATLAB-based blade-element model to evaluate 50 candidate rotational speeds between 200 and 2,500 RPM. We selected the NACA 4412 airfoil for its favorable lift-to-drag characteristics and thickness, which provided additional material for structural strength. Using Betz/Schmitz optimization, we calculated the optimal chord length and twist angle at 21 radial locations to maintain a consistent 7° angle of attack. I contributed directly to the development of the parametric blade geometry in Fusion 360, translating the aerodynamic calculations into a continuous lofted surface with an integrated hub attachment. We verified dimensional constraints and twist orientation before manufacturing the blades using stereolithography (SLA) 3D printing.

## Design Parameters: 

- Optimized rotational speed	951 RPM
- Predicted power output	3.57 W
- Tip-speed ratio	3.70
- Root chord length	67.1 mm
- Tip chord length	19.6 mm
- Root twist angle	44.6°
- Tip twist angle	3.2°
- Final axial depth	1.871 in


<div style="display:flex; gap:40px; justify-content:center; align-items:flex-start; margin:40px 0; flex-wrap:wrap;">

  <!-- Image 1 -->
  <div style="text-align:center; max-width:45%;">
    <img src="{{ '/assets/images/windturbine.png' | relative_url }}"
         style="max-width:100%; max-height:400px; height:auto; border-radius:12px; display:block; margin:0 auto;" />
    <p style="margin-top:10px; font-style:italic; color:#555;">
      Turbine Blade Design
    </p>
  </div>
  </div>

## Wind Tunnel Testing & Experimental Validation:

I assisted with the hands-on experimental testing and data acquisition in Cornell's Upson Hall wind tunnel. We evaluated turbine performance at wind speeds of 4, 5, and 6 m/s, using a Pitot-static tube to measure wind velocity, an optical tachometer to measure rotational speed, and a magnetic particle brake to apply controlled resistance. I helped take measurements and record experimental data as we incrementally increased the brake current until the rotor stalled. We analyzed 48 valid steady-state operating points to characterize shaft power, torque, power coefficient, and tip-speed ratio.

<div style="display:flex; gap:40px; justify-content:center; align-items:flex-start; margin:40px 0; flex-wrap:wrap;">

  <!-- Image 1 -->
  <div style="text-align:center; max-width:45%;">
    <img src="{{ '/assets/images/turbineintesting.png' | relative_url }}"
         style="max-width:100%; max-height:400px; height:auto; border-radius:12px; display:block; margin:0 auto;" />
    <p style="margin-top:10px; font-style:italic; color:#555;">
      Assembled turbine undergoing wind tunnel testing
    </p>
  </div>
  </div>

- Performance Metric	4 m/s Test	5 m/s Test
- Peak power output	0.36 W	1.12 W
- RPM at peak power	1,151	1,286
- Torque at peak power	0.30 N·cm	0.83 N·cm
- Power coefficient	9.4%	13.6%
- Tip-speed ratio at peak power	5.37	4.66

<div style="display:flex; gap:40px; justify-content:center; align-items:flex-start; margin:40px 0; flex-wrap:wrap;">

  <!-- Image 1 -->
  <div style="text-align:center; max-width:45%;">
    <img src="{{ '/assets/images/powervsspeed.png' | relative_url }}"
         style="max-width:100%; max-height:400px; height:auto; border-radius:12px; display:block; margin:0 auto;" />
    <p style="margin-top:10px; font-style:italic; color:#555;">
      Shaft Power versus Rotational Speed
    </p>
  </div>
  </div>


## Results, Failure Analysis & Design Improvements:

The turbine achieved a maximum measured power output of 1.12 W at 1,286 RPM. The discrepancy between predicted and experimental performance highlighted limitations in our aerodynamic model, including underestimated drag at low Reynolds numbers and neglected blade-tip losses. During an unloaded 6 m/s overspeed test, all three blades fractured at their roots shortly above 3,000 RPM, despite our initial structural model predicting a factor of safety of approximately 8.9 at the modeled runaway condition. The failure highlighted the importance of accounting for localized stress concentrations, dynamic loading, and additive manufacturing material properties. For a subsequent design iteration, I would incorporate larger root fillets, increase the thickness of the attachment transition, and perform localized stress analysis before manufacturing and retesting.
