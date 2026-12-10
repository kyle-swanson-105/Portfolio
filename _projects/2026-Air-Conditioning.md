---
layout: project
title: Automobile Air-Conditioning System
description: "A thermodynamic analysis of converting an automotive A/C system from R-134a to R-1234yf while maintaining 6.50 kW of cooling capacity."
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/automobile-ac-system.webp
imagealt: "Diagram of an automotive air-conditioning system showing the compressor, condenser, drier, expansion valve, and evaporator."
---

For my MAE 2210 thermodynamics project at Cornell, I’m evaluating how switching from R-134a to R-1234yf affects the performance of an automobile air-conditioning system. The replacement system must deliver **6.50 kW of cooling** with the evaporator at **5 °C** and the condenser at **50 °C**. Both cycles use a compressor isentropic efficiency of **75%**.

## Cycle analysis

I use refrigerant property tables and interpolation to determine the operating pressures and thermodynamic states at the compressor, condenser, expansion valve, and evaporator. From those state properties, I calculate the required refrigerant mass flow rate, compressor power, cooling coefficient of performance, and condenser heat rejection, then compare them with the R-134a baseline.

## Component implications

I compare the compressor inlet volumetric flow rates to estimate how much compressor displacement would need to change at the same speed and volumetric efficiency. I also compare the required mass flow rates and operating pressures to assess whether the expansion valve would need to be resized or adjusted to maintain the same cooling capacity.

## Part A: R-1234yf Operating Pressures

![Handwritten calculations for the evaporator pressure, condenser pressure, and compressor pressure ratio]({{ '/assets/images/part-a-calculations.webp' | relative_url }})

These are my handwritten calculations for the evaporator pressure, condenser pressure, and compressor pressure ratio in an automotive air-conditioning system using R-1234yf. I used linear interpolation in the refrigerant property tables to find the operating pressures at 5°C and 50°C. Dividing the condenser pressure by the evaporator pressure gave a compressor pressure ratio of approximately 3.49.

## Part B: R-1234yf Thermodynamic States

![Handwritten calculations for the four thermodynamic states of the R-1234yf refrigeration cycle]({{ '/assets/images/part-b-calculations.webp' | relative_url }})

These are my handwritten calculations for the four thermodynamic states of the R-1234yf refrigeration cycle. I used refrigerant property tables and the constant-enthalpy assumption across the expansion valve to find a vapor quality of about 39.6% at the valve outlet. I then used the compressor’s isentropic efficiency to calculate the actual outlet enthalpy and determine that the refrigerant leaves the compressor as a superheated vapor.

## Part C: R-1234yf System Performance

![Handwritten calculations for the refrigeration effect, refrigerant flow rates, compressor power, cooling coefficient of performance, and condenser heat rejection]({{ '/assets/images/part-c-calculations.webp' | relative_url }})

These are my handwritten calculations for the performance of an automotive air-conditioning system using R-1234yf. I used refrigerant enthalpy differences to calculate the refrigeration effect, mass flow rate, and compressor power. The system delivers 6.50 kW of cooling with about 2.00 kW of compressor power, giving a cooling coefficient of performance of 3.25.