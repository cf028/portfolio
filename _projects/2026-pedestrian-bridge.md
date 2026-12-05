---
layout: project
title: Tapered Warren Pedestrian Bridge
description: Balancing stiffness, material use, and fabrication in a 12 m aluminum truss bridge.
technologies:
  - Structural Analysis
  - Python
  - Engineering Design
featured: true
permalink: /projects/pedestrian-bridge/
image: /assets/images/pedestrian-bridge/bridge-overview.svg
imagealt: Dimensioned elevation of a four-panel Warren truss with a top chord rising from 2 m near the ends to 3 m at midspan.
---

<style>
.bridge-table-scroll { overflow-x:auto; max-width:100%; }
.bridge-table-scroll table { min-width:660px; }
.bridge-table-scroll th, .bridge-table-scroll td { overflow-wrap:normal; word-break:normal; }
.bridge-figure { margin:1.75rem 0; }
.bridge-figure > a { display:block; background:#fff; padding:.5rem; border-radius:5px; }
.bridge-figure figcaption { color:var(--mesh-muted,#c4bec2); font-size:.875rem; line-height:1.6; margin-top:.65rem; }
.bridge-downloads { display:flex; flex-wrap:wrap; gap:.65rem 1.25rem; margin:1.5rem 0; }
.bridge-equation { padding:.9rem 1rem; border-left:2px solid var(--mesh-accent,#ff7b8b); background:rgba(179,40,67,.08); margin:1rem 0; overflow-wrap:anywhere; }
.bridge-details { margin:1.5rem 0; border:1px solid var(--mesh-line,rgba(255,112,138,.17)); padding:1rem; border-radius:5px; }
.bridge-details > summary { cursor:pointer; font-weight:500; color:var(--mesh-ink,#f7f7f8); }
.bridge-details[open] > summary { margin-bottom:1rem; }
.bridge-project-nav { font-size:.9rem; line-height:2; }
</style>

## Project overview

This ENGRD 2020 project develops a **12 m pedestrian bridge** using two aluminum trusses spaced **2 m apart**. The design must carry a 30 kN pedestrian load, include the truss members’ own weight, maintain a safety factor of at least 2, and limit vertical displacement to 25 mm.

The selected concept is a **four-panel Warren truss with a polygonal upper chord**. Its depth increases from 2 m near the ends to 3 m around midspan. Three tube sizes cover the tension members, upper chord, and end compression webs. The selection weighs material use against stiffness, reserve capacity, and fabrication complexity.

<div class="bridge-downloads">
  <a href="{{ '/assets/downloads/pedestrian-bridge-design.pdf' | relative_url }}">Full design report (PDF)</a>
  <a href="{{ '/assets/downloads/pedestrian-bridge-calculations.zip' | relative_url }}">Calculation files and code (ZIP)</a>
</div>

**Scope:** This is an ideal pin-jointed coursework model. The reported mass includes only longitudinal truss bars. The deck, floorbeams, connections, railings, bearings, lateral bracing, and foundations are not sized or included in that mass. The analysis is not a construction design.

<nav class="bridge-project-nav" aria-label="Project sections">
  <a href="#requirements">Requirements</a> · <a href="#geometry">Geometry</a> · <a href="#reactions">Reactions</a> · <a href="#member-forces">Member forces</a> · <a href="#strength">Strength</a> · <a href="#deflection">Deflection</a> · <a href="#design-judgment">Design judgment</a> · <a href="#references">References</a>
</nav>

<h2 id="requirements">Design requirements and assumptions</h2>

| Requirement | Value / treatment |
| --- | --- |
| Bridge span / width | 12 m / 2 m |
| Truss depth | 2–3 m |
| Pedestrian live load | 30 kN total; 15 kN per truss under symmetric loading |
| Support conditions | Pin at B0; vertical roller at B4 |
| Required minimum safety factor | 2.0 |
| Selected nominal sizing target | 2.5 |
| Maximum vertical displacement | 25 mm |
| Material | 6061-T6 aluminum |
| Young’s modulus, E | 69 GPa |
| Yield strength, Fᵧ | 240 MPa |
| Density, ρ | 2700 kg/m³ |
| Self-weight | Half of each member’s weight at each connected joint |

The model assumes straight, concentrically loaded bars, ideal pinned joints, linear elasticity, and small displacements. Each compression bar is assumed to be laterally restrained at both endpoints. Full three-dimensional stability, connection behavior, vibration, wind, fatigue, and deck loading are outside the model.

The **2.5 nominal safety-factor target** and sensitivity checks below are design choices, above the assignment’s minimum. The load-sharing and wall-thickness variations are selected scenarios rather than prescribed code load cases or certified manufacturing tolerances.

<h2 id="geometry">Part A: Geometry and load path</h2>

The bottom chord is divided into four 3 m panels. Near-end upper joints are 2 m above the bottom chord; the two inner upper joints are 3 m above it. The increased central depth separates the chords further apart where overall bending demand is greatest. Every individual member remains straight.

<figure class="bridge-figure">
  <a href="{{ '/assets/images/pedestrian-bridge/geometry.png' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/pedestrian-bridge/geometry.png' | relative_url }}" alt="One truss elevation with bottom joints B0 through B4, upper joints T0 through T3, all fifteen member labels, and 3 m panel dimensions." loading="lazy" width="1600" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>One longitudinal plane. Blue members are in tension and red members are in compression for the required symmetric live load plus member self-weight.</figcaption>
</figure>

| Joint | x (m) | y (m) |
| --- | --- | --- |
| B0 | 0.0 | 0.0 |
| B1 | 3.0 | 0.0 |
| B2 | 6.0 | 0.0 |
| B3 | 9.0 | 0.0 |
| B4 | 12.0 | 0.0 |
| T0 | 1.5 | 2.0 |
| T1 | 4.5 | 3.0 |
| T2 | 7.5 | 3.0 |
| T3 | 10.5 | 2.0 |

Each plane has **9 joints, 15 bars, and 3 support reactions**. The count gives m + r = 2j = 18. The assembled joint-equilibrium system also has full rank, and the restrained stiffness matrix is positive definite for this geometry; the member count alone is not proof of rigidity.

<figure class="bridge-figure">
  <a href="{{ '/assets/images/pedestrian-bridge/plan.png' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/pedestrian-bridge/plan.png' | relative_url }}" alt="Plan view showing two 12 m trusses spaced 2 m apart, with transverse load-transfer locations every 3 m." loading="lazy" width="1600" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>The transverse lines indicate where the assumed joint loads enter each truss. Those transverse components are not sized in this study.</figcaption>
</figure>

<h2 id="reactions">Part B: Loads and support reactions</h2>

The full bridge live load is 30 kN over 12 m, or 2.5 kN/m. Under symmetric loading, each truss carries **1.25 kN/m**. Tributary lengths give 1.875 kN at the two end bottom joints and 3.750 kN at each interior bottom joint.

For each bar, **mass = ρAL** and **weight = ρALg**, with g = 9.81 m/s². Half its weight is applied at each endpoint. Sections and self-weight are updated together during sizing.

<figure class="bridge-figure">
  <a href="{{ '/assets/images/pedestrian-bridge/fbd.png' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/pedestrian-bridge/fbd.png' | relative_url }}" alt="Free-body diagram of one truss with downward joint loads and upward end reactions of 7.654 kN." loading="lazy" width="1600" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>All downward labels are in kN and include the longitudinal bars’ own weight. The top-joint loads are member self-weight only.</figcaption>
</figure>

| Joint | Live load (kN) | Bar weight (kN) | Total downward (kN) |
| --- | --- | --- | --- |
| B0 | 1.875 | 0.020694 | 1.895694 |
| B1 | 3.750 | 0.022687 | 3.772687 |
| B2 | 3.750 | 0.024322 | 3.774322 |
| B3 | 3.750 | 0.022687 | 3.772687 |
| B4 | 1.875 | 0.020694 | 1.895694 |
| T0 | 0.000 | 0.041939 | 0.041939 |
| T1 | 0.000 | 0.056104 | 0.056104 |
| T2 | 0.000 | 0.056104 | 0.056104 |
| T3 | 0.000 | 0.041939 | 0.041939 |

<!-- Calculation block: support reactions. -->
<div id="bridge-support-reactions" markdown="1">

### Support equilibrium

Total bar weight per plane:

<p class="bridge-equation">W = (62.623524 / 2)(9.81) / 1000 = <strong>0.307168 kN</strong></p>

The total vertical load is 15 + 0.307168 = **15.307168 kN per plane**. The load and geometry are symmetric, so moment and vertical-force equilibrium give:

<p class="bridge-equation">R<sub>B0,y</sub> = R<sub>B4,y</sub> = 15.307168 / 2 = <strong>7.653584 kN</strong><br>R<sub>B0,x</sub> = <strong>0</strong></p>

</div>

<h2 id="member-forces">Part C: Member forces</h2>

Member forces are found from horizontal and vertical equilibrium at every joint. **Positive values indicate tension; negative values indicate compression.** The same force table applies to both trusses in the required symmetric case.

<!-- Calculation block: joint equilibrium. -->
<div id="bridge-member-equilibrium" markdown="1">

### Worked joint calculations

At B0, M08 rises 2 m over a 1.5 m horizontal distance, so its length is 2.5 m and its direction cosines are (0.6, 0.8). M01 is horizontal.

<p class="bridge-equation">ΣF<sub>y</sub> = 0: 0.8N<sub>08</sub> + 7.653584 − 1.895694 = 0<br>N<sub>08</sub> = <strong>−7.197363 kN</strong><br><br>ΣF<sub>x</sub> = 0: N<sub>01</sub> + 0.6N<sub>08</sub> = 0<br>N<sub>01</sub> = <strong>+4.318418 kN</strong></p>

At T0, the outgoing directions for M05, M08, and M09 are (0.948683, 0.316228), (−0.6, −0.8), and (0.6, −0.8):

<p class="bridge-equation">0.948683N<sub>05</sub> − 0.6N<sub>08</sub> + 0.6N<sub>09</sub> = 0<br>0.316228N<sub>05</sub> − 0.8N<sub>08</sub> − 0.8N<sub>09</sub> − 0.041939 = 0<br><br>N<sub>05</sub> = <strong>−7.256695 kN</strong><br>N<sub>09</sub> = <strong>+4.276479 kN</strong></p>

</div>

### Complete member-force table

<div class="project-table-scroll bridge-table-scroll" markdown="1" tabindex="0" role="region" aria-label="Scrollable calculation table">

| Bar | Ends | L (m) | N (kN) | State | Tube OD × t (mm) |
| --- | --- | --- | --- | --- | --- |
| M01 | B0–B1 | 3.0000 | +4.3184 | Tension | 25 × 2 |
| M02 | B1–B2 | 3.0000 | +6.7086 | Tension | 25 × 2 |
| M03 | B2–B3 | 3.0000 | +6.7086 | Tension | 25 × 2 |
| M04 | B3–B4 | 3.0000 | +4.3184 | Tension | 25 × 2 |
| M05 | T0–T1 | 3.1623 | -7.2567 | Compression | 70 × 2.5 |
| M06 | T1–T2 | 3.0000 | -7.6521 | Compression | 70 × 2.5 |
| M07 | T2–T3 | 3.1623 | -7.2567 | Compression | 70 × 2.5 |
| M08 | B0–T0 | 2.5000 | -7.1974 | Compression | 60 × 2.5 |
| M09 | T0–B1 | 2.5000 | +4.2765 | Tension | 25 × 2 |
| M10 | B1–T1 | 3.3541 | +0.3930 | Tension | 25 × 2 |
| M11 | T1–B2 | 3.3541 | +2.1099 | Tension | 25 × 2 |
| M12 | B2–T2 | 3.3541 | +2.1099 | Tension | 25 × 2 |
| M13 | T2–B3 | 3.3541 | +0.3930 | Tension | 25 × 2 |
| M14 | B3–T3 | 2.5000 | +4.2765 | Tension | 25 × 2 |
| M15 | T3–B4 | 2.5000 | -7.1974 | Compression | 60 × 2.5 |

</div>

[Download the full-precision member results (CSV)]({{ '/assets/downloads/pedestrian-bridge-members.csv' | relative_url }}).

<details class="bridge-details" markdown="1">
<summary>All joint-equilibrium equations</summary>

For a member from i to j, the outgoing direction at i is (xⱼ − xᵢ, yⱼ − yᵢ)/L; the direction at j is its negative. The equations below use kN and tension-positive N01…N15. Rₓ and Rᵧ act at B0, and Qᵧ acts at B4. Printed direction cosines are rounded.

<div class="project-table-scroll bridge-table-scroll" markdown="1" tabindex="0" role="region" aria-label="Scrollable calculation table">

| Joint | Horizontal equilibrium | Vertical equilibrium |
| --- | --- | --- |
| B0 | +1.000000 N01 +0.600000 N08  + Rₓ = 0.000000 | +0.800000 N08  + Rᵧ = 1.895694 |
| B1 | -1.000000 N01 +1.000000 N02 -0.600000 N09 +0.447214 N10 = 0.000000 | +0.800000 N09 +0.894427 N10 = 3.772687 |
| B2 | -1.000000 N02 +1.000000 N03 -0.447214 N11 +0.447214 N12 = 0.000000 | +0.894427 N11 +0.894427 N12 = 3.774322 |
| B3 | -1.000000 N03 +1.000000 N04 -0.447214 N13 +0.600000 N14 = 0.000000 | +0.894427 N13 +0.800000 N14 = 3.772687 |
| B4 | -1.000000 N04 -0.600000 N15 = 0.000000 | +0.800000 N15  + Qᵧ = 1.895694 |
| T0 | +0.948683 N05 -0.600000 N08 +0.600000 N09 = 0.000000 | +0.316228 N05 -0.800000 N08 -0.800000 N09 = 0.041939 |
| T1 | -0.948683 N05 +1.000000 N06 -0.447214 N10 +0.447214 N11 = 0.000000 | -0.316228 N05 -0.894427 N10 -0.894427 N11 = 0.056104 |
| T2 | -1.000000 N06 +0.948683 N07 -0.447214 N12 +0.447214 N13 = 0.000000 | -0.316228 N07 -0.894427 N12 -0.894427 N13 = 0.056104 |
| T3 | -0.948683 N07 -0.600000 N14 +0.600000 N15 = 0.000000 | +0.316228 N07 -0.800000 N14 -0.800000 N15 = 0.041939 |

</div>

The maximum residual of the unrounded equilibrium system is **1.82 × 10⁻¹² N**. Substituting the rounded printed values will leave small rounding residuals.

</details>

<h2 id="strength">Part D: Sections, mass, and strength</h2>

One tube size is assigned to each functional family. The nominal catalogue uses outside diameters of 25–125 mm in 5 mm increments and wall thicknesses of 2, 2.5, 3, 4, or 5 mm, with D/t ≤ 30. These are analysis candidates; supplier availability has not been verified.

<div class="project-table-scroll bridge-table-scroll" markdown="1" tabindex="0" role="region" aria-label="Scrollable calculation table">

| Family | OD × t (mm) | A (mm²) | I (mm⁴) | Bars / plane | Mass both planes (kg) |
| --- | --- | --- | --- | --- | --- |
| Tension members | 25 × 2 | 144.513 | 9628.2 | 10 | 23.736 |
| Upper chord | 70 × 2.5 | 530.144 | 302347.6 | 3 | 26.694 |
| End compression webs | 60 × 2.5 | 451.604 | 186992.3 | 2 | 12.193 |

</div>

<!-- Calculation block: section properties and yield. -->
<div id="bridge-stress" markdown="1">

### Section properties and yield

For a circular tube with outside diameter D and wall thickness t:

<p class="bridge-equation">A = π[D² − (D − 2t)²] / 4<br>I = π[D⁴ − (D − 2t)⁴] / 64<br>σ = N / A<br>SF<sub>yield</sub> = F<sub>y</sub>A / |N|</p>

M02 and M03 govern the yield check. For their 25 × 2 mm tube:

<p class="bridge-equation">A = 144.513 mm²<br>|σ| = 6708.553 / 144.513 = <strong>46.422 MPa</strong><br>SF<sub>yield</sub> = 240 / 46.422 = <strong>5.170</strong></p>

</div>

<!-- Calculation block: Euler buckling. -->
<div id="bridge-buckling" markdown="1">

### Compression-member buckling

For each pin-ended compression member, the effective length is the member length:

<p class="bridge-equation">P<sub>cr</sub> = π²EI / L²<br>SF<sub>Euler</sub> = P<sub>cr</sub> / |N|</p>

M08 and M15 govern buckling. Their 60 × 2.5 mm tube has I = 186992.3 mm⁴ and L = 2500 mm:

<p class="bridge-equation">P<sub>cr</sub> = π²(69000)(186992.3) / 2500² = <strong>20.3748 kN</strong><br>SF<sub>Euler</sub> = 20.3748 / 7.197363 = <strong>2.831</strong></p>

</div>

Compression selections also satisfy **P<sub>cr</sub>/A ≤ F<sub>y</sub>/2 = 120 MPa** as an elastic Euler screening condition. The governing end web has an Euler stress of 45.12 MPa. This does not replace local-buckling, imperfection, connection, or code-based column checks.

| Compression bar | Axial stress (MPa) | Yield SF | Euler SF |
| --- | --- | --- | --- |
| M05 | -13.688 | 17.533 | 2.837 |
| M06 | -14.434 | 16.627 | 2.990 |
| M07 | -13.688 | 17.533 | 2.837 |
| M08 | -15.937 | 15.059 | 2.831 |
| M15 | -15.937 | 15.059 | 2.831 |

<h2 id="deflection">Part E: Deflection by the unit-load method</h2>

<!-- Calculation block: virtual work and displacement. -->
<div id="bridge-deflection" markdown="1">

A unit downward load is applied at midspan joint B2 to an otherwise unloaded copy of the truss. Let nᵢ be the virtual member force divided by the unit load, and Nᵢ the real signed axial force. Then:

<p class="bridge-equation">δ<sub>B2</sub> = Σ NᵢnᵢLᵢ / (EAᵢ)</p>

Both force systems use tension-positive signs. In the table, E = 69 kN/mm² and the listed lengths are converted from meters to millimeters for the calculation.

<div class="project-table-scroll bridge-table-scroll" markdown="1" tabindex="0" role="region" aria-label="Scrollable calculation table">

| Bar | N (kN) | n | L (m) | A (mm²) | δ contribution (mm) |
| --- | --- | --- | --- | --- | --- |
| M01 | +4.3184 | +0.375000 | 3.0000 | 144.513 | 0.487215 |
| M02 | +6.7086 | +0.750000 | 3.0000 | 144.513 | 1.513752 |
| M03 | +6.7086 | +0.750000 | 3.0000 | 144.513 | 1.513752 |
| M04 | +4.3184 | +0.375000 | 3.0000 | 144.513 | 0.487215 |
| M05 | -7.2567 | -0.632456 | 3.1623 | 530.144 | 0.396758 |
| M06 | -7.6521 | -1.000000 | 3.0000 | 530.144 | 0.627568 |
| M07 | -7.2567 | -0.632456 | 3.1623 | 530.144 | 0.396758 |
| M08 | -7.1974 | -0.625000 | 2.5000 | 451.604 | 0.360900 |
| M09 | +4.2765 | +0.375000 | 2.5000 | 144.513 | 0.402069 |
| M10 | +0.3930 | -0.335410 | 3.3541 | 144.513 | -0.044338 |
| M11 | +2.1099 | +0.559017 | 3.3541 | 144.513 | 0.396742 |
| M12 | +2.1099 | +0.559017 | 3.3541 | 144.513 | 0.396742 |
| M13 | +0.3930 | -0.335410 | 3.3541 | 144.513 | -0.044338 |
| M14 | +4.2765 | +0.375000 | 2.5000 | 144.513 | 0.402069 |
| M15 | -7.1974 | -0.625000 | 2.5000 | 451.604 | 0.360900 |

</div>

<p class="bridge-equation">δ<sub>B2</sub> = <strong>7.653763 mm downward</strong> &lt; 25 mm</p>

</div>

An independent direct-stiffness calculation checks every joint and confirms that B2 has the largest vertical displacement. It agrees with the unit-load result to numerical precision and reproduces member forces within 3.64 × 10⁻¹¹ N. These are implementation checks under the same assumptions, not validation of a complete physical bridge.

| Joint(s) | Downward displacement (mm) |
| --- | --- |
| B0 / B4 | 0.000000 |
| B1 / B3 | 5.685122 |
| B2 | 7.653763 |
| T0 / T3 | 3.020560 |
| T1 / T2 | 6.703387 |

<h2 id="design-judgment">Part F: Engineering judgment and design iterations</h2>

### Comparing geometry under the same criteria

The revised study checks **50 Warren candidates**: five panel counts (4, 6, 8, 10, and 12), five central rises (0–1 m), and two section-grouping rules. One rule groups only mirrored members; the fabrication-focused rule uses one section per functional family. Every candidate uses the same catalogue, includes its own member weight, and targets a nominal safety factor of 2.5.

The table below holds the four-panel layout and functional-family rule fixed, varying only the central rise.

<div class="project-table-scroll bridge-table-scroll" markdown="1" tabindex="0" role="region" aria-label="Scrollable calculation table">

| Central rise (m) | Maximum depth (m) | Primary-bar mass (kg) | Deflection (mm) | Min Euler SF |
| --- | --- | --- | --- | --- |
| 0.00 | 2.00 | 74.534 | 13.724 | 2.817 |
| 0.25 | 2.25 | 70.607 | 11.659 | 2.769 |
| 0.50 | 2.50 | 72.158 | 9.916 | 2.819 |
| 0.75 | 2.75 | 71.920 | 8.728 | 2.730 |
| 1.00 | 3.00 | 62.624 | 7.654 | 2.831 |

</div>

<figure class="bridge-figure">
  <a href="{{ '/assets/images/pedestrian-bridge/iterations.png' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/pedestrian-bridge/iterations.png' | relative_url }}" alt="Comparison graphs showing primary-bar mass and midspan deflection as central depth increases for four-panel designs with the same family sizing rule." loading="lazy" width="1600" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>Discrete tube sizes make the mass trend uneven: a small geometry change can require a larger nominal section.</figcaption>
</figure>

The 1 m central rise reduces calculated primary-bar mass by **15.98%** compared with the constant-depth four-panel case. It is the lightest design found among the 25 functional-family cases. The resizing and coordinate-improvement search is heuristic; it does not prove a global optimum.

With mirror-paired sizing, the lightest case found weighs **60.867 kg**, but uses six stock sizes and deflects **16.213 mm**. The selected design accepts a **2.89% mass premium** for three stock sizes, fewer joints, and lower displacement.

### Comparison with the first design

| Quantity | First design | Selected design |
| --- | --- | --- |
| Geometry | 6 panels; constant 2 m depth | 4 panels; 2–3 m depth |
| Nominal sizing target SF | 2.0 | 2.5 |
| Primary-bar mass, both planes | 58.489 kg | 62.624 kg |
| Maximum displacement | 16.591 mm | 7.654 mm |
| Minimum Euler safety factor | 2.236 | 2.831 |
| Bars / joints, both planes | 46 / 26 | 30 / 18 |
| Nominal tube sizes | 5 | 3 |

This comparison changes both geometry and the sizing target. It shows the overall tradeoff; it cannot attribute every improvement to taper alone. The selected design uses **7.07% more primary-bar mass** while reducing deflection by **53.87%**, bar count by **34.78%**, and joint count by **30.77%**. Fewer joints and stock sizes are fabrication proxies; labor and connection costs have not been priced.

### Sensitivity checks

Three additional checks keep the nominal sections fixed: one plane carrying 60% of the total live load; every tube wall reduced to 90% of nominal thickness at unchanged outside diameter; and both changes together. Area, inertia, and self-weight are recalculated for the thinner-wall cases.

| Case, one plane | Deflection (mm) | Min yield SF | Min Euler SF |
| --- | --- | --- | --- |
| Nominal: 15 kN live load | 7.654 | 5.170 | 2.831 |
| 60% live load: 18 kN | 9.154 | 4.324 | 2.368 |
| 90% wall thickness | 8.426 | 4.703 | 2.586 |
| Both perturbations together | 10.080 | 3.932 | 2.162 |

The combined case retains **SF = 2.162** and **10.080 mm** displacement. This quantifies reserve for those selected uncertainties. The transverse load-transfer system is not modeled, and a 10% thickness reduction is not asserted to be a supplier’s tolerance.

### Recommendation and limits

The tapered four-panel Warren is the preferred coursework concept because it balances stiffness, nominal reserve, material use, and a simpler section schedule. Its engineering rationale comes from the measured tradeoffs and explicit fabrication constraints. A polygonal Warren truss itself is an established form.

A buildable design would need the deck and transverse system sized and their loads added, a demonstrated lateral-bracing system, and full connection checks. The small tension tubes may be governed by net section, pin bearing, tear-out, gusset behavior, or eccentricity rather than the gross-section yield checks here. Product specifications, local and inelastic buckling, imperfections, vibration, applicable load combinations, and foundations also remain to be addressed.

<h2 id="references">References and downloads</h2>

- **Course assignment:** ENGRD 2020, *Portfolio Project B*, Fall 2026. Source of the span, load, geometry, safety-factor, displacement, and documentation requirements.
- [Hydro, Alloy 6061 data sheet](https://www.hydro.com/Document/Index?id=560718&name=Alloy+6061.pdf), revision 2019/01. Source for the 240 MPa T6 extrusion yield value and welding-strength caution.
- [NIST, 6061-T6 Aluminum material properties](https://trc.nist.gov/cryogenics/materials/6061%20Aluminum/6061_T6Aluminum_rev.htm). The room-temperature fit gives about 70.36 GPa at 293 K; 69 GPa is the conservative rounded assumption used in this study. Density is modeled as 2700 kg/m³.
- [Felix Udoeyo, *Structural Analysis*, Chapter 8: Work-Energy Methods](https://eng.libretexts.org/Bookshelves/Civil_Engineering/Structural_Analysis_(Udoeyo)/01:_Chapters/1.08:_Deflections_of_Structures-_Work-Energy_Methods). Source for the truss unit-load method.
- [Jönköping University, Applied Mechanics: Buckling](https://mechanics.ju.se/SolidMechanics/Buckling.html). Source for the pinned-column Euler relation and elastic applicability.
- [Full design report (PDF)]({{ '/assets/downloads/pedestrian-bridge-design.pdf' | relative_url }}).
- [Reproducible calculations and code (ZIP)]({{ '/assets/downloads/pedestrian-bridge-calculations.zip' | relative_url }}).
- [Member results (CSV)]({{ '/assets/downloads/pedestrian-bridge-members.csv' | relative_url }}), [joint loads (CSV)]({{ '/assets/downloads/pedestrian-bridge-joint-loads.csv' | relative_url }}), and [50-case design comparison (CSV)]({{ '/assets/downloads/pedestrian-bridge-design-comparison.csv' | relative_url }}).

**AI assistance:** ChatGPT/Codex assisted with concept development, analysis code, numerical checks, figures, and drafting. The report records the relevant revision prompts and iterations. The program checks are not presented as independent student verification.
