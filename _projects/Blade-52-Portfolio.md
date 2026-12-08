---
layout: default
title: "Wind Turbine Blade Design"
subtitle: "MAE 4272 · Fluids and Heat Transfer Lab"
permalink: /projects/Wind-Turbine-Blade-Design/
image: assets/images/Blade_52_clipart.png
---

![blade 52 clipart]({{ "/assets/images/Blade_52_clipart.png" | relative_url }}){: style="width: 550px"}


# Blade 52 | Wind Turbine Blade Design

*Cornell University · MAE 4272 · Fall 2026*

Our team designed, 3D printed, and wind tunnel tested a three bladed rotor to generate shaft power under the size, wind speed, and brake load limits of Cornell’s Big Blue wind tunnel. We used a Weibull model of the assigned wind conditions to select 4.78 m/s as the most probable wind speed and designed the blade geometry for a rotor speed of 1,300 rpm.

## Design Process

We selected the cambered NACA 4412 airfoil for its lift to drag potential and the availability of aerodynamic data. We calculated chord and pitch at 20 stations along the span. The blade twisted from root to tip to maintain a target angle of attack of 9° at the design point as the local relative airflow changed along the span. We tapered the chord from 1.73 in at the root to 0.98 in at the tip. The wider root accommodated higher bending loads, while the narrower tip reduced aerodynamic loading and retained enough area to generate torque.

![Fusion CAD model of Blade 52 with root and tip airfoil sections]({{ "/assets/images/blade-52-cad.png" | relative_url }}){: style="width: 550px"}

*Figure 1. Blade 52 CAD model showing the taper and the change in pitch between the root and tip.*

## Testing & Results

We tested the rotor at 4.50, 4.78, and 5.50 m/s. At each wind speed, we increased brake load in steps, let the rotor settle, and took three speed and torque readings per step. We calculated shaft power by multiplying brake torque by angular speed. The highest measured power increased from 1.33 W to 1.80 W to 2.17 W across the three wind speeds. At 4.78 m/s, the rotor stalled near 1,590 rpm as it slowed under load, ending the sweep about 290 rpm above the design target. At 5.50 m/s, the brake’s heat dissipation limit ended the sweep before we could establish the true power peak. The early stall motivated us to consider a lower target angle of attack in the next design.

![Assembled three bladed Blade 52 rotor mounted on its test shaft]({{ "/assets/images/blade-52-rotor.png" | relative_url }}){: style="width: 550px"}

*Figure 2. The 3D printed rotor mounted on its test shaft.*

![Measured shaft power versus rotor speed at 4.50, 4.78, and 5.50 meters per second]({{ "/assets/images/blade-52-power-curves.png" | relative_url }}){: style="width: 550px"}

*Figure 3. Measured shaft power at three tunnel speeds. The dashed lines mark the design speed, observed stall thresholds, and brake heat dissipation limit.*

## My Contribution

I presented the design objective and explained what the wind tunnel results meant for the next iteration, including how stall cut the design speed test short. I also helped calculate the initial chord lengths and pitch angles along the blade span, then used those dimensions to build the Blade 52 CAD model in Autodesk Fusion. I also presented our design objective and explained how the stall we observed in the wind tunnel shaped our proposed redesign.

**Tools used by the team** · Autodesk Fusion, wind tunnel, torque brake

<a href="{{ '/projects/' | relative_url }}" class="back-arrow">
  <i class="bi bi-arrow-left-circle-fill" aria-hidden="true"></i> Back to Projects
</a>
