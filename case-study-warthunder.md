
# Case Study: War Thunder – Ballistic and Penetration/Armor Systems

**Game**       | War Thunder  
**Developer**  | Gaijin Entertainment  
**Release**    | 2013 / ongoing (major balance & penetration updates through 2026)  
**Genre**      | Combined-arms MMO vehicle combat (ground/air realistic battles)  
**Case Studied State** | As of latest patches (2026) – formula-based penetration with volumetric armor, normalization, and community-reported drag/gravity behaviour

## Overview

War Thunder places heavy emphasis on vehicle combat where ballistic performance and armor interaction directly determine outcomes in realistic battles. Projectiles follow simplified yet effective trajectories influenced by gravity and basic drag, while penetration relies on a transparent, formula-driven system introduced in the 2019 ballistic overhaul and refined in subsequent years.  

The model uses real-world-derived equations (DeMarre for most AP/APCR types, Lanz-Odermatt for APFSDS) to compute penetration at any distance and angle. Armor is treated volumetrically, allowing shells to interact with multi-layer or angled plates in a way that feels more authentic than simple line-of-sight thickness checks.  

Normalization modifies effective plate thickness for angled impacts without actually curving the shell path, creating a fast-paced yet tactical meta where positioning, ammunition choice, and range matter significantly. Ricochets, spall, and post-penetration effects add further depth, though the system retains some arcade concessions for playability across its vast vehicle roster.

## Part 1 – Detailed Examination

### 1.1 Ballistic Model
Projectiles experience gravity-induced drop and velocity decay over distance, producing realistic-looking ballistic arcs especially noticeable on long-range tank or anti-air engagements. Drag is present but simplified to maintain responsive gameplay rather than full Mach-dependent or spatially varying wind simulation. Flight time and drop are calculated continuously for every shell up to several kilometres.  

Ricochet occurs on sufficiently oblique impacts, with probability and residual velocity depending on shell type, angle, and armor material. Environmental factors such as wind are absent; the focus remains on shooter skill and range estimation. Standout features include fragmentation and overpressure from HE shells, plus visible tracers for select ammunition.

### 1.2 Penetration & Armor System
Armor is classified by material (RHA, cast, rolled, composite, spaced) and thickness, with volumetric modelling allowing shells to strike edges, corners, or layered structures realistically. Penetration follows formula-based calculations that scale with impact velocity, shell mass, calibre, and nose shape.  

Angle of incidence increases effective thickness via line-of-sight, further modified by shell-specific normalization that reduces the angle penalty for certain AP types (sharp-nosed shells normalize more effectively than blunt). Probabilistic elements are minimal; outcomes are largely deterministic once velocity and angle are known. Post-penetration effects include spall generation, crew/module damage, and occasional shell breakup or ricochet inside the vehicle. Ammunition types show clear differentiation: AP/APBC excel at angled steel, APCR/HVAP trade velocity for penetration at range, APFSDS maintains high performance against modern composites.

Armor degradation is limited; repeated hits on the exact same spot do not progressively weaken plates in the current model, though volumetric interactions can create new weak points through partial damage.

### 1.3 Strengths, Weaknesses & Trade-offs
The formula-based approach delivers high transparency and historical accuracy for thousands of vehicles without manual per-shell tuning, supporting the game’s enormous content scope. Volumetric armor and normalization create satisfying “skill shots” against angled or composite targets.  

However, the lack of advanced environmental drag, material fatigue, or true path deviation on edge strikes can feel arcade-like at extreme ranges or unusual geometries. Player feedback often highlights frustration with non-degrading armor and occasional “magic” penetrations through corners as Common feedback notes frustrations like inconsistent non-penetration at plate joints, turret rings, edges, or shells "swallowed" by volumetrics without effect. The balance prioritises accessible, fast-paced combined-arms gameplay over ultra-realistic terminal ballistics, resulting in a meta where ammunition selection and angling remain critical yet forgiving enough for broad appeal.

## Part 2 – Comparison to Riftstrike

Riftstrike employs deterministic physics-based simulation (layered materials, env modifiers like altitude/temp/humidity/wind, modular degradation, minimal RNG) for tactical depth. Comparisons highlight philosophical differences: War Thunder prioritises historical scale and accessibility vs. Riftstrike's simulation granularity.

### 2.1 Mechanic Comparison & Design Trade-offs

| Mechanic                  | War Thunder Approach                                      | Riftstrike Approach                                              | Comparison & Trade-offs                     |
|---------------------------|-----------------------------------------------------------|------------------------------------------------------------------|---------------------------------------------|
| Trajectory Simulation     | Gravity + basic drag; continuous arc calculation          | Velocity-Verlet integration with quadratic drag (G1/G7), altitude/temperature/humidity-adjusted density, optional 3D wind | War Thunder's accessible fun and massive vehicle roster; Riftstrike trade-off of higher development effort and balancing challenges |
| Penetration Logic         | Formula-based (DeMarre/Lanz-Odermatt) with normalization  | Bidirectional material coupling (density, strengths, fracture toughness, strain-rate factor) in Detailed mode | War Thunder prioritises fast historical accuracy and immediate fun; Riftstrike trade-off of increased complexity |
| Armor Interaction         | Volumetric + line-of-sight thickness; limited degradation | Layered PhysMatProperties with cumulative energy dissipation, fatigue, spall and heat effects | War Thunder's volumetric model supports thousands of vehicles with broad appeal; Riftstrike trade-off of higher development effort, though layered evaluation avoids volumetric edge/joint inconsistencies |
| Ricochet & Angle Handling | Angle-driven probability + normalization modifier         | Custom ricochet curves per material, angle + velocity + residual energy | War Thunder uses normalization for satisfying skill shots; Riftstrike trade-off of greater expertise needed and balancing challenges |
| Environmental Influence   | None (pure ballistics)                                    | ReferenceEnvironment struct drives density; DragFidelity levels up to Advanced | War Thunder maintains responsive combined-arms gameplay; Riftstrike trade-off of less immediate fun for casual players |
| Randomness & Predictability | Minimal RNG; mostly deterministic                        | Explicitly minimised RNG; fully deterministic when parameters known | War Thunder tunes outcomes for fair large-scale battles; Riftstrike trade-off of increased expertise needed |
| Armor Degradation         | No progressive weakening from repeated hits               | Modular fatigue, spall and heat accumulation across layers       | War Thunder keeps armor consistent for quick matches; Riftstrike trade-off of added complexity and balancing challenges |

