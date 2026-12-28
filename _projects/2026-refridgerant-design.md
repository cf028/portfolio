---
layout: project
title: Automobile Air-Conditioning Refrigerant Conversion
description: Redesigning a 6.50 kW refrigeration cycle to replace R-134a with R-1234yf.
technologies:
  - Thermodynamics
  - Refrigeration Cycle Analysis
featured: true
order: 3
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

[Download the calculations (PDF)]({{ '/assets/thermo-handwritten.pdf' | relative_url }}?v=2)

**Property source:** [MAE 2210 R-1234yf Property Tables]({{ '/assets/R1234yf_Property_Tables_MAE2210_Textbook_Format.xlsx' | relative_url }}). The numerical summary uses the workbook’s Temperature Table and Superheated Vapor - Textbook sheets. The R-134a baseline is the one supplied in the assignment.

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
  <a href="{{ '/assets/images/automobile-ac-handwritten/a-pressures.jpg' | relative_url }}?v=2" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/a-pressures.jpg' | relative_url }}?v=2" width="648" height="249" alt="Handwritten saturation pressures, compressor pressure ratio, and percentage change." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

## Part B: Thermodynamic states

### Property lookups

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/a-properties.jpg' | relative_url }}?v=2" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/a-properties.jpg' | relative_url }}?v=2" width="690" height="210" alt="Handwritten table of saturation pressures, liquid and vapor enthalpies, and entropies." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

Saturation properties are taken from the course workbook’s Temperature Table: row 13 at 5°C and row 22 at 50°C.

### Compressor inlet and condenser outlet

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/b-states-1-3.jpg' | relative_url }}?v=2" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/b-states-1-3.jpg' | relative_url }}?v=2" width="969" height="258" alt="Handwritten properties for saturated vapor at state 1 and saturated liquid at state 3." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

### Expansion-valve outlet

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/b-expansion-valve.jpg' | relative_url }}?v=2" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/b-expansion-valve.jpg' | relative_url }}?v=2" width="954" height="228" alt="Handwritten isenthalpic valve relation and state 4 quality calculation." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

### Compressor outlet

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/b-compression.jpg' | relative_url }}?v=2" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/b-compression.jpg' | relative_url }}?v=2" width="954" height="339" alt="Handwritten state 2s quality and enthalpy calculation, followed by the actual discharge enthalpy from compressor efficiency." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

At the discharge pressure, the isentropic reference entropy lies between the saturated-liquid and saturated-vapor entropies, placing state 2s inside the saturation dome. The actual discharge enthalpy exceeds the saturated-vapor value, so state 2 is superheated.

### Discharge-temperature interpolation

The course workbook gives h = 398.3 kJ/kg at 13 bar and 55°C, and h = 395.8 kJ/kg at 14 bar and 55°C. Interpolate to the condenser pressure:

**h(13.023 bar, 55°C) = 398.3 + [(13.023 − 13)/(14 − 13)] × (395.8 − 398.3) = 398.2425 kJ/kg.**

At 50°C, the saturation row gives h<sub>g</sub> = 391.98 kJ/kg. Using the course-table discharge enthalpy:

**T₂ ≈ 50 + [(395.94333 − 391.98)/(398.2425 − 391.98)] × 5 = 53.16°C.**

### R-1234yf state table

<div class="project-table-scroll" markdown="1" style="overflow-x:auto;">

| State | Pressure (bar abs) | Temperature / phase | h (kJ/kg) | s (kJ/(kg·K)) | Quality or required volume |
|---|---:|---|---:|---:|---|
| 1: Compressor inlet | 3.73075 | 5°C; saturated vapor | 366.520 | 1.5987 | x = 1; v = 0.048235 m³/kg |
| 2s: Ideal reference outlet | 13.023 | 50°C; saturated mixture | 388.5875 | 1.5987 | x = 0.972222 |
| 2: Actual outlet | 13.023 | ≈53.16°C; superheated vapor | 395.9433 | ≈1.62156 | Quality not defined |
| 3: Condenser outlet | 13.023 | 50°C; saturated liquid | 269.850 | 1.2312 | x = 0 |
| 4: Valve outlet | 3.73075 | 5°C; saturated mixture | 269.850 | ≈1.25113 | x = 0.395850 |

</div>

