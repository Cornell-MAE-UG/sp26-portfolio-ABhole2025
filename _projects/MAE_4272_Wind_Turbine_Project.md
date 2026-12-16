---
layout: project
title: "Wind Turbine Blade Design and Testing – MAE 4272"
description: "Aerodynamic design, CAD modeling, and experimental testing of a 3D-printed wind turbine."
technologies: ["Autodesk Fusion 360", "3D Printing", "Aerodynamic Analysis", "Wind Tunnel Testing"]
image: /assets/blade_cad.png
---

## <span style="color:#A7BADB;">Project Overview</span>

For my class **MAE 4272: Fluids and Heat Transfer Laboratory**, my team designed and tested a three-bladed wind turbine to maximize shaft power. Using a provided Weibull wind velocity distribution, we selected a design wind speed of **4.78 m/s** and a target rotational speed of **1,300 RPM**.

---

## <span style="color:#A7BADB;">Design Process</span>

We selected a **NACA 4412 airfoil** and calculated blade chord and pitch at 20 radial stations. Using Autodesk Fusion 360, we developed a tapered and twisted blade geometry to balance aerodynamic performance, structural integrity, and manufacturing constraints. The final 6-inch blade was manufactured using 3D printing.

<img src="{{ '/assets/blade_cad.png' | relative_url }}"
     alt="Final wind turbine blade CAD model"
     class="project-image">

*Final CAD model of the tapered and twisted blade.*

---

## <span style="color:#A7BADB;">Testing and Results</span>

We conducted wind tunnel testing at 4.50, 4.78, and 5.50 m/s, varying the applied brake torque and analyzing shaft power as a function of rotational speed. Our design achieved a maximum measured power of **2.17 W** and produced **3.5 times the maximum measured power of the reference blade** at 4.50 m/s. Premature stall prevented us from reaching the intended rotational speed, highlighting limitations in our low-Reynolds-number aerodynamic model.

<img src="{{ '/assets/power_overlay.png' | relative_url }}"
     alt="Experimental power curves"
     class="project-image">

*Measured shaft power at three wind speeds.*

<img src="{{ '/assets/blade_comparison.png' | relative_url }}"
     alt="Performance comparison with reference blade"
     class="project-image">

*Performance comparison against the reference blade at 4.50 m/s.*

---

## <span style="color:#A7BADB;">My Contribution</span>

While the design process was highly collaborative, my primary contributions focused on experimental planning, testing, and quality assurance. I played a significant role in developing the experimental protocol and conducting wind tunnel tests, systematically increasing and decreasing wind speeds to evaluate turbine performance under varying operating conditions. 

---

[View the full project report (PDF)]({{ "/assets/Final_Report_MAE_4272.pdf" | relative_url }})

