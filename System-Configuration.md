# System Configuration Reference

After the architectural redesign, global behavior is controlled through a central configuration surface. These settings influence simulation fidelity, threading strategy, network execution rules, diagnostic output, environmental assumptions, and material registry defaults.

> [!NOTE]  
> All parameters listed below preserve their original meaning, default values, ranges, and effects exactly as defined in the source. No new options or changes in behavior are introduced.

## Diagnostic Controls

**DrawImpactVisualization**  
- Type: bool  
- Command-line: sys.ballistics.visualizeimpacts  
- Default: false  
- Effect: When enabled, renders debug lines for projectile paths and markers for entry/exit points.

**LogSimulationDetails**  
- Type: bool  
- Command-line: sys.ballistics.logdetails  
- Default: false  
- Effect: Outputs detailed simulation state (primarily penetration events) to console/log.

**WorkerThreadStack**  
- Type: int32 (KiB)  
- Command-line: sys.thread.stacksize  
- Default: 256  
- Effect: Allocates stack memory per simulation worker.  
  *Caution:* Too low risks overflows; too high increases memory footprint.

## Core Engine Defaults (Recommended Alignment)

The system assumes certain engine-level physics and collision presets for reliable behavior:

- Surface types should be defined for all expected material classes (acrylic, aluminum, bone, concrete, flesh, glass, steel, etc.)
- A dedicated projectile trace/collision channel should be configured with appropriate responses (block statics/dynamics, ignore triggers, etc.)

These are typically provided as template entries in the engine's base configuration file.

## Ballistics & Simulation Parameters

**ExecutionScope**  
- Type: Enum (Disabled, Client, Server, Hybrid)  
- Default: Server  
- Effect: Determines where simulation tasks are permitted to run.

**TraceChannel**  
- Type: Collision channel  
- Default: Custom projectile channel  
- Effect: Channel used for hit detection during simulation.

**PenetrationDetail**  
- Type: Enum (Basic, Detailed)  
- Default: Detailed  
- Effect: Selects penetration calculation depth.  
  *Only Detailed mode is fully implemented.*

**DragFidelity**  
- Type: Enum (Default, Simple, Altitude, WindBasic, WindFull, Advanced)  
- Default: Simple  
- Effect: Sets baseline aerodynamic modeling complexity.

**SimulationResolution**  
- Type: Enum (Default, Instant, Realtime)  
- Default: Realtime  
- Effect: Default resolution style for newly registered entities.

**EnableRicochets**  
- Type: bool  
- Default: true  
- Effect: Globally enables/disables ricochet mechanics.

**ProjectileRicochets**  
- Type: bool  
- Default: true  
- Effect: Allows generic projectiles to ricochet (hidden when EnableRicochets = false).

**BulletRicochets**  
- Type: bool  
- Default: true  
- Effect: Allows characterized bullets to ricochet (hidden when EnableRicochets = false).

**EnableDeformation**  
- Type: bool  
- Default: false  
- Effect: Activates bullet shape change modeling on impact.  
  *Feature in progress — behavior may be incomplete.*

**MaxSimulationDuration**  
- Type: float (seconds)  
- Default: 30.0  
- Effect: Hard cap on how long any entity can be simulated.

**MaxPenetrationCount**  
- Type: int32  
- Default: 25  
- Effect: Maximum number of material layers an entity can pass through.

**MinPenetrationDepth**  
- Type: float (cm)  
- Default: 0.1  
- Effect: Ignores penetrations shallower than this value (0 = no minimum).

**MaxActivationsPerFrame**  
- Type: int32  
- Default: 500  
- Effect: Limits how many entities can be activated in a single frame.

**ResultConsumptionRate**  
- Type: int32  
- Default: 100  
- Effect: Maximum simulation results processed per frame from background workers.  
  *Higher values can significantly affect frame time.*

**WorkerTickRate**  
- Type: float (Hz)  
- Default: 120  
- Effect: Target update frequency of background simulation threads.

**MaxWorkerCount**  
- Type: int32  
- Default: 10  
- Effect: Upper limit on concurrent simulation workers (actual count often lower).

## Logging Controls

**TerminationLogLevel**  
- Type: Enum (Silent, Errors, Full)  
- Default: Silent  
- Effect: Controls verbosity of simulation end-reason logging.

**TerminationLogScope**  
- Type: Enum (Bullets, Projectiles, All)  
- Default: Bullets  
- Effect: Selects which entity categories generate termination logs.  
  *Hidden when TerminationLogLevel = Silent.*

## Environment Baseline

**ReferenceEnvironment**  
- Type: Struct  
- Fields:
  - ReferenceHeight (double, meters, default 0.0)
  - BaseTemperature (double, °C, default 10.0)
  - RelativeHumidity (double, %, default 0.5)
- Effect: Defines starting conditions for air density and drag calculations at world origin.

> Material registry entries, fallback tags, and additional mapping sources are configured in a separate section (see [[Materials-Reference]]).


## Footer Disclaimer
This page provides conceptual overviews only. See the [LICENSE](https://github.com/Unicorn-Wizard/RiftStrikeBallisticSystem/wiki/LICENSE) and home page disclaimer for usage restrictions.