### 2.2 Design Insights & Trade-offs
- War Thunder’s formula-based penetration and volumetric armor enable historical accuracy across thousands of vehicles with broad appeal; Riftstrike alternative of full material simulation increases development effort and balancing challenges.
- War Thunder favours immediate fun through normalization and transparent formulas; Riftstrike trade-off of layered evaluation adds complexity and reduces casual accessibility.
- War Thunder’s limited armor degradation supports fast-paced battles; Riftstrike alternative of modular fatigue increases development effort.
- War Thunder’s volumetric supports quick content iteration across vehicles; Riftstrike layered PhysMat avoids joint/edge "swallow" issues but increases development effort.
- War Thunder uses normalization for satisfying angled skill shots; Riftstrike trade-off of custom curves requires greater expertise and balancing challenges.
- War Thunder omits advanced environmental drag to keep gameplay responsive; Riftstrike alternative of DragFidelity levels increases development effort and less immediate fun for casual players.

**Scenario example – medium range, 60° angled RHA plate:**  
War Thunder: applies normalization and line-of-sight thickness for clear skill-shot penetration — accessible fun for all players. Riftstrike: evaluates preserved velocity, angle and material traits for partial penetration with spall — trade-off of higher development effort and balancing challenges.

**Scenario example – repeated hits on composite armor:**  
War Thunder: leaves the plate unchanged after each non-penetrating strike for consistent matches. Riftstrike: accumulates fatigue and heat, eventually lowering resistance — trade-off of added complexity and less immediate fun for casual players.

**Scenario example – shot at turret ring joint:**  
War Thunder: volumetric risks inconsistent non-pen or swallow — scale trade-off. Riftstrike: layered evaluation ensures consistent resolution — trade-off of balancing challenges.

**Scenario example – high-altitude engagement:**  
War Thunder: drag remains constant for responsive gameplay. Riftstrike: Advanced DragFidelity reduces air density at altitude — trade-off of higher development effort.

**Scenario example – multiplayer realistic battle with mixed vehicle tiers:**  
War Thunder: formula-based penetration and normalization create fair, satisfying outcomes across thousands of vehicles and skill levels; strong multiplayer balance through accessibility. Riftstrike: full layered simulation would require extensive balancing effort to avoid frustrating newer players.

## Conclusion

War Thunder stands out by delivering transparent, historically grounded vehicle combat that perfectly supports its core experience of massive combined-arms battles and satisfying skill shots across one of the largest vehicle rosters in gaming. The developers made pragmatic choices by using formula-based penetration, volumetric armour, and normalisation. These decisions allow the game to scale to thousands of vehicles while keeping gameplay responsive and accessible, prioritising broad appeal and fast-paced tactical depth over deeper material simulation.

Riftstrike takes a different path with its layered material evaluation, full atmospheric modifiers, modular degradation, and deterministic physics. This approach is optimised for both real-world accuracy and tactical predictability, offering greater granularity, progressive damage, and component-specific realism — including richer spall and wear mechanics that could align well with War Thunder’s long-term goals of more physicalised systems. Riftstrike’s layered material properties also provide more granular tuning parameters (density, fracture toughness, strain-rate factors, etc.), which could offer greater balancing flexibility when designing fictional armours or exotic composites, though this comes at the cost of higher development effort and balancing complexity.

In the end, ballistic and penetration systems are contextual design choices rather than universal hierarchies. War Thunder demonstrates how a formula-driven, volumetric model can successfully power an enormous historical sandbox with wide player appeal, while Riftstrike is optimised for projects that prioritise real-world accuracy, simulation depth, environmental nuance, and progressive material behaviour. The best approach always depends on the project’s scope, performance targets, content scale, and intended player experience.

## References
- War Thunder official wiki (wiki.warthunder.com) – Shell normalization, damage mechanics, ammunition pages (accessed 2026)
- Gaijin Entertainment developer blogs: “Improved Calculation of Armour Penetration” (2019) and follow-up QA (warthunder.com news archives)
- Forum discussions on volumetric armor, DeMarre/Lanz-Odermatt formulas, and community penetration calculator (forum.warthunder.com, 2025–2026 threads)
- Reddit r/Warthunder technical threads on ballistic behaviour and armor deformation requests

## See Also
- RiftStrike Ballistic System – Technical Reference Overview
- Materials & Physical Properties
- Penetration Model Reference
- Underlying Mathematics
- Core Data Types