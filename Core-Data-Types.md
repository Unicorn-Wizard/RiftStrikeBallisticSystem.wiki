# Core Data Types

This reference documents the principal enumerations and data structures that define behavior and state in the RiftStrike Ballistic System. Emphasis is placed on script-accessible types and those most commonly used in simulation logic. The catalog is selective rather than exhaustive.

All types are described in engine-neutral terms. "Script-exposed" indicates availability in visual scripting or equivalent high-level interfaces; otherwise access is code-only.

## Enumerations

### Commonly Script-Exposed

#### SimulationResolution
Determines how projectile travel is resolved each step.

| Variant   | Meaning                                  |
|-----------|------------------------------------------|
| Default   | Project default or Realtime fallback     |
| Instant   | Single-pass / analytical                 |
| Realtime  | Incremental time-stepped simulation      |

#### PenetrationDetail
Level of detail in penetration calculations.

| Variant   | Description                                      |
|-----------|--------------------------------------------------|
| Basic     | Threshold-based checks only                      |
| Detailed  | Full bidirectional material property evaluation  |

#### DebugVisualization
Combined flags controlling runtime diagnostics.

| Flag               | Effect                                           |
|--------------------|--------------------------------------------------|
| Disabled           | No output                                        |
| TraceLines         | Renders path and impact points                   |
| LogDetails         | Outputs simulation state to console/log          |

#### NetworkExecutionScope
Where simulation tasks are allowed to run.

| Variant | Scope                                    |
|---------|------------------------------------------|
| Disabled| Invalid / hidden                         |
| Client  | Client-side only                         |
| Server  | Server-authoritative                     |
| Hybrid  | Both server and clients                  |

#### TerminationLogDetail
Controls logging of simulation end reasons.

| Level   | Logged Content                   | Value |
|---------|----------------------------------|-------|
| Silent  | Nothing                          | 0     |
| Errors  | Failure cases only               | 1     |
| Full    | Failures + verbose context       | 2     |

#### TerminationLogScope
Which simulation categories are logged.

| Scope       | Applies to                       | Value |
|-------------|----------------------------------|-------|
| Bullets     | Characterized bullet tasks       | 0     |
| Projectiles | Generic projectile tasks         | 1     |
| All         | Both categories                  | 2     |

#### DragFidelity
Progressive complexity of aerodynamic modeling.

| Level        | Features Included                              |
|--------------|------------------------------------------------|
| Default      | Configured baseline                            |
| Simple       | Fixed coefficient, no environment              |
| Altitude     | Density variation with height/temp/humidity    |
| WindBasic    | Constant wind vector                           |
| WindFull     | Spatially varying 3D wind                      |
| Advanced     | Mach-dependent Cd + full environment           |

#### DragFunction
Standard reference drag profiles supported.

| Profile | Description              |
|---------|--------------------------|
| None    | Internal placeholder     |
| G1      | G1 standard              |
| G7      | G7 standard              |

#### ProjectileClass
Behavioral archetypes for characterized rounds.

| Class     | Typical Characteristics          |
|-----------|----------------------------------|
| AP        | Armor-defeating design           |
| Subsonic  | Reduced velocity                 |
| FMJ       | Jacketed, non-expanding          |
| HP        | Expanding on impact              |
| Tracer    | Visible flight path              |
| Incendiary| Fire-starting effect             |
| Frangible | Designed to fragment             |
| EXPLOSIVE | High-explosive bursts            |
| FLAK      | Anti-air HE fragments            |
| JHP       | Jacket Hollow Point              |
| MATCH     | Precision match grade            |
| SP        | Soft Point                       |
| SLAP      |Sabot light penetrator            |
| SOLID     |Tank solid shot pen               |


#### PressureScale
Unit system for pressure-related values.

| Unit   | Full Name                    | Internal Code | Pa Scaling Factor |
|--------|------------------------------|---------------|-------------------|
| Pa     | Pascals                      | 0             | × 10⁰             |
| kPa    | Kilopascals                  | 1             | × 10³             |
| MPa    | Megapascals                  | 2             | × 10⁶             |
| GPa    | Gigapascals                  | 3             | × 10⁹             |
| psi    | Pounds per square inch       | 10            | —                 |
| atm    | Atmospheres                  | 11            | —                 |

> For metric units: final pressure in Pa = value × 10^(3 × code)

#### SizeCategory
Broad classification.

| Category | Typical Use Case         |
|----------|--------------------------|
| Small    | Pistol/submachine gun    |
| Medium   | Rifle/medium caliber     |
| Large    | Heavy / anti-materiel    |

### Code-Only Enumerations

#### TaskCompletionReason
Indicates why a simulation step or full task ended.

