# Penetration Model Reference

In the refactored RiftStrike Ballistic System, penetration mechanics form a core aspect of terminal ballistics simulation, focusing on realistic material interaction under high-velocity impacts.

The model combines energy dissipation principles with failure criteria derived from material science, ensuring outcomes reflect physical plausibility without oversimplification.

> [!IMPORTANT]  
> This description remains at a conceptual level to illustrate the underlying reasoning and design choices, without exposing detailed computational steps or thresholds that could facilitate replication.

## Key Principles

- **Bidirectional Material Coupling**  
  Outcomes depend on properties from both the impacting entity (projectile or bullet) and the target surface.  
  For instance, the projectile's material influences initial deformation and energy transfer, while the target's resistance shapes the overall failure mode.

- **Failure Criteria Integration**  
  The approach incorporates yield and fracture mechanics, drawing on elastic and plastic deformation behaviors to determine if penetration occurs and how deeply it progresses.  
  This includes considerations of stress concentrations and crack initiation, modulated by the interplay between the two materials.

- **Energy Accounting**  
  Kinetic energy is tracked and dissipated progressively during traversal, accounting for cumulative effects across material layers.

## Influencing Factors

Several elements are factored into the evaluation to capture real-world variability:

- **Angle of Incidence**  
  Oblique impacts increase effective path length and alter stress distribution, potentially leading to deflection or reduced depth compared to perpendicular strikes.

- **Material-Specific Traits**  
  From the target: density affects inertia, while strengths (tensile, compressive, shear) and toughness dictate failure thresholds. Elastic parameters help model initial response.  
  From the projectile: Similar properties allow for mutual deformation, where a softer projectile might yield before penetrating a harder target.

- **Dynamic Effects**  
  Rate-dependent behavior adjusts for impact speed, enhancing realism in high-strain scenarios.  
  Additional considerations include surface conditions and any particulate/fluid flags that modify resistance.

## Fidelity Levels

- **Basic Mode**  
  Relies on simplified thresholds like minimum energy or resistance values for quick evaluation.

- **Detailed Mode**  
  Engages full bidirectional analysis, incorporating all material traits for more nuanced results.  
  This is the primary mode, though it may yield unexpected behavior for extreme cases (e.g., targets with unusually low stiffness and of a certain thickness. Fluid is the issue I am reffering to).

> [!WARNING]  
> Results are tuned for typical small-arms and common armament scenarios and may require calibration for outliers.

This model demonstrates a balanced approach to computational efficiency and physical accuracy, prioritizing material science fundamentals in real-time contexts.

> Related concepts → [[Materials-Reference]] (property sets), [[Underlying-Maths]]

## Footer Disclaimer
This page provides conceptual overviews only. See the [LICENSE](https://github.com/Unicorn-Wizard/RiftStrikeBallisticSystem/wiki/LICENSE) and home page disclaimer for usage restrictions.