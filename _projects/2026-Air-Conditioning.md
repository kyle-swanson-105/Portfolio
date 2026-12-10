---
layout: project
title: Automobile Air-Conditioning System
description: "A thermodynamic analysis of converting an automotive A/C system from R-134a to R-1234yf while maintaining 6.50 kW of cooling capacity."
technologies:
featured: true   # change to true to always show this project on your home page
---

For my MAE 2210 thermodynamics project at Cornell, I’m evaluating how switching from R-134a to R-1234yf affects the performance of an automobile air-conditioning system. The replacement system must deliver **6.50 kW of cooling** with the evaporator at **5 °C** and the condenser at **50 °C**. Both cycles use a compressor isentropic efficiency of **75%**.

## Cycle analysis

I use refrigerant property tables and interpolation to determine the operating pressures and thermodynamic states at the compressor, condenser, expansion valve, and evaporator. From those state properties, I calculate the required refrigerant mass flow rate, compressor power, cooling coefficient of performance, and condenser heat rejection, then compare them with the R-134a baseline.

## Component implications

I compare the compressor inlet volumetric flow rates to estimate how much compressor displacement would need to change at the same speed and volumetric efficiency. I also compare the required mass flow rates and operating pressures to assess whether the expansion valve would need to be resized or adjusted to maintain the same cooling capacity.

<h2>Project Calculations</h2>

<iframe
  src="{{ '/assets/pdfs/portfolio-project-calculations.pdf' | relative_url }}#view=FitH"
  title="Automobile air-conditioning system project calculations"
  style="width: 100%; height: 480px; border: 1px solid #ccc;"
  loading="lazy">
</iframe>

<p>
  <a href="{{ '/assets/pdfs/portfolio-project-calculations.pdf' | relative_url }}"
     target="_blank" rel="noopener">
    Open the full calculations PDF
  </a>
</p>