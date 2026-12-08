---
layout: project
title: Automobile Air-Conditioning System Analysis
description: Class project analysing refrigerant change effects
technologies:
  - Python
featured: true   # change to true to always show this project on your home page
image: /assets/images/refrigerant-cycle.png
imagealt: Diagram showing all four sequences that the refrigerant follows
---

In my Thermodynamics class I was assigned a project where I need to solve for and compare the qualities of one refrigerant to another.

I would first need to to determine the operating pressures of R-1234yf:

Evaporator pressure at 5 degress celcius: 3.73 bar

Condenser pressure at 50 degress ceclius: 13.02 bar

Compressor pressure ratio: 3.491


Continuing, I calculated the necessary values of refrigerant R-1234yf at each state:

| Property | State 1 | State 2s | State 2 | State 3 | State 4 |
|---|---|---|---|---|---|
| Pressure (bar abs.) | 3.73 | 13.02 | 13.02 | 13.02 | 3.73 |
| Temperature (°C) | 5 | 50 | — | 50 | 5 |
| Enthalpy (kJ/kg) | 366.52 | 388.56 | 395.91 | 269.85 | 269.85 |
| Entropy (kJ/kg·K) | 1.5987 | 1.5987 | — | 1.2312 | — |
| Specific volume (m³/kg) | 0.0482 | — | — | — | — |
| Quality (x) | 1 | 0.972 | 1 | 0 | 0.396 |
| Phase | Saturated vapor | Two-phase mixture | Superheated vapor | Saturated liquid | Two-phase mixture |

Afterwards, I calculated the system's performance quantities:

Refrigeration effect: 96.67 KJ/Kg

Required mass flow rate: 0.06724 Kg/s

Compressor power: 1.976 KW

Cooling COP: 3.289

Condenser heat-rejection rate: 8.476 KW

Compressor inlet volumetric flow rate: 0.00324 m³/s


Comparison Table between R-134a and R-1234yf:

| Quantity | Unit | R-134a | R-1234yf | Change (%) |
|---|---|---:|---:|---:|
| Refrigerant mass flow rate | kg/s | 0.05031 | 0.06724 | +33.65 |
| Compressor inlet volume flow | m³/s | 0.002830 | 0.003240 | +14.49 |
| Relative compressor displacement | — | 1.0000 | 1.1449 | +14.49 |
| Compressor power | kW | 1.79 | 1.976 | +10.39 |
| Cooling COP | — | 3.63 | 3.289 | -9.39 |
| Condenser heat rejection | kW | 8.29 | 8.476 | +2.24 |
| Evaporator pressure | bar abs. | 3.626 | 3.73 | +2.87 |
| Condenser pressure | bar abs. | 13.189 | 13.02 | -1.28 |

Finally, although the cooling capacity and evaporator temperatures remain unchanged, changing refrigerants would cause significant changes in the performance requirements of the new system. Both the required mass flow rate and inlet volumetric flow rate increase, and it cannot be guaranteed that the original compressor and expansion valve may meet these new flow requirements. Additionally, other values like the compressor displacement and the compressor power increase by 14.49% and 10.39%, respectively. These changes in system performance would require an analysis of the original compressor and expansion valve to ensure that the air-conditioning system works as safely and efficiently as possible. 

Handwritten calculations:
![Handwritten calculations]({{ "/assets/images/refrigerant-calculations.png" | relative_url }})