State 2s is an efficiency reference rather than a state on the actual flow path. Entropy at state 2 is interpolated between the saturated value of 1.6092 kJ/(kg·K) and the pressure-interpolated 55°C value of 1.628724 kJ/(kg·K). At state 4, entropy follows the saturated-mixture relation using the calculated quality.

## Part C: System performance

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/c-flow-and-power.jpg' | relative_url }}?v=2" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/c-flow-and-power.jpg' | relative_url }}?v=2" width="972" height="477" alt="Handwritten calculations for refrigeration effect, mass flow, and compressor power." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/c-cop-and-heat.jpg' | relative_url }}?v=2" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/c-cop-and-heat.jpg' | relative_url }}?v=2" width="954" height="348" alt="Handwritten calculations for cooling COP, condenser heat rejection, and compressor inlet volume flow." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

## Part D: Conversion comparison

<figure class="handwritten-work">
  <a href="{{ '/assets/images/automobile-ac-handwritten/d-comparison.jpg' | relative_url }}?v=2" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/automobile-ac-handwritten/d-comparison.jpg' | relative_url }}?v=2" width="960" height="489" alt="Percentage comparisons of mass flow, volume flow, displacement, compressor power, COP, and condenser duty." loading="lazy" style="display:block;width:100%;height:auto;">
  </a>
</figure>

### Comparison table

| Performance quantity | R-134a baseline | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling capacity | 6.50 kW | 6.50 kW | Unchanged |
| Evaporator pressure | 3.626 bar abs | 3.73075 bar abs | +2.89% |
| Condenser pressure | 13.189 bar abs | 13.023 bar abs | −1.26% |
| Compressor pressure ratio | 3.64 | 3.49072 | −4.10% |
| Refrigeration effect | 129.20 kJ/kg | 96.670 kJ/kg | −25.18% |
| Mass flow | 0.05031 kg/s | 0.067239 kg/s | +33.65% |
| Compressor discharge enthalpy | 286.22 kJ/kg | 395.9433 kJ/kg | See reference-state note below |
| Compressor power | 1.79 kW | 1.97840 kW | +10.52% |
| Cooling COP | 3.63 | 3.28549 | −9.49% |
| Condenser heat rejection | 8.29 kW | 8.47840 kW | +2.27% |
| Compressor inlet volume flow | 10.19 m³/h | 11.67579 m³/h | +14.58% |
| Displacement relative to baseline | 1.000 | 1.14581 | +14.58% |

The percentages use the supplied rounded R-134a baseline. Absolute enthalpies from different refrigerants may use different reference states, so discharge enthalpy is listed without a percentage comparison.

### Operating-pressure changes

The evaporator pressure increases by 0.10475 bar (+2.89%), while condenser pressure decreases by 0.166 bar (−1.26%). The expansion-valve pressure drop decreases from 9.563 to 9.29225 bar.

### Engineering discussion

The lower refrigeration effect means more refrigerant mass must circulate for the same cooling load. The smaller inlet specific volume partly offsets this increase, but the compressor still needs more suction-volume capacity. At fixed speed and volumetric efficiency, this requires greater swept displacement. Total compressor power also rises, even though the work per kilogram falls, reducing the cooling COP.

The condenser must reject the cooling load plus compressor work. Its required duty increases modestly at the fixed condensing temperature; the cycle analysis alone does not determine whether its area must increase.

The expansion valve must pass more mass through a slightly smaller pressure drop, with different liquid properties and flashing behavior. Its opening, size, or calibration may need to change. The exact valve change requires refrigerant-specific flow data.

These results apply to the stated temperatures and efficiency. A physical system also depends on pressure losses, superheat, subcooling, compressor maps, and heat-exchanger conditions.

## References and download

- MAE 2210, *Automobile Air-Conditioning System: R-134a Baseline and Conversion to R-1234yf*, supplied assignment and baseline.
- [MAE 2210 R-1234yf Property Tables]({{ '/assets/R1234yf_Property_Tables_MAE2210_Textbook_Format.xlsx' | relative_url }}), course-provided workbook. Saturation values: Temperature Table, rows 13 and 22. Superheated values: Superheated Vapor - Textbook, cells Q1045 and D1079 for enthalpy and R1045 and E1079 for entropy. The workbook credits the 2025 ASHRAE Handbook—Fundamentals (SI) for saturation data and Chemours Opteon YF tables for superheated data.
- [Calculations (PDF)]({{ '/assets/thermo-handwritten.pdf' | relative_url }}?v=2).