| Reason             | Meaning                          | Code |
|--------------------|----------------------------------|------|
| Miscellaneous      | Catch-all                        | 0    |
| DurationExceeded   | Time budget reached              | 1    |
| MotionStopped      | Velocity effectively zero        | 2    |
| StepLimitReached   | Maximum iterations               | 3    |
| NoConditionMet     | Still active                     | 9    |
| ConfigurationError | Invalid setup                    | 10   |
| ForcedStop         | External cancellation            | 11   |
| TimeValueInvalid   | Bad duration parameter           | 12   |

#### WorkerPreference
Hint for thread scheduling affinity.

| Preference     | Intended Workload                |
|----------------|----------------------------------|
| Neutral        | No bias                          |
| BulletSim      | Characterized bullet tasks       |
| ProjectileSim  | Generic projectile tasks         |
| Miscellaneous  | Other work                       |

#### OverflowHandling
Strategy when thread pool is saturated.

| Strategy   | Behavior                                 |
|------------|------------------------------------------|
| Block      | Queue or reject excess                   |
| Permit     | Allow overflow (performance risk)        |
| Expand     | Dynamically add workers                  |

## Structures & Records

### Script-Exposed

#### WorldEnvironment
Baseline atmospheric conditions for drag computation.

| Member          | Type   | Default | Units  | Role                              |
|-----------------|--------|---------|--------|-----------------------------------|
| ReferenceHeight | double | 0.0     | m      | Altitude at world origin          |
| BaseTemperature | double | 10.0    | °C     | Temperature at reference height   |
| RelativeHumidity| double | 0.5     | %      | Humidity at reference height      |

#### MaterialLink
Associates a standard physics material with full ballistic properties.

| Member             | Type                     | Purpose                             |
|--------------------|--------------------------|-------------------------------------|
| SourceMaterial     | Soft asset pointer       | Optional link to base material      |
| BallisticProperties| Detailed properties      | Complete failure & ricochet data    |

#### UniqueSimulationId
Persistent, serializable identifier for tracked objects.

- Core: single Guid field
- Constants: Invalid/empty instance available
- Operations:
  - Validity check
  - Generate new (if empty)
  - Force new generation
  - Static factory method

Serialization traits: POD, bulk copy safe, network-friendly, value equality.

#### CurrentMotionState
Instantaneous position, velocity, and acceleration (engine-native units: cm-based).

| Member       | Type   | Role                     |
|--------------|--------|--------------------------|
| Position     | Vector | World location           |
| Velocity     | Vector | Instantaneous speed      |
| Acceleration | Vector | Net force / mass result  |

Convenience accessors provided for meter-scale input/output.

Serialisation traits: POD, network-compatible.

#### ActivationParameters
Configuration for launching a registered entity.

| Member              | Type                     | Typical Default / Role                     |
|---------------------|--------------------------|--------------------------------------------|
| InitialSpeed        | double                   | m/s                                        |
| MaxTravelDistance   | double                   | meters (internally buffered)               |
| LaunchOrigin        | Location + Forward       | World-space transform                      |
| CollisionExceptions | Array of references      | Actors/components to ignore                |
| QueryMask           | Array of object types    | Collision filtering preset                 |
| TraceChannel        | Dedicated channel        | Projectile-specific collision channel      |
| SkipOwner           | bool                     | true                                       |
| InheritParentMotion | bool                     | true                                       |
| OwningEntity        | Reference                | Parent actor/component                     |

Serialization traits: Network-safe.

#### ActivationRecord
Combines identifier with activation settings.

| Member           | Type             |
|------------------|------------------|
| Parameters       | ActivationParameters |
| SimulationId     | UniqueSimulationId |
| DebugFlags       | int32            |

#### BasicPenetrationTraits
Simplified material interaction summary.

| Member                      | Type   | Role                                          |
|-----------------------------|--------|-----------------------------------------------|
| EntryThreshold              | float  | Minimum resistance for penetration            |
| RequirementMode             | Enum   | Resistance-only / Energy-only / Combined      |
| EnergyDissipationRate       | double | Joules lost per cm traveled                   |
| MinimumEntryEnergy          | double | KE required to initiate penetration           |

#### DispersionModel
Statistical spread pattern definition.

| Member           | Type     | Default   | Units / Basis                  |
|------------------|----------|-----------|--------------------------------|
| HorizontalExtent | double   | 2.5       | inches at reference distance   |
| VerticalExtent   | double   | 2.5       | inches at reference distance   |
| ReferenceRange   | double   | 10        | yards                          |
| RandomDeviation  | Vector2D | (0.2,0.2) | degrees (angular noise)        |

*Defaults loosely match 12-gauge 00 buckshot at close range.*

> Further types are detailed on pages where they are most relevant.


## Footer Disclaimer
This page provides conceptual overviews only. See the [LICENSE](https://github.com/Unicorn-Wizard/RiftStrikeBallisticSystem/wiki/LICENSE) and home page disclaimer for usage restrictions.