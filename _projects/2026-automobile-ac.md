---
layout: project
title: Automobile AC System
description: Thermodynamics course project.
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/thermo-cycle-diagram.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---





For a class, we were asked to redesign an automobile ait-conditioning system using R-1234yf instead of R-134a. The redesign system is required to have the same evaporator cooling capacity, 6.50kW, while operating at the same evaporator and condenser saturation temperatures, 5℃ and 50℃.  

Using R-1234yf refrigerant property tables and vapor-compression refrigeration cycle equations, I determined the operating pressures, compressor pressure ratio, and thermodynamic properties at each state in the refrigeration cycle.

![Pressure and state calculations]({{ "/assets/images/thermo-parts-a-and-b.jpg" | relative_url }}){: .inline-image-1}
![R-1234yf thermodynamic states]({{ "/assets/images/thermo-state-table.jpg" | relative_url }}){: .inline-image-1}

Using the calculated thermodynamic state properties, I evaluated the refrigeration effect, required refrigerant mass flow rate, compressor power, cooling coefficient of performance (COP), condenser heat rejection, and compressor inlet volumetric flow rate.

![R-1234yf system performance values calculations]({{ "/assets/images/thermo-part-c.jpg" | relative_url }}){: .inline-image-1}

The calculated performance quantities were then compared against the R-134a baseline to assess the implications of the refrigerant conversion.

![R-134a and R-1234yf performance quantities comparison]({{ "/assets/images/thermo-Comparison-Table.jpg" | relative_url }}){: .inline-image-1}

Although the cooling capacity and evaporator and condenser temperatures remain constant, converting the system from R-134a to R-1234yf requires several component changes. To maintain the required cooling capacity, a larger compressor displacement would be necessary if compressor speed and volumetric efficiency remained unchanged. The expansion valve may also require resizing or recalibration to accommodate the increased refrigerant mass flow rate and changes in operating pressures. 

This analysis of the automobile AC system demonstrates that refrigerant conversion is not necessarily a direct substitution. Differences in thermodynamic properties can significantly influence component sizing, energy efficiency, and overall system performance, even under identical cooling requirements.
