<div align="center">

# Twin-Engine Business Jet

### Conceptual Design & Preliminary Aerodynamic Analysis

**Sanjay S. · B.Tech Aerospace Engineering · SASTRA Deemed University**  
Independent engineering project · December 2026

![OpenVSP](https://img.shields.io/badge/OpenVSP-3.57.1-245b85?style=flat-square)
![VSPAERO Viewer](https://img.shields.io/badge/VSPAERO_Viewer-6.4.0-245b85?style=flat-square)
![Study](https://img.shields.io/badge/Study-Preliminary-64748b?style=flat-square)

<img src="05_Aerodynamic_Visualisations/12_Cp_Isometric.png" alt="Steady pressure coefficient contours on the conceptual business jet at Mach 0.20 and 4 degrees angle of attack" width="900">

[Project report (PDF)](06_Documentation/PROJECT_REPORT.pdf) · [Editable report (Word)](06_Documentation/PROJECT_REPORT.docx) · [OpenVSP model](01_OpenVSP_Model/Twin_Engine_Business_Jet.vsp3) · [Simulation data](03_Simulation_Data/)

</div>

## Project overview

This independent mini-project explores a complete business jet configuration with a swept low wing, a T-tail and twin rear-mounted engine nacelles. The objective is to develop parametric aircraft geometry, conduct a steady aerodynamic sweep, assess numerical sensitivity and critically interpret solver outputs. The model is a conceptual learning study, not a flight-ready or experimentally validated aircraft.

## Aircraft configuration

| Parameter | Nominal design input |
| :--- | :--- |
| Fuselage length / maximum diameter | 15 m / 1.8 m |
| Main wing span | 16 m |
| Root / tip chord | 2.8 m / 1.1 m |
| Leading-edge sweep / dihedral | 25° / 5° |
| Main wing airfoil | NACA 2412 |
| Tail configuration | T-tail, NACA 0012 |
| Vertical stabiliser height | 2.4 m |
| Horizontal stabiliser span | 5 m |
| Engine nacelles | Twin rear-mounted, 2.7 m length each |

The values above are nominal modelling inputs rather than independently verified measurements.

## Geometry gallery

<table>
<tr>
<td align="center" width="50%"><img src="02_Geometry_Screenshots/02_SHADED_ISOMETRIC_VIEW.png" alt="Shaded isometric aircraft view" width="100%"><br><b>Isometric view</b></td>
<td align="center" width="50%"><img src="02_Geometry_Screenshots/04_SHADED_TOP_VIEW.png" alt="Aircraft top view" width="100%"><br><b>Top view</b></td>
</tr>
<tr>
<td align="center"><img src="02_Geometry_Screenshots/03_SHADED_SIDE_VIEW.png" alt="Aircraft side view" width="100%"><br><b>Side view</b></td>
<td align="center"><img src="02_Geometry_Screenshots/01_SHADED_FRONT_VIEW.png" alt="Aircraft front view" width="100%"><br><b>Front view</b></td>
</tr>
</table>

<div align="center">
<img src="02_Geometry_Screenshots/06_WIREFRAME_ISOMETRIC_VIEW.png" alt="Wireframe isometric aircraft geometry" width="720">
<br><b>Parametric surface geometry</b>
</div>

## Methodology

**Conceptual configuration → Parametric modelling → VSPAERO analysis → Wake iteration sensitivity → Symmetry sensitivity → Results interpretation**

| Simulation setting | Value |
| :--- | :--- |
| Geometry representation | Thick surfaces |
| Mach number | 0.20 |
| Reference Reynolds number | 10 million (recorded in exports) |
| Angle of attack | −4° to 12°, in 2° steps |
| Sideslip angle | 0° |
| Reference area / span / chord | 31.2 m² / 16 m / 2.074 m (manual inputs) |
| Moment reference | (7.6, 0, 0) m; assumed, not a verified CG |
| Wake nodes | 64 |
| Stall model | Off |

### Numerical sensitivity

| Run | Wake iterations | X-Z symmetry | Lift slope (per degree) | Negative near-field drag cases |
| :--- | ---: | :---: | ---: | ---: |
| [01](03_Simulation_Data/Business_Jet_Run_01.csv) | 15 | Off | 0.08673 | 5 / 9 |
| [02](03_Simulation_Data/Business_Jet_Run_02.csv) | 30 | Off | 0.08668 | 5 / 9 |
| [03](03_Simulation_Data/Business_Jet_Run_03_Symmetry.csv) | 30 | On | 0.08614 | 4 / 9 |

Doubling the wake iterations from 15 to 30 produced small changes in the global coefficients. The symmetry test preserved the approximate lift trend but did not eliminate the drag discrepancy.

## Aerodynamic results

<table>
<tr>
<td align="center" width="50%"><img src="04_Aerodynamic_Graphs/09_LIFT_CURVE.png" alt="Lift coefficient versus angle of attack" width="100%"><br><b>Lift curve</b></td>
<td align="center" width="50%"><img src="04_Aerodynamic_Graphs/08_LIFT_CONVERGENCE.png" alt="Lift coefficient over wake iterations" width="100%"><br><b>Lift convergence</b></td>
</tr>
<tr>
<td align="center"><img src="04_Aerodynamic_Graphs/07_DRAG_COMPARISON.png" alt="Near-field and wake-based drag estimates" width="100%"><br><b>Drag comparison</b></td>
<td align="center"><img src="04_Aerodynamic_Graphs/10_PITCHING_MOMENT.png" alt="Pitching moment coefficient versus angle of attack" width="100%"><br><b>Pitching moment</b></td>
</tr>
</table>

Selected Run 03 results:

| Angle of attack | CLtot | CDtot (near-field) | CDwtot (wake-based) | CMytot |
| ---: | ---: | ---: | ---: | ---: |
| 0° | 0.17482 | −0.02173 | 0.04001 | 0.20587 |
| 4° | 0.52291 | 0.00262 | 0.04867 | 0.14057 |
| 8° | 0.87017 | 0.05822 | 0.06751 | 0.07224 |
| 12° | 1.21123 | 0.14543 | 0.09619 | −0.00081 |

The lift curve was approximately linear, with an estimated zero-lift angle of −2.07° in Run 03. The coefficient at 12° is the highest in this sweep, not a validated maximum lift coefficient. Pitching moment decreases about the assumed reference point; actual aircraft stability and trim are not established.

## Surface pressure visualisation

Steady pressure coefficient (Cp) contours at Mach 0.20, alpha 4° and beta 0°, with reflected geometry for the symmetry-enabled case.

<table>
<tr>
<td align="center" width="50%"><img src="05_Aerodynamic_Visualisations/13_Cp_TOP.png" alt="Top view of steady pressure contours" width="100%"><br><b>Upper surface</b></td>
<td align="center" width="50%"><img src="05_Aerodynamic_Visualisations/11_Cp_BOTTOM.png" alt="Bottom view of steady pressure contours" width="100%"><br><b>Lower surface</b></td>
</tr>
</table>

Trailing vortex wake visualisation is also included in the [project report](06_Documentation/PROJECT_REPORT.docx). Wake lines represent the trailing vortex wake, not general airflow streamlines.

## Engineering limitations

- Negative near-field total drag persists in four of nine Run 03 cases. The positive wake-based drag estimate does not independently validate aerodynamic drag.
- The reported local minimum Cp of −21.06482 is unusually large in magnitude; the displayed contour scale clips below −1.5. Local numerical or geometry effects need investigation.
- Run 03 has zero exported CFytot under symmetry, but anomalously nonzero CStot. Lateral-force results are not validated.
- Numerical iteration consistency is not proof of mesh independence or physical accuracy. No experimental validation or mesh-independence study was performed.
- No validated L/D, stall, trim, stability or flight-performance claims are made.

Future work would include inspecting geometry intersections, refining surface discretisation and comparing aerodynamic predictions against independent data.

## Repository structure

| Folder | Contents |
| :--- | :--- |
| [01_OpenVSP_Model](01_OpenVSP_Model/) | Native `.vsp3` aircraft geometry |
| [02_Geometry_Screenshots](02_Geometry_Screenshots/) | Six shaded and wireframe views |
| [03_Simulation_Data](03_Simulation_Data/) | All three original VSPAERO CSV exports |
| [04_Aerodynamic_Graphs](04_Aerodynamic_Graphs/) | Four aerodynamic result screenshots |
| [05_Aerodynamic_Visualisations](05_Aerodynamic_Visualisations/) | Three steady Cp views |
| [06_Documentation](06_Documentation/) | Word and PDF project reports |

To inspect the model, open the `.vsp3` file in OpenVSP. The exported CSVs can be used to inspect the original simulation results independently.

## Author

**Sanjay S.**  
B.Tech Aerospace Engineering · SASTRA Deemed University  
Independent project in aircraft conceptual design and preliminary aerodynamic simulation.
