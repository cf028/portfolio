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

<style>
.project-table-scroll table { min-width: 760px; }
.project-table-scroll th, .project-table-scroll td { overflow-wrap: normal; word-break: normal; }
.handwritten-work { margin: 1.5rem 0; }
</style>


## Project overview

This MAE 2210 project compares R-134a and R-1234yf in an automobile air-conditioning system. The replacement must deliver the same **6.50 kW cooling capacity**, with evaporator and condenser saturation temperatures fixed at **5°C and 50°C**. The analysis determines how the refrigerant change affects component sizing and cycle performance.

[Download the calculations (PDF)]({{ '/assets/thermo-handwritten.pdf' | relative_url }})

**Property source:** The R-1234yf tables referenced by the assignment were absent from the provided handout. This analysis uses published [Climalife R-1234yf tables](https://climalife.com/wp-content/uploads/2022/09/uploadsproductmediadocumenthfo-r-1234yf-en-3.pdf). Agreement with the course-specific tables remains unverified. The R-134a baseline is taken from the assignment.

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

The model assumes steady operation, negligible pressure losses, negligible kinetic and potential energy changes, and adiabatic compression. All pressures are absolute.

## Part A: Operating pressures

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/a-pressures.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/a-pressures.jpg' | relative_url }}" width="633" height="255" alt="Handwritten saturation pressures, compressor pressure ratio, and percentage change." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

## Part B: Thermodynamic states

### Property lookups

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/a-properties.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/a-properties.jpg' | relative_url }}" width="717" height="213" alt="Handwritten table of saturation pressures, liquid and vapor enthalpies, and entropies." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

The saturation properties come from Climalife's printed page 145. The more precise zero-superheat specific volume is from printed page 146.

### Compressor inlet and condenser outlet

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/b-states-1-3.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/b-states-1-3.jpg' | relative_url }}" width="1350" height="258" alt="Handwritten properties for saturated vapor at state 1 and saturated liquid at state 3." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

### Expansion-valve outlet

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/b-expansion-valve.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/b-expansion-valve.jpg' | relative_url }}" width="1350" height="237" alt="Handwritten isenthalpic valve relation and state 4 quality calculation." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

### Compressor outlet

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/b-compression.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/b-compression.jpg' | relative_url }}" width="1350" height="354" alt="Handwritten state 2s quality and enthalpy calculation, followed by the actual discharge enthalpy from compressor efficiency." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

At the discharge pressure, the isentropic reference entropy lies between the saturated-liquid and saturated-vapor entropies, placing state 2s inside the saturation dome. The actual discharge enthalpy exceeds the saturated-vapor value, so state 2 is superheated.

### Discharge-temperature interpolation

At 13.023 bar, Climalife's printed page 147 gives 391.980 kJ/kg at 50°C and 398.247 kJ/kg at 55°C. Interpolating for the actual discharge enthalpy:

**f = (396.158432 − 391.980) / (398.247 − 391.980) = 0.666736.**

**T₂ ≈ 50 + 0.666736 × (55 − 50) = 53.33°C.**

### R-1234yf state table

<div class="project-table-scroll" markdown="1" style="overflow-x:auto;">

| State | Pressure (bar abs) | Temperature / phase | h (kJ/kg) | s (kJ/(kg·K)) | Quality or required volume |
|---|---:|---|---:|---:|---|
| 1: Compressor inlet | 3.729 | 5°C; saturated vapor | 366.521 | 1.599 | x = 1; v = 0.048207 m³/kg |
| 2s: Ideal reference outlet | 13.023 | 50°C; saturated mixture | 388.749 | 1.599 | x = 0.973545 |
| 2: Actual outlet | 13.023 | ≈53.33°C; superheated vapor | 396.158 | ≈1.62167 | Quality not defined |
| 3: Condenser outlet | 13.023 | 50°C; saturated liquid | 269.851 | 1.231 | x = 0 |
| 4: Valve outlet | 3.729 | 5°C; saturated mixture | 269.851 | ≈1.25102 | x = 0.395877 |

</div>

State 2s is an efficiency reference rather than a state on the actual flow path. Entropy at state 2 is interpolated between 1.609 and 1.628 kJ/(kg·K) using the same fraction above. At state 4, entropy follows the saturated-mixture relation using the calculated quality.

## Part C: System performance

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/c-flow-and-power.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/c-flow-and-power.jpg' | relative_url }}" width="1350" height="471" alt="Handwritten calculations for refrigeration effect, mass flow, and compressor power." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/c-cop-and-heat.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/c-cop-and-heat.jpg' | relative_url }}" width="1350" height="360" alt="Handwritten calculations for cooling COP, condenser heat rejection, and compressor inlet volume flow." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

## Part D: Conversion comparison

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/d-comparison.jpg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/d-comparison.jpg' | relative_url }}" width="1350" height="453" alt="Percentage comparisons of mass flow, volume flow, displacement, compressor power, COP, and condenser duty." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

### Comparison table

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

The percentages use the supplied rounded R-134a baseline. Absolute enthalpies from different refrigerants may use different reference states, so discharge enthalpy is listed without a percentage comparison.

### Operating-pressure changes

The evaporator pressure increases by 0.103 bar (+2.84%), while condenser pressure decreases by 0.166 bar (−1.26%). The expansion-valve pressure drop decreases from 9.563 to 9.294 bar.

### Engineering discussion

The lower refrigeration effect means more refrigerant mass must circulate for the same cooling load. The smaller inlet specific volume partly offsets this increase, but the compressor still needs more suction-volume capacity. At fixed speed and volumetric efficiency, this requires greater swept displacement. Total compressor power also rises, even though the work per kilogram falls, reducing the cooling COP.

The condenser must reject the cooling load plus compressor work. Its required duty increases modestly at the fixed condensing temperature; the cycle analysis alone does not determine whether its area must increase.

The expansion valve must pass more mass through a slightly smaller pressure drop, with different liquid properties and flashing behavior. Its opening, size, or calibration may need to change. The exact valve change requires refrigerant-specific flow data.

These results apply to the stated temperatures and efficiency. A physical system also depends on pressure losses, superheat, subcooling, compressor maps, and heat-exchanger conditions.

## References and download

- MAE 2210, *Automobile Air-Conditioning System: R-134a Baseline and Conversion to R-1234yf*, supplied assignment and baseline.
- [Climalife, R-1234yf thermodynamic property tables](https://climalife.com/wp-content/uploads/2022/09/uploadsproductmediadocumenthfo-r-1234yf-en-3.pdf), printed pages 145–148: saturation, volume, enthalpy, and entropy. Entropies are rounded to 0.001 kJ/(kg·K); extra arithmetic digits do not imply equivalent property accuracy.
- [Calculations (PDF)]({{ '/assets/thermo-handwritten.pdf' | relative_url }}).
