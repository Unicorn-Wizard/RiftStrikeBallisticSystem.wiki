# Materials & Physical Properties

In the redesigned RiftStrike Ballistic System, realistic terminal effects depend on a detailed material property set that captures not only static behavior but also dynamic response under ballistic strain rates.

While conventional physics materials handle basic collision responses, accurate prediction of penetration, failure mode, residual velocity after ricochet, and spall generation requires significantly more information. The system therefore uses a dedicated structure: PhysMatProperties (commonly referred to as PhysMat) to encapsulate these parameters.

> [!NOTE]  
> Every field, unit, and purpose below is preserved exactly as originally defined.

<details open>
<summary>PhysMatProperties Fields (grouped by category)</summary>

| Field                   | Type     | Units                  | Role / Significance                                                                 |
|-------------------------|----------|------------------------|-------------------------------------------------------------------------------------|
| MaterialName            | Name     | —                      | Human-readable identifier for debugging and authoring                               |
| GameplayTag             | Tag      | —                      | Unique semantic key enabling fast tag-based or hit-context lookup                   |
| SurfaceType             | Enum (byte) | PhysicalSurface     | Legacy/basic surface classification for compatibility                               |
| Density                 | float    | g/cm³                  | Volumetric mass density — fundamental to inertia and momentum transfer              |
| YoungsModulus           | float    | GPa                    | Elastic stiffness — governs initial deformation before yield                        |
| PoissonsRatio           | float    | —                      | Lateral-to-axial strain ratio — influences volumetric response under compression    |
| UltimateTensileStrength | float    | MPa                    | Maximum tensile stress sustainable before rupture                                   |
| CompressiveStrength     | float    | MPa                    | Maximum compressive stress before crushing                                          |
| ShearStrength           | float    | MPa                    | Shear failure limit — critical for plugging and shearing modes                      |
| FractureToughness       | float    | MPa·m^{0.5}            | Resistance to crack propagation under dynamic loading — critical for distinguishing brittle ceramics from ductile metals in high-strain-rate impacts |
| StrainRateFactor        | float    | —                      | Multiplier for strength increase at ballistic velocities (typically 10³–10⁶ s⁻¹); derived from empirical high-rate testing data |
| CoefficientOfFriction   | float    | —                      | Surface sliding resistance — affects tangential energy dissipation                  |
| Viscosity               | float    | m²·s⁻¹                 | Fluid-like resistance — used in viscous or semi-fluid media                         |
| RicochetProperties      | Struct   | —                      | Custom curve/table controlling residual velocity and angle after oblique impact — allows per-material tuning beyond simple probability |
| IsFluid                 | bool     | —                      | Flag enabling hydro/aero drag transitions and cavitation modeling for water/gel targets |
| IsParticulate           | bool     | —                      | Flag enabling granular flow and dispersion modeling for sand/soil/powder targets    |
| UseCustomRicochet       | bool     | —                      | Override flag permitting material-specific ricochet behavior                       |

</details>

## Mapping Legacy Materials

Standard physics/surface materials remain fully compatible. The system maintains compatibility through:

- A configurable array of mapping records that link each physics material asset to its corresponding PhysMat properties and a gameplay tag.
- An optional extended material class that directly embeds a gameplay tag and descriptive name (implementing any required tag interface).

This dual approach supports both asset-based and tag-based workflows, with tag priority ensuring fast runtime resolution.

Mappings are stored centrally and can be edited via the project configuration panel.

## Runtime Material Resolution

A singleton manager coordinates all material lookups during simulation. Its responsibilities include:

- Holding the live registry of all registered PhysMat entries
- Resolving the correct properties from gameplay tags, surface types, physics material references, or full hit results
- Supporting runtime addition, update, or removal of mappings
- Offering convenience accessors for common biological surfaces (flesh, bone)

The manager is initialized early in the world lifecycle and remains available for the entire session.

> [!NOTE]  
> Lookups are optimized for low latency and are accessible from both script and native code contexts.

## Dynamic Material Variation

Certain objects require different properties depending on hit location, accumulated damage, layered structure, or other runtime state.

This capability is provided through an optional interface that any object can implement. When struck, the system queries the interface for:

- A context-specific PhysMatProperties struct tailored to the current impact
- A post-impact callback that receives:
  - Whether yielding/failure occurred during the event
  - Energy imparted (Joules)
  - Full hit context data

This pattern enables localized, damage-aware material behavior without requiring per-triangle or volumetric data in most practical cases.

## Footer Disclaimer
This page provides conceptual overviews only. See the [LICENSE](https://github.com/Unicorn-Wizard/RiftStrikeBallisticSystem/wiki/LICENSE) and home page disclaimer for usage restrictions.