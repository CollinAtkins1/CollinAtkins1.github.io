---
layout: default
title: Lightweight Cantilever Beam Design and Testing
---

# Lightweight Cantilever Beam Design and Testing

**Team Engineering Project · The University of Alabama · Fall 2026**

**Team Size:** Four Members  
**My Contributions:** Design Evaluation, Material Selection, Fabrication, Experimental Testing, Project Planning, and Technical Reporting  
**Focus:** Structural Design, Manufacturing, Beam Theory, and Experimental Analysis

<p>
  <a href="/Beam_Design_Report.pdf" target="_blank" rel="noopener noreferrer">
    View Technical Report (PDF)
  </a>
</p>

## Project Overview

For this project, my team and I designed, fabricated, and tested a lightweight cantilever beam capable of supporting a 5 lb load while meeting dimensional and structural performance requirements.

Our primary objective was to maximize the beam's load-to-weight ratio while minimizing vertical deflection, twisting, and permanent deformation.

After our initial prototype failed during fabrication, we revised our material selection and manufactured a replacement using poplar wood. Our final beam weighed 81 g, supported the full 5 lb load, and achieved Tier 1 classification.

![Finished poplar cantilever beam](/Beam_Final.jpeg)

*Figure 1. Final hollow, tapered poplar beam following experimental load testing.*

## Engineering Design Requirements

The beam was required to satisfy the following design and performance constraints.

| Design Parameter | Requirement |
|---|---:|
| Applied Load | 5 lb |
| Overhang Length | 13 ± 0.125 in |
| Maximum Clearance Tube Diameter | 2 in |
| Maximum Vertical Deflection | 0.500 in |
| Maximum Twist | 3° |
| Maximum Permanent Deformation | 0.030 in |

Additional requirements limited our material selection to wood and 3D-printed polymers and restricted assembly methods to adhesive bonding.

The scoring system also offered a 25% bonus for incorporating both materials, provided each accounted for at least 20% of the total beam mass.

## My Contributions

Throughout this project, I contributed to the design, manufacturing, testing, and documentation of the beam.

My individual responsibilities included:

- Evaluating potential beam configurations and material selections.
- Developing the project Gantt chart and work breakdown structure.
- Assisting with the fabrication and assembly of both beam prototypes.
- Inspecting the beam and contributing to design revisions.
- Conducting experimental load testing with my team.
- Analyzing experimental deflection and rotation measurements.
- Reviewing and formatting the final technical report.

## Structural Design and Analysis

During the conceptual design phase, our team considered several structural configurations, including solid rectangular beams, I-beams, truss structures, and hollow box beams.

We ultimately selected a hollow, tapered box beam to provide bending and torsional stiffness while minimizing unnecessary material.

For a cantilever beam subjected to a concentrated load, the maximum bending moment occurs at the fixed support. With a 5 lb load applied 12 in from the support, the maximum bending moment was:

**M = Pa = (5 lb)(12 in) = 60 lb·in**

Since the bending moment decreases toward the loading point, we designed the beam with a greater cross-sectional depth near the fixed support and gradually reduced its depth toward the free end.

The hollow cross section also allowed us to remove material near the neutral axis while maintaining material farther from it, where it contributes more significantly to bending stiffness.

![Dimensioned schematic of the tapered poplar beam](/Beam_Schematic.png)

*Figure 2. Dimensioned schematic showing the side, bottom, and top views of the tapered poplar beam.*

Our structural analysis was based on Euler–Bernoulli beam theory, accounting for the variation in the second moment of area along the tapered section.

## Prototype Failure and Redesign

Our original design incorporated balsa wood and 3D-printed polylactic acid (PLA) inserts. We selected balsa wood for its low density and intended to use the PLA components to reinforce areas susceptible to localized damage.

However, during fabrication, the balsa wood proved too fragile to withstand the applied clamping forces.

Following the failure of our initial prototype, we retained the tapered box geometry and replaced the balsa wood with poplar. The increased strength of the poplar allowed us to eliminate the PLA inserts.

Although this change eliminated our eligibility for the 25% scoring bonus, it improved the durability of the beam during fabrication.

To compensate for the increased density of poplar, we reduced the beam's mass by sanding the walls from an initial assembled mass of 109 g to a final mass of 81 g.

| Parameter | Result |
|---|---:|
| Initial Poplar Beam Mass | 109 g |
| Final Poplar Beam Mass | 81 g |
| Mass Removed | 28 g |
| Percentage Mass Reduction | 25.7% |

## Experimental Testing

The completed beam was secured to a mounting plate using a C-clamp. Loads were applied incrementally using a weight tray, and vertical deflection and rotation were recorded at each loading condition.

After reaching the maximum applied load of 5 lb, the beam was unloaded to determine its permanent deformation.

| Applied Load (lb) | Vertical Deflection (in) | Measured Twist (°) |
|---:|---:|---:|
| 1 | 0.020 | 0 |
| 2 | 0.042 | 0 |
| 3 | 0.066 | 0 |
| 4 | 0.091 | 0 |
| 5 | 0.119 | 0 |
| Unloaded | 0.014 | 0 |

The experimental measurements followed a nearly linear load-deflection relationship, consistent with the expected behavior of a cantilever beam under small deflections.

The slight increase in deflection per additional pound at higher loads may have resulted from localized deformation or movement at the clamped support.

## Final Results

Our final design satisfied all specified dimensional and structural performance requirements.

| Performance Parameter | Allowable Limit | Experimental Result |
|---|---:|---:|
| Vertical Deflection | 0.500 in | 0.119 in |
| Twist | 3° | 0° measured |
| Permanent Deformation | 0.030 in | 0.014 in |

At the maximum applied load, the beam's vertical deflection was 76.2% below the allowable limit, while its permanent deformation was approximately 53.3% below the allowable limit.

No measurable twisting was recorded throughout the loading process.

**Final Performance Summary**

- Final beam mass of 81 g.
- Successfully supported a 5 lb load.
- Supported approximately 28 times its own weight.
- Achieved a figure of merit of 27.9.
- Satisfied all engineering design requirements.
- Earned Tier 1 classification.

## Engineering Takeaways

One of the most valuable aspects of this project was experiencing how manufacturing considerations can influence an engineering design. Although our initial material selection offered advantages in terms of weight and scoring potential, the prototype was unable to withstand the forces encountered during assembly.

Redesigning the beam gave me experience balancing structural performance, material properties, manufacturability, and weight reduction.

If I were to repeat this project, I would perform additional material testing before fabrication and develop a quantitative deflection model using the measured dimensions of the finished beam. I would then compare the predicted and experimental deflections to evaluate the accuracy of the structural model.

[← Back to Portfolio](/)
