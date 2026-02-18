# RiftStrike Mini
# 2.5D Standalone Terminal Ballistics Simulator — Technical Overview

> [!NOTE]  
> This page serves as a high-level overview for the 2.5D standalone variant. It is written in deliberately neutral language to demonstrate design reasoning and independance compared to the game engine plugin versions of it.

Following architectural refinement and refactoring, the RiftStrike Ballistic System includes a dedicated 2.5D standalone variant: a lightweight self-contained terminal ballistics simulator.

This variant focuses on numerical precision, rapid parameter exploration, and clear visual/quantitative output for ballistic analysis and calibration tasks. It preserves the same foundational physics, material-science principles, bidirectional failure mechanics, progressive drag/environment modelling, and numerical integration approach as the main system.
Real world accuracy is key and priority in its design and implementation.

> [!NOTE]  
> This project is still in development. Visuals and UI that you see in the images are not final. UI and visuals is not my strongest skill. I go by function over form.


<img width="640" height="320" alt="Dev_Image" src="https://github.com/user-attachments/assets/2e36b77d-963c-423e-b8d6-8ab80fb514a7" />



## Data Handling

No projectiles or materials are embedded or hardcoded.

All simulation parameters are loaded from external JSON files at runtime. Materials and Projectiles reside in individual files under `Data'
Runtime logic always processes real user-provided JSON data.

Material and projectile properties follow the exact definitions, units, and application rules documented in the main system’s sources. They directly influence stress-strain response, failure criteria, energy absorption, ricochet probability, and terminal effects.

## Module Structure

The simulator is organised into focused modules, implemented in priority order.

RiftStrikeBallistics handles core simulation orchestration. It manages projectile initialisation, time-stepping, 2.5D trace integration, and launch/impact handling.

RSContactMechanics covers detailed penetration and contact modelling. It accounts for strain-rate effects, tensor-based stress analysis, failure criteria, and deformation/fracture behaviour.

RiftStrikeEditor provides UI utilities. It includes property inspectors, debug visualisation tools, and configuration views. Editor code is referenced only for exposure patterns.

## Primary Capabilities

The simulator supports realistic projectile flight with environmental effects. These include drag, gravity, wind, humidity, temperature, and altitude.

It handles arbitrary layered target simulation. Any number of layers is possible. Materials and thicknesses can vary. Air gaps are supported.

It offers comprehensive parameter control. Range, muzzle velocity, impact angle, projectile selection, and environment are adjustable. Instant and real-time modes are available.

It provides 2.5D side-view visualisation. Layered cross-sections are displayed. Tracers use velocity-dependent colour gradients. Spall and fragment particles are shown. Entry and exit markers are included.

It presents quantitative results. Penetration depth is calculated. Residual velocity is tracked. Energy transfer is reported. Ricochet angles are determined.

It includes export options. Results can be saved as CSV.

It offers extensibility points. Future modelling, batch processing, and automation are anticipated.

<img width="640" height="320" alt="Dev_Image2" src="https://github.com/user-attachments/assets/0d8ad44d-cb07-45af-8147-6cc01dbf5a80" />


This 2.5D standalone simulator maintains the same physical accuracy and material reasoning as the main system. It is optimised for lightweight desktop execution and rapid iterative analysis.

## Footer Disclaimer
This page provides conceptual overviews only. See the [LICENSE](https://github.com/Unicorn-Wizard/RiftStrikeBallisticSystem/wiki/LICENSE) and home page disclaimer for usage restrictions.