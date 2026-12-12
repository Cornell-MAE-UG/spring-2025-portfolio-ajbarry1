---
layout: project
title: Wind Turbine Blade Design & Optimization
description: Computational blade optimization and wind tunnel testing for MAE 4272
technologies: [Python, Blade Element Momentum Theory, Numerical Optimization, CAD, Wind Tunnel Testing]
image: /assets/images/mae4272-blade-design/wind-tunnel-rotor.jpg
imagealt: Manufactured three-blade turbine mounted in the wind tunnel
---

For MAE 4272 (Fluids and Heat Transfer Lab), my team redesigned a small-scale wind turbine to increase mechanical power output in variable wind conditions while operating at a fixed rotational speed. We retained the three-blade NACA 4412 rotor and redesigned the blade chord and twist distributions within a six-inch blade span, a two-inch axial dimension, and a 2,000 RPM operating limit.

I developed the Python-based blade design simulator and optimization workflow used to guide our design. The model combined Blade Element Momentum (BEM) theory with structural analysis, discretizing each blade into 20 radial stations to calculate aerodynamic loads, torque, power, and blade stresses. I used differential evolution to evaluate candidate chord and pitch distributions and operating speeds, and generated simulated power curves for the baseline and redesigned blades. Our initial design selection at 5 m/s predicted 1.84 W at 816 RPM, approximately 103% more than the baseline prediction of 0.903 W at 725 RPM.

![CAD model of the final six-inch blade]({{ "/assets/images/mae4272-blade-design/blade-cad.jpg" | relative_url }})

*Final blade CAD geometry incorporating the optimized chord and twist distributions.*

![Simulated power versus rotor speed at 5 m/s for the redesigned rotor and Blade 7 baseline]({{ "/assets/images/mae4272-blade-design/simulated-power-curves.svg" | relative_url }})

*Subsequent model sweep comparing simulated mechanical power at 5 m/s. Predictions at low rotational speeds include approximations for stall and extrapolated airfoil data.*

Our team tested the manufactured resin blades in a wind tunnel at 4.0, 4.5, and 5.0 m/s, varying the magnetic-particle brake load and recording steady-state torque and RPM to generate experimental power curves. At 4.5 m/s, the redesigned rotor achieved a maximum observed power of 0.98 W versus 0.38 W for Blade 7, a 158% increase. At 5.0 m/s, it reached 1.47 W, although the brake's voltage limit prevented us from accessing the full predicted operating range. The project demonstrated the value of model-driven design and highlighted the importance of incorporating actual test equipment limitations into optimization.
