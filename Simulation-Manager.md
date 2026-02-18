# Simulation Manager

In the redesigned architecture, the simulation manager is implemented as a persistent, world-aligned coordinator that exists for the full lifetime of the scene or level. Its presence and authority (server-only, client-only, or both) are governed by the configured NetworkExecutionScope (see [[System-Configuration]]).

This manager acts as the single point of control for registering, tracking, activating, querying, and removing both generic projectiles and characterised bullets. Nearly all public operations are thread-safe unless explicitly noted otherwise.

Core lifecycle summary:

- Register an entity → obtain a unique, persistent identifier
- Activate (launch) the entity at any later time using the identifier
- Simulation runs until natural end conditions or manual removal
- Entities are automatically cleaned up on termination

Two distinct simulation classes are handled:

- **Generic Projectile**  
  Represented as a capsule-shaped object. Intended for grenades, rigid fragments, rockets, or other non-spinning, moderate-to-high mass bodies.

- **Characterized Bullet**  
  High-fidelity ballistic simulation with sectional density, G1 or G7 drag profile, selectable drag fidelity level, and material-specific deformation / spall rules.  
  Defined via reusable data containers.

> Detailed type definitions → [[Core-Data-Types]]

## State & Presence Queries

The manager provides a suite of fast, read-only queries to inspect current simulation state.

“Active” = currently running time-stepped simulation  
“Inactive” = registered but not yet activated or currently paused

### Active Entity Status

- `int ActiveBulletCount()`  
- `int ActiveProjectileCount()`  
- `bool HasActiveBullets()`  
- `bool HasActiveProjectiles()`

### Inactive Entity Status

- `int InactiveBulletCount()`  
- `int InactiveProjectileCount()`  
- `bool HasInactiveBullets()`  
- `bool HasInactiveProjectiles()`

### Total & Overall Presence

- `int TotalBulletCount()`  
- `int TotalProjectileCount()`  
- `bool HasAnyBullets()`  
- `bool HasAnyProjectiles()`  
- `bool HasAnyEntities()`

### Identifier-Based Existence Checks

- `bool BulletExists(UniqueSimulationId id)`  
- `bool ProjectileExists(UniqueSimulationId id)`  
- `bool InactiveBulletExists(UniqueSimulationId id)`  
- `bool InactiveProjectileExists(UniqueSimulationId id)`

> Code-only overloads exist for direct struct comparison (not script-exposed)

### State Retrieval (code-only)

- `bool TryRetrieveBullet(UniqueSimulationId id, out BulletSimulationState state)`  
- `bool TryRetrieveProjectile(UniqueSimulationId id, out ProjectileSimulationState state)`

All read operations are safe for concurrent access and designed for low overhead.

> [!NOTE]  
> Activation, removal, and registration methods are intentionally described at a high conceptual level in this reference to maintain abstraction and avoid exposing sensitive implementation patterns.

## Footer Disclaimer
This page provides conceptual overviews only. See the [LICENSE](https://github.com/Unicorn-Wizard/RiftStrikeBallisticSystem/wiki/LICENSE) and home page disclaimer for usage restrictions.