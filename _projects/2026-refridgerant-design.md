---
layout: project
title: Automobile Air-Conditioning Refrigerant Conversion
description: Redesigning a 6.50 kW refrigeration cycle to replace R-134a with R-1234yf.
technologies:
  - Thermodynamics
  - Refrigeration Cycle Analysis
featured: true
permalink: /projects/automobile-ac/
image: /assets/images/automobile-ac-cycle.svg
imagealt: Refrigeration cycle showing the compressor, condenser, expansion valve, and evaporator with calculated cooling and power requirements.
---

## Project overview

This MAE 2210 project compares R-134a and R-1234yf in an automobile air-conditioning system. The replacement must deliver the same **6.50 kW cooling capacity**, with evaporator and condenser saturation temperatures fixed at **5°C and 50°C**. The analysis determines how the refrigerant change affects component sizing and cycle performance.

[Download the handwritten calculations (PDF)]({{ '/assets/thermo-handwritten.pdf' | relative_url }}) · [Typed calculation reference (PDF)]({{ '/assets/thermo-project.pdf' | relative_url }})

The handwritten draft is embedded alongside the corresponding analysis below. The scans retain the original calculations and labels; unused grid space has been trimmed. The typed state table, interpolation, and discussion remain available for reference.

**Property-data note:** The provided assignment references R-1234yf property tables that were absent from the handout. This analysis uses published [Climalife R-1234yf tables](https://climalife.com/wp-content/uploads/2022/09/uploadsproductmediadocumenthfo-r-1234yf-en-3.pdf) as a documented substitute. Agreement with the course-specific tables remains unverified. The R-134a baseline is taken from the assignment; no R-134a properties are used in the R-1234yf calculations.

## Design requirements and assumptions

| Requirement | Value |
|---|---|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5°C |
| Condenser saturation temperature | 50°C |
| Compressor isentropic efficiency | 0.75 |
| Compressor inlet | Saturated vapor; zero superheat |
| Condenser outlet | Saturated liquid; zero subcooling |
| Expansion valve | Isenthalpic: h₄ = h₃ |

The model assumes steady operation, negligible pressure losses, negligible kinetic and potential energy changes, and adiabatic compression. Compressor power and condenser heat rejection below are positive magnitudes.

## Part A: Operating pressures

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/a-pressures.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/a-pressures.jpg' | relative_url }}" alt="Handwritten saturation pressures, compressor pressure ratio, and percentage change." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>Handwritten Part A: operating pressures and pressure ratio. Select the image to view it at full size.</figcaption>
</figure>

The saturation table has exact rows at both specified temperatures; temperature interpolation is unnecessary. All pressures are absolute.

| Quantity | R-134a baseline | R-1234yf | Change |
|---|---:|---:|---:|
| Evaporator pressure, P₁ = P₄ | 3.626 bar | 3.729 bar | +2.84% |
| Condenser pressure, P₂ = P₃ | 13.189 bar | 13.023 bar | −1.26% |
| Compressor pressure ratio, P₂/P₁ | 3.64 | 3.492 | −4.06% |

For R-1234yf, **P₂/P₁ = 13.023 / 3.729 = 3.492**.

## Part B: Thermodynamic states

### Property lookups

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/a-properties.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/a-properties.jpg' | relative_url }}" alt="Handwritten table of saturation pressures, liquid and vapor enthalpies, and entropies." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>Handwritten property lookups. The condenser properties in the second row correspond to 50°C; the values and units are transcribed in the table below. Select the image to view it at full size.</figcaption>
</figure>

The following saturation properties come from Climalife's printed page 145 (PDF page 2). Subscripts f and g denote saturated liquid and saturated vapor.

| Temperature | h<sub>f</sub> (kJ/kg) | h<sub>g</sub> (kJ/kg) | s<sub>f</sub> (kJ/(kg·K)) | s<sub>g</sub> (kJ/(kg·K)) |
|---|---:|---:|---:|---:|
| 5°C | 206.504 | 366.521 | 1.023 | 1.599 |
| 50°C | 269.851 | 391.980 | 1.231 | 1.609 |

The more precise zero-superheat volume entry on printed page 146 gives **v₁ = 48.207 dm³/kg = 0.048207 m³/kg**.

### Compressor inlet and condenser outlet

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/b-states-1-3.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/b-states-1-3.jpg' | relative_url }}" alt="Handwritten properties for saturated vapor at state 1 and saturated liquid at state 3." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>States 1 and 3. The handwritten label “condenser inlet” at state 1 should read “compressor inlet.” Select the image to view it at full size.</figcaption>
</figure>

### Expansion-valve outlet

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/b-expansion-valve.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/b-expansion-valve.jpg' | relative_url }}" alt="Handwritten isenthalpic valve relation and state 4 quality calculation." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>Handwritten state 4 calculation. The saturated-liquid enthalpy is 206.504 kJ/kg, as listed in the typed property table. Select the image to view it at full size.</figcaption>
</figure>

Throttling gives **h₄ = h₃ = 269.851 kJ/kg**. At the evaporator pressure this is between the saturated-liquid and saturated-vapor values, so state 4 is a mixture:

**x₄ = (269.851 − 206.504) / (366.521 − 206.504) = 0.39588.**

Approximately 39.6% of the refrigerant mass is vapor immediately after the valve.

### Isentropic compressor reference state

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/b-compression.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/b-compression.jpg' | relative_url }}" alt="Handwritten state 2s quality and enthalpy calculation, followed by the actual discharge enthalpy from compressor efficiency." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>Handwritten compressor calculations for the isentropic reference and actual outlet. Select the image to view it at full size.</figcaption>
</figure>

At state 2s, **P₂s = 13.023 bar** and **s₂s = s₁ = 1.599 kJ/(kg·K)**. At this pressure, 1.231 < 1.599 < 1.609, so the reference state lies **inside the saturation dome**, rather than in the superheated region.

Interpolate between saturated liquid and vapor using entropy:

- **x₂s = (1.599 − 1.231) / (1.609 − 1.231) = 0.973545.**
- **h₂s = 269.851 + 0.973545 × (391.980 − 269.851) = 388.749 kJ/kg.**

### Actual compressor outlet

Using the specified compressor efficiency:

**h₂ = h₁ + (h₂s − h₁) / η<sub>c</sub>**

**h₂ = 366.521 + (388.749074 − 366.521) / 0.75 = 396.158 kJ/kg.**

This exceeds the saturated-vapor enthalpy at the discharge pressure, so the actual outlet is superheated vapor. The bracketing enthalpies on printed page 147 at 13.023 bar are 391.980 kJ/kg at 50°C and 398.247 kJ/kg at 55°C:

**f = (396.158432 − 391.980) / (398.247 − 391.980) = 0.666736.**

**T₂ ≈ 50 + 0.666736 × (55 − 50) = 53.33°C.**

### Complete R-1234yf state table

| State | Pressure (bar abs) | Temperature / phase | h (kJ/kg) | s (kJ/(kg·K)) | Quality or required volume |
|---|---:|---|---:|---:|---|
| 1: Compressor inlet | 3.729 | 5°C; saturated vapor | 366.521 | 1.599 | x = 1; v = 0.048207 m³/kg |
| 2s: Ideal reference outlet | 13.023 | 50°C; saturated mixture | 388.749 | 1.599 | x = 0.973545 |
| 2: Actual outlet | 13.023 | ≈53.33°C; superheated vapor | 396.158 | ≈1.62167 | Quality not defined |
| 3: Condenser outlet | 13.023 | 50°C; saturated liquid | 269.851 | 1.231 | x = 0 |
| 4: Valve outlet | 3.729 | 5°C; saturated mixture | 269.851 | ≈1.25102 | x = 0.395877 |

State 2s is an efficiency reference, not a state on the actual flow path. The additional entropy calculations and interpolation steps are shown in the PDF.

## Part C: System performance

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/c-flow-and-power.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/c-flow-and-power.jpg' | relative_url }}" alt="Handwritten calculations for refrigeration effect, mass flow, and compressor power." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>Handwritten Part C, items 1–3: cooling per unit mass, refrigerant flow, and compressor power. Select the image to view it at full size.</figcaption>
</figure>

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/c-cop-and-heat.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/c-cop-and-heat.jpg' | relative_url }}" alt="Handwritten calculations for cooling COP, condenser heat rejection, and compressor inlet volume flow." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>Handwritten Part C, items 4–6: COP, condenser duty, and inlet volume flow. Select the image to view it at full size.</figcaption>
</figure>

| Quantity | Equation and substitution | R-1234yf result |
|---|---|---:|
| Refrigeration effect | q<sub>e</sub> = h₁ − h₄ = 366.521 − 269.851 | 96.670 kJ/kg |
| Mass flow | ṁ = Q̇<sub>e</sub> / q<sub>e</sub> = 6.50 / 96.670 | 0.067239 kg/s |
| Compressor specific work | w<sub>c</sub> = h₂ − h₁ = 396.158432 − 366.521 | 29.6374 kJ/kg |
| Compressor power | Ẇ<sub>c</sub> = ṁw<sub>c</sub> | 1.99279 kW |
| Cooling COP | COP<sub>R</sub> = Q̇<sub>e</sub> / Ẇ<sub>c</sub> = 6.50 / 1.992793 | 3.26175 |
| Condenser heat rejection | Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> | 8.49279 kW |
| Compressor inlet volume flow | V̇₁ = ṁv₁ | 0.00324139 m³/s = 11.6690 m³/h |

The independent condenser balance, ṁ(h₂ − h₃), also gives 8.49279 kW. The compressor enthalpies recover an isentropic efficiency of 0.750.

## Part D: Comparison and engineering evaluation

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/d-comparison.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/d-comparison.jpg' | relative_url }}" alt="Handwritten percentage comparisons of mass flow, volume flow, displacement, power, COP, and condenser duty, followed by an unfinished pressure-comparison line." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
  <figcaption>Handwritten Part D draft. Items 1–6 are shown; item 7 stops after writing the evaporator pressure. The completed pressure comparison and component discussion are retained in the typed sections below. Select the image to view it at full size.</figcaption>
</figure>

Percent changes use **100 × (R-1234yf / R-134a − 1)** and the supplied rounded baseline values.

| Performance quantity | R-134a baseline | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling capacity | 6.50 kW | 6.50 kW | Unchanged |
| Refrigeration effect | 129.20 kJ/kg | 96.670 kJ/kg | −25.18% |
| Mass flow | 0.05031 kg/s | 0.067239 kg/s | +33.65% |
| Compressor discharge enthalpy | 286.22 kJ/kg | 396.158 kJ/kg | See reference-state note below |
| Compressor power | 1.79 kW | 1.99279 kW | +11.33% |
| Cooling COP | 3.63 | 3.26175 | −10.14% |
| Condenser heat rejection | 8.29 kW | 8.49279 kW | +2.45% |
| Compressor inlet volume flow | 10.19 m³/h | 11.6690 m³/h | +14.51% |
| Displacement relative to baseline | 1.000 | 1.14514 | +14.51% |

Absolute enthalpies from different refrigerants can use different reference states. They are not compared as percentages; component performance is determined from consistent enthalpy differences within each refrigerant.

### 1. Refrigerant mass flow

Mass flow increases by **33.65%**, or 0.01693 kg/s. Each kilogram of R-1234yf provides less cooling under the specified conditions, so more refrigerant must circulate.

### 2. Compressor inlet volume flow

Inlet volume flow increases by **14.51%**. R-1234yf's smaller inlet specific volume partly offsets the larger mass flow.

### 3. Compressor displacement

For unchanged rotational speed N and volumetric efficiency η<sub>v</sub>, **V̇₁ = η<sub>v</sub> V<sub>d</sub> N**. Therefore:

**V<sub>d,yf</sub> / V<sub>d,134a</sub> = 11.6690 / 10.19 = 1.14514.**

The compressor requires approximately **14.5% more swept displacement**. No assumed numerical speed or volumetric efficiency is needed for this ratio.

### 4. Compressor power

Power increases by **0.20279 kW (+11.33%)**. Although work per kilogram decreases, the larger mass flow raises total power. This is power transferred to the refrigerant, before drive and mechanical losses.

### 5. Cooling COP

COP decreases from **3.63 to 3.26175 (−10.14%)** because the unchanged cooling load requires more compressor power.

### 6. Condenser duty

Heat rejection increases by **0.20279 kW (+2.45%)**. The condenser must accommodate this additional heat at the fixed condensing temperature. The cycle model alone does not determine whether additional heat-exchanger area is necessary.

### 7. Operating pressures

Evaporator pressure increases by **0.103 bar (+2.84%)**. Condenser pressure decreases by **0.166 bar (−1.26%)**. The pressure ratio falls by approximately 4.06%, and the expansion-valve pressure drop decreases from 9.563 to 9.294 bar.

### 8. Component implications

The compressor must accommodate greater suction-volume flow and power demand. At fixed speed and volumetric efficiency, this requires increased displacement. The expansion valve must meter 33.65% more mass through a slightly smaller pressure drop, with different liquid properties and flashing behavior. Its opening, sizing, or calibration may need to change; the exact change requires refrigerant-specific valve data.

The conversion maintains the specified cooling service with higher required compressor displacement and power, lower COP, and a modestly greater condenser duty. Actual-system performance will also depend on pressure losses, superheat, subcooling, compressor maps, and heat-exchanger conditions.

## References and full report

- MAE 2210, *Automobile Air-Conditioning System: R-134a Baseline and Conversion to R-1234yf*, supplied assignment and baseline.
- [Climalife, R-1234yf thermodynamic property tables](https://climalife.com/wp-content/uploads/2022/09/uploadsproductmediadocumenthfo-r-1234yf-en-3.pdf), printed pages 145–148: saturation, volume, enthalpy, and entropy. Entropies are rounded to 0.001 kJ/(kg·K); extra arithmetic digits do not imply equivalent property accuracy.
- [Handwritten calculations (PDF)]({{ '/assets/thermo-handwritten.pdf' | relative_url }}).
- [Typed calculation reference (PDF)]({{ '/assets/thermo-project.pdf' | relative_url }}).
