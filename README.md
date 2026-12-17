# Twin-Engine Business Jet | OpenVSP

**Sanjay S. · B.Tech Aerospace Engineering · December 2026**

![Aircraft and trailing wake](05_Aerodynamic_Visualisations/03_Wake_Isometric.png)

## Overview
An independent conceptual design mini-project exploring a low-wing, swept-wing business jet with a T-tail and rear-mounted nacelles. The focus is parametric geometry, preliminary steady aerodynamic simulation, and critical assessment of solver outputs, not a flight-ready design.

## Tools and method
- OpenVSP 3.57.1 and VSPAERO Viewer 6.4.0.
- Nominal 15 m fuselage, 16 m wingspan, 25° leading-edge sweep, 5° dihedral; NACA 2412 main wing and NACA 0012 tails.
- Thick-surface representation, Mach 0.20, zero sideslip, angle of attack −4° to 12° in 2° steps; exported reference Reynolds number 10 million.
- 30 wake iterations and 64 wake nodes for Runs 02 and 03; X-Z symmetry disabled and enabled respectively.

## Findings
- Run 02/03 lift-curve slopes: 0.08668 / 0.08614 per degree.
- Run 03 CL at 0°: 0.17482; CL at 12°: 1.21123 (not a stall prediction).
- Lift histories were comparatively stable, but near-field drag was negative in 5/9 and 4/9 cases respectively. The positive wake estimate did not independently validate drag.
- Run 03 pressure contours (4°) report an extreme minimum Cp of −21.06482, suggesting unresolved local numerical/geometry issues. No experimental or mesh-independence validation was performed.
- The exported Run 03 CFytot is zero under symmetry, but CStot is anomalously nonzero; lateral force outputs are not considered validated. Pitching moments use an assumed reference, not a verified centre of gravity. No L/D, stall or flight-performance claims are made.

## Repository contents
| Folder | Contents |
|---|---|
| 01_OpenVSP_Model | Add the original .vsp3 locally (not supplied in this package) |
| 02_Geometry_Screenshots | Shaded, orthographic and wireframe views |
| 03_Simulation_Data | Original Run 02/03 CSVs and extracted polar summaries |
| 04_Aerodynamic_Graphs | Original result screenshots and regenerated comparison plots |
| 05_Aerodynamic_Visualisations | Steady Cp and trailing vortex wake |
| 06_Documentation | Engineering report and LinkedIn draft |
| 07_LinkedIn_Selection | Six selected images in suggested upload order |

Run 01 data and the original model are not included because they were not supplied.

## Next steps
Inspect component intersections and mesh quality; refine geometry and mesh; independently verify aerodynamic forces before making performance claims.
