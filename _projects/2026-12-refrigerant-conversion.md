---
layout: project
title: "Automotive A/C Refrigerant Conversion"
description: "How does switching from R-134a to R-1234yf affect the compressor needed to deliver 6.50 kW of cooling?"
technologies:
  - Thermodynamic property tables
  - Vapor-compression cycle analysis
featured: true
image: "/assets/images/thermo/Automotive AC refrigerant conversion.png"
imagealt: "Automotive A/C compressor on a workbench with a condenser behind it"
---

## Project overview

For my MAE 2210 thermodynamics project, I analyzed what would happen if an automotive air-conditioning system switched from R-134a to R-1234yf. My goal was to determine how much refrigerant the compressor would need to move and how much power it would draw to deliver the same **6.50 kW of cooling**.

I modeled a steady-flow cycle with an evaporator temperature of 5°C, a condenser temperature of 50°C, and a compressor isentropic efficiency of 75%. I assumed saturated vapor entered the compressor, saturated liquid left the condenser, and pressure losses in the refrigerant lines were negligible.

## Part A — Operating pressures

I used the R-1234yf saturation table to find the operating pressures at the two specified temperatures. At 5°C, the evaporator pressure was **3.73 bar absolute**. At 50°C, the condenser pressure was **13.02 bar absolute**. Dividing the high-side pressure by the low-side pressure gave a compressor pressure ratio of **3.49**, slightly below the R-134a baseline of 3.64.

![Part A handwritten operating pressure and pressure ratio calculations]({{ '/assets/images/thermo/IMG_0883.jpg' | relative_url }})

## Part B — Thermodynamic states

I followed the refrigerant through the four components of the cycle. Two states came directly from the property tables. At the compressor inlet, the saturated vapor had an enthalpy of **366.52 kJ/kg**. At the condenser outlet, the saturated liquid had an enthalpy of **269.85 kJ/kg**.

To find the compressor outlet, I first calculated the ideal outlet state, **2s**, by holding entropy constant as the pressure increased. I then used the compressor’s 75% isentropic efficiency to calculate the actual outlet enthalpy. It reached **395.94 kJ/kg**, above the saturated vapor enthalpy at the discharge pressure. This showed that the refrigerant left the compressor as superheated vapor.

Across the expansion valve, the pressure dropped while enthalpy stayed constant. At the evaporator inlet, I calculated a vapor mass fraction of **0.396**. About 40% of the refrigerant mass was already vapor, and the remaining liquid could evaporate as it absorbed heat from the cabin.

![Part B handwritten thermodynamic state calculations, page 1 of 3]({{ '/assets/images/thermo/IMG_0884.jpg' | relative_url }})

![Part B handwritten thermodynamic state calculations, page 2 of 3]({{ '/assets/images/thermo/IMG_0885.jpg' | relative_url }})

![Part B handwritten thermodynamic state calculations, page 3 of 3]({{ '/assets/images/thermo/IMG_0886.jpg' | relative_url }})

### R-1234yf state table

| State | Location or condition | Pressure (bar absolute) | Enthalpy (kJ/kg) |
| --- | --- | ---: | ---: |
| 1 | Compressor inlet, saturated vapor | 3.73 | 366.52 |
| 2s | Ideal compressor outlet, liquid–vapor mixture | 13.02 | 388.59 |
| 2 | Actual compressor outlet, superheated vapor | 13.02 | 395.94 |
| 3 | Condenser outlet, saturated liquid | 13.02 | 269.85 |
| 4 | Expansion valve outlet, liquid–vapor mixture | 3.73 | 269.85 |

## Part C — System performance

I used the state table to calculate how much cooling each kilogram of refrigerant provided. The enthalpy rose from 269.85 to 366.52 kJ/kg across the evaporator, so each kilogram absorbed **96.67 kJ**. Dividing the required cooling capacity of 6.50 kW by that value gave a refrigerant mass flow of **0.06724 kg/s**.

Next, I multiplied the mass flow by the actual enthalpy rise across the compressor. The compressor required **1.98 kW**, giving a cooling coefficient of performance (COP) of **3.29**. This means the system removed 3.29 kW of heat from the cabin for every 1 kW supplied to the compressor.

![Part C handwritten system performance calculations, page 1 of 2]({{ '/assets/images/thermo/IMG_0887.jpg' | relative_url }})

![Part C handwritten system performance calculations, page 2 of 2]({{ '/assets/images/thermo/IMG_0890.jpg' | relative_url }})

I checked the result using an energy balance. The condenser had to reject both the **6.50 kW** absorbed from the cabin and the **1.98 kW** supplied to the compressor. Their sum, **8.48 kW**, matched the heat rejection I calculated from the refrigerant’s enthalpy drop across the condenser.

## Part D — Refrigerant comparison

I compared the two refrigerants at the same cooling load. The largest change was in mass flow. Each kilogram of R-134a absorbed 129.20 kJ in the evaporator, while each kilogram of R-1234yf absorbed 96.67 kJ. To make up that difference, the redesigned system had to circulate **33.65% more refrigerant mass per second**.

| Quantity | R-134a baseline | R-1234yf redesign |
| --- | ---: | ---: |
| Cooling capacity (kW) | 6.50 | 6.50 |
| Compressor pressure ratio | 3.64 | 3.49 |
| Heat absorbed in evaporator (kJ/kg) | 129.20 | 96.67 |
| Refrigerant mass flow (kg/s) | 0.05031 | 0.06724 |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 |
| Compressor power (kW) | 1.79 | 1.98 |
| Cooling COP | 3.63 | 3.29 |
| Condenser heat rejection (kW) | 8.29 | 8.48 |

![Part D handwritten refrigerant comparison, page 1 of 3]({{ '/assets/images/thermo/IMG_0891.jpg' | relative_url }})

![Part D handwritten refrigerant comparison, page 2 of 3]({{ '/assets/images/thermo/IMG_0893.jpg' | relative_url }})

![Part D handwritten refrigerant comparison, page 3 of 3]({{ '/assets/images/thermo/IMG_0894.jpg' | relative_url }})

## Conclusion

My calculations showed that R-1234yf could deliver the required **6.50 kW of cooling** under the modeled conditions. To size the compressor, I had to convert mass flow into inlet volume flow. Because the R-1234yf vapor was denser at the inlet, the 33.65% increase in mass flow translated to a **14.58% increase in volume flow**. At the same compressor speed and volumetric efficiency, the redesign would therefore need about **15% more displacement**.

The redesign would also require about **0.19 kW more compressor power**. Before selecting hardware, I would check that the expansion valve could pass the increased mass flow and that the condenser could reject **8.48 kW** of heat.