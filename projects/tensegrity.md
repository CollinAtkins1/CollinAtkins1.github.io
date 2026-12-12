---
layout: default
title: Collapsible Tensegrity Structure
---

# Collapsible Tensegrity Structure

**AEM 351 — Aerospace Engineering Laboratory · The University of Alabama · Spring 2026**

**Team Size:** 6 Members  
**My Contributions:** Research, Material Procurement, Fabrication, and Technical Writing  
**Team Software:** SOLIDWORKS, SOLIDWORKS Simulation, MATLAB

[View Technical Report (PDF)](/Tensegrity_Report.pdf) · [View Project Presentation (PDF)](/Tensegrity_Slides.pdf)

---

## Project Overview

Our team designed, fabricated, and tested a collapsible six-strut helical tensegrity prism capable of supporting a five-pound applied load while maintaining static equilibrium.

Tensegrity structures achieve stability through a combination of isolated compression members and a continuous network of tensioned cables. This arrangement allows lightweight structures to distribute loads across multiple members while maintaining their geometry.

The project involved structural design, material selection, fabrication, finite element analysis, and experimental load testing.

![Assembled Tensegrity Structure](/Tensegrity_Final.png)

*Figure 1. Side and overhead views of the completed six-strut tensegrity structure.*

## Design Requirements

The structure was required to:

- Collapse to fit within a 150 × 150 × 150 mm storage volume.
- Expand beyond the specified storage dimensions.
- Remain assembled during deployment.
- Maintain static equilibrium on a flat surface.
- Support a minimum applied load of 5 lb.
- Prevent direct shear transfer between the acrylic struts.

## My Contributions

I assisted with researching tensegrity configurations and constructing the physical structure. I also sourced the eye screws and braided nylon paracord used to connect and tension the acrylic members.

During assembly, I helped construct the structure and establish the cord connections necessary to maintain its deployed geometry. I also wrote the abstract, formatted report sections, and made final edits for the final technical report.

## Structural Design and Fabrication

Our design was based on a three-strut helical tensegrity prism expanded into a six-strut configuration. The structure consisted of three inner and three outer acrylic members connected through a network of tensioned nylon cords.

| Component | Specification |
|---|---|
| Configuration | Six-strut helical prism |
| Compression members | Acrylic rods |
| Assembled strut length | 145 mm |
| Tension members | Braided nylon paracord |
| Connection hardware | 12 eye screws |
| Required load capacity | 5 lb |

Bowline knots secured the inner connections, while adjustable taut-line hitches allowed the team to modify cord tension and the position of the outer members.

![Tensegrity Structure CAD Model](/Tensegrity_CAD.png)

*Figure 2. SOLIDWORKS engineering drawing showing the final structure geometry and dimensions.*

## Structural Analysis

Our team used static equilibrium equations to determine the internal forces and stresses acting on the acrylic rods and nylon cords.

The structure's threefold symmetry simplified the analysis by allowing representative inner and outer members to be evaluated using force and moment equilibrium equations.

A finite element analysis (FEA) was also performed using SOLIDWORKS Simulation to predict structural stresses and vertical displacement under the required load.

The simulation incorporated:

- A total applied load of 5 lb distributed across the six struts.
- Roller/slider boundary conditions at the lower attachment points.
- A high-quality finite element mesh.
- Solid nylon material properties to approximate the tension members.

![Tensegrity Finite Element Analysis](/Tensegrity_FEA.png)

*Figure 3. SOLIDWORKS Simulation results showing stress distribution (left) and vertical displacement (right) under a 5 lb applied load.*

The analytical and finite element stress calculations produced a reported average relative error of 14.14%.

## Experimental Testing

A flat plate was placed across the top of the structure to distribute the applied load. Testing was conducted at 1, 3, and 5 lb.

Photographs were taken from two viewing angles at each load level. MATLAB image analysis was used to determine the vertical displacement of the individual structural members.

### Experimental Results

The following table compares the predicted and measured average vertical displacement at the maximum applied load of 5 lb.

| Measurement | FEA Prediction | Experimental |
|---|---:|---:|
| Inner rod displacement | −0.160 mm | −1.395 mm |
| Outer rod displacement | −1.309 mm | −5.524 mm |

The experimental structure experienced greater displacement than the finite element model predicted. The outer rods also exhibited a relatively large initial displacement during the first pound of loading.

Two likely contributors to this discrepancy were identified:

- The braided nylon cord was more compliant than the solid nylon material represented in the simulation.
- Inconsistent initial cord tension allowed the structure to settle during the first loading increment.

These results demonstrated the sensitivity of tensegrity structures to material properties and initial cable tension.

## Final Results

| Design Requirement | Result |
|---|---|
| Collapsible storage configuration | Met |
| Expanded load-bearing configuration | Met |
| Static equilibrium | Met |
| Support 5 lb applied load | Met |
| Maintain stability without structural failure | Met |

**The completed structure successfully supported the full 5 lb applied load while maintaining static equilibrium and meeting the required storage constraints.**

## Engineering Takeaways

One of the most important lessons from this project was the influence of cable tension on structural stiffness and stability. Small differences in cord tension significantly affected the structure's response to loading.

Potential improvements to the design include:

- Characterizing the mechanical properties of the braided nylon cord before simulation.
- Establishing a more consistent cable pretensioning procedure.
- Using a cutting jig to improve strut length consistency.
- Incorporating purpose-built end fittings to improve connection reliability.

The project also demonstrated the importance of experimental testing when evaluating the accuracy of computational structural models.

## Project Documentation

- [Final Technical Report (PDF)](/Tensegrity_Report.pdf)
- [Project Presentation (PDF)](/Tensegrity_Slides.pdf)

---

[← Back to Portfolio](/)
