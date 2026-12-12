---
layout: default
title: NACA 2412 Airfoil CFD Analysis
---

# NACA 2412 Airfoil CFD Analysis

**Individual Academic Project · The University of Alabama · Fall 2026**

**Course:** AEM 420  
**Tools:** ANSYS Fluent, ANSYS Meshing, Microsoft Excel, WebPlotDigitizer  
**Focus:** Computational Fluid Dynamics, Turbulence Modeling, Experimental Validation

<p>
  <a href="/AEM420_Final_Project.pdf" target="_blank" rel="noopener noreferrer">
    View Full Technical Report (PDF)
  </a>
</p>

## Project Overview

For my AEM 420 final project, I used ANSYS Fluent to investigate the aerodynamic performance of a NACA 2412 airfoil at a Reynolds number of approximately 3.0 × 10⁶.

My objective was to determine how accurately computational fluid dynamics (CFD) could predict lift, drag, and stall behavior by comparing simulation results with published wind-tunnel measurements from NACA Technical Report 824.

I also investigated how mesh resolution and turbulence model selection affected the accuracy of my results, particularly at higher angles of attack where flow separation became more significant.

## Computational Modeling and Mesh Development

I modeled a NACA 2412 airfoil with a chord length of 1.0 m inside a C-shaped computational domain extending 12 chord lengths beyond the airfoil.

I developed three meshes with different levels of refinement to evaluate how sensitive the calculated aerodynamic coefficients were to mesh resolution. Particular attention was given to the mesh near the airfoil surface to capture the development of the boundary layer.

![Near-wall computational mesh](/CFD_Mesh.png)

*Figure 1. Near-wall mesh refinement near the trailing edge of the NACA 2412 airfoil.*

The following table summarizes my mesh refinement study at an angle of attack of 0° using the Spalart–Allmaras turbulence model.

| Mesh | Total Nodes | Lift Coefficient | Drag Coefficient |
|---|---:|---:|---:|
| Coarse | 23,652 | 0.223802 | 0.009717 |
| Medium | 94,024 | 0.223543 | 0.009467 |
| Fine | 374,928 | 0.223717 | 0.009444 |

Refining the medium mesh to the fine mesh increased the lift coefficient by approximately 0.078% and decreased the drag coefficient by approximately 0.238%.

Since both changes were below my 2% criterion, I selected the medium mesh for the remaining simulations to reduce computational cost while maintaining similar results at the baseline condition.

## Aerodynamic Performance and Experimental Validation

I performed ten simulations using the Spalart–Allmaras (SA) turbulence model, varying the angle of attack from 0° to 18° in increments of 2°.

I digitized experimental lift and drag data from NACA Technical Report 824 using WebPlotDigitizer and compared the experimental measurements with my simulation results in Excel.

![Simulated and experimental lift curves](/CFD_Lift_Curve.png)

*Figure 2. Comparison of simulated and experimental lift coefficients for the NACA 2412 airfoil at a Reynolds number of approximately 3.0 × 10⁶.*

| Aerodynamic Parameter | CFD (SA) | Experiment |
|---|---:|---:|
| Lift-curve slope (per degree) | 0.10522 | 0.09865 |
| Maximum sampled lift coefficient | 1.6936 | 1.5859 |
| Angle at maximum sampled lift | 16° | 15.53° |
| Minimum sampled drag coefficient | 0.009467 | 0.006505 |

The simulation predicted a lift-curve slope approximately 6.7% higher than the experimental value. The angle of attack corresponding to maximum sampled lift differed by only 0.47°, which was smaller than the 2° increment used in my simulations.

However, the SA model overpredicted the minimum sampled drag coefficient by approximately 45.5% and underestimated the loss of lift following stall.

## Flow Visualization and Separation

I examined static-pressure contours, velocity-magnitude contours, streamlines, surface pressure coefficients, and dimensionless wall distances (y+) to better understand the flow around the airfoil.

At lower angles of attack, the airflow remained largely attached to the upper surface. As the angle of attack increased, the low-velocity region near the trailing edge expanded and the wake became wider.

![Velocity magnitude contours at 18 degrees](/CFD_Velocity.png)

*Figure 3. Velocity-magnitude contours at 18° using the Spalart–Allmaras turbulence model, showing a broad low-speed region over the aft upper surface and downstream wake.*

These changes were consistent with increased flow separation at higher angles of attack and helped explain the differences between the simulated and experimental aerodynamic performance.

## Turbulence Model Comparison

To investigate how turbulence modeling affected my results, I performed additional simulations using the k–ω Shear Stress Transport (SST) model at 0° and 18°.

Both turbulence models produced similar lift and drag coefficients at 0°. At 18°, their predictions differed considerably.

| Parameter at 18° | SA | SST |
|---|---:|---:|
| Lift coefficient | 1.6869 | 1.5379 |
| Drag coefficient | 0.05982 | 0.06669 |
| Lift prediction error | +30.25% | +18.75% |

The SST simulation continued to oscillate at 18°, so I averaged the aerodynamic coefficients over six complete oscillation cycles between iterations 647 and 742.

Compared with the SA model, the SST mean reduced the lift prediction error by 11.5 percentage points. Both models still overpredicted the experimental lift coefficient of 1.2951.

## Engineering Takeaways

One of the most important things I learned from this project was the difference between mesh convergence and experimental agreement. Even though further mesh refinement produced relatively small changes in the aerodynamic coefficients at 0°, significant differences remained between the computational and experimental results.

I also gained experience evaluating turbulence models, interpreting separated flow, monitoring numerical convergence, and identifying limitations in computational predictions.

Future improvements could include unsteady simulations near stall, additional mesh refinement studies at higher angles of attack, and investigating transition-sensitive turbulence models.

[← Back to Portfolio](/)
