---
layout: project
title: Automobile Air-Conditioning System
description: "A thermodynamic analysis of converting an automotive A/C system from R-134a to R-1234yf while maintaining 6.50 kW of cooling capacity."
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/automobile-ac-system.webp
imagealt: "Diagram of an automotive air-conditioning system showing the compressor, condenser, drier, expansion valve, and evaporator."
---

## Project Overview

For my MAE 2210 thermodynamics project at Cornell, I’m evaluating how switching from R-134a to R-1234yf affects the performance of an automobile air-conditioning system. The replacement system must deliver 6.50 kW of cooling with the evaporator at 5 °C and the condenser at 50 °C. Both cycles use a compressor isentropic efficiency of 75%.

## Cycle analysis

I use refrigerant property tables and interpolation to determine the operating pressures and thermodynamic states at the compressor, condenser, expansion valve, and evaporator. From those state properties, I calculate the required refrigerant mass flow rate, compressor power, cooling coefficient of performance, and condenser heat rejection, then compare them with the R-134a baseline.


## Part A: R-1234yf Operating Pressures

![Handwritten calculations for the evaporator pressure, condenser pressure, and compressor pressure ratio]({{ '/assets/images/part-a-calculations.webp' | relative_url }})

These are my handwritten calculations for the evaporator pressure, condenser pressure, and compressor pressure ratio in an automotive air-conditioning system using R-1234yf. I used linear interpolation in the refrigerant property tables to find the operating pressures at 5°C and 50°C. Dividing the condenser pressure by the evaporator pressure gave a compressor pressure ratio of approximately 3.49.

## Part B: R-1234yf Thermodynamic States

![Handwritten calculations for the four thermodynamic states of the R-1234yf refrigeration cycle]({{ '/assets/images/part-b-calculations.webp' | relative_url }})

These are my handwritten calculations for the four thermodynamic states of the R-1234yf refrigeration cycle. I used refrigerant property tables and the constant-enthalpy assumption across the expansion valve to find a vapor quality of about 39.6% at the valve outlet. I then used the compressor’s isentropic efficiency to calculate the actual outlet enthalpy and determine that the refrigerant leaves the compressor as a superheated vapor.

## Part C: R-1234yf System Performance

![Handwritten calculations for the refrigeration effect, refrigerant flow rates, compressor power, cooling coefficient of performance, and condenser heat rejection]({{ '/assets/images/part-c-calculations.webp' | relative_url }})

These are my handwritten calculations for the performance of an automotive air-conditioning system using R-1234yf. I used refrigerant enthalpy differences to calculate the refrigeration effect, mass flow rate, and compressor power. The system delivers 6.50 kW of cooling with about 2.00 kW of compressor power, giving a cooling coefficient of performance of 3.25.

## Part D: R-134a vs. R-1234yf Comparison

![Handwritten table comparing R-134a and R-1234yf refrigeration performance, including flow rates, compressor power, cooling COP, and operating pressures]({{ '/assets/images/part-d-comparison.webp' | relative_url }})

**8.** R-1234yf absorbs less heat per kilogram in the evaporator, so it requires 33.75% more refrigerant mass flow to deliver the same 6.50 kW of cooling at the same evaporator temperature. The compressor must handle 14.58% more inlet volume flow, so it needs 14.58% greater displacement if its speed and volumetric efficiency stay the same. The expansion valve must pass the higher mass flow across a smaller pressure drop (9.294 bar instead of 9.563 bar), so it may need a different setting or size.

This is my handwritten comparison of R-134a and R-1234yf at the same cooling capacity. I calculated each percentage change using R-134a as the baseline. With R-1234yf, the compressor requires 11.62% more power and the cooling coefficient of performance drops from 3.630 to 3.253.

## Conclusion: Recommended Refrigerant

Based on my calculations, I recommend **R-134a** for this automotive air-conditioning system. Both refrigerants meet the 6.50 kW cooling target, but R-134a requires 1.790 kW of compressor power compared with 1.998 kW for R-1234yf. R-134a also achieves a higher cooling coefficient of performance (3.630 vs. 3.253) and requires a lower refrigerant mass flow rate. Under the conditions analyzed, R-134a delivers the same cooling capacity with less compressor power.