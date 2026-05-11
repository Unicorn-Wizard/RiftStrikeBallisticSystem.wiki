# RiftStrike Ballistic System - Technical Reference Overview

> [!IMPORTANT]  
> This wiki documents conceptual knowledge and high-level design decisions in terminal ballistics simulation. It is provided strictly for demonstration of expertise and evaluation purposes. It is not a complete implementation guide and should not be used for direct replication or commercial development. All detailed implementation remains proprietary.

After a complete architectural redesign and thorough refactoring, **RiftStrike Ballistic System** (formerly Unicorn Ballistic System) implements physically motivated terminal ballistics simulation with emphasis on material failure, penetration mechanics, ricochet behavior, and spalling effects.

This wiki serves as a detailed, personal technical notebook. Its primary purposes are:

- To document the system's internal design, physics rationale, numerical methods, and engineering decisions for my own long-term reference
- To clearly demonstrate in-depth understanding of material science, high-velocity impact physics, real-time numerical integration, multithreaded simulation architecture, and cross-engine portability principles.


The content is written in deliberately engine-agnostic language and structure. The original implementation (Unicorn  Balistics System) was built for Unreal Engine. A Unity variant has been developed. A OD3E port has recently been completed. The mathematics, data models, lookup strategies, failure criteria, and threading patterns are designed to be directly translatable to other modern engines that offer physics query support and background task capabilities, which is most modern engines.


> [!IMPORTANT]  
> No complete implementation patterns, full source snippets, exact class hierarchies, or easily replicated logic blocks are provided.  
> Descriptions emphasize concepts, equations, data structures, and reasoned trade-offs are sufficient to convey technical depth without exposing easily clonable production details.

## Principal Simulation Entities

The system models two main categories of simulated objects:

- **Generic Projectile**  
  Capsule-approximated rigid object suitable for larger-mass, non-spinning bodies (fragments, grenades, etc.)

- **Characterized Bullet**  
  Small-caliber, high-velocity projectile carrying full ballistic descriptors:  
  - Sectional density  
  - G1 or G7 form factor / drag coefficient  
  - Configurable drag complexity (constant Cd → Mach-dependent → environment-sensitive)  
  - Material interaction rules that influence deformation, breakup, and spalling generation  
  - Authored through reusable data containers

**This system does not rely on objects, actors, or components for simulation.** Instead, it uses pure data assets combined with numerical integration to continuously determine position, predicted next position, velocity, and acceleration throughout the flight path.

Both entity types are coordinated by a persistent, world-lifespan simulation authority that:

- Assigns globally unique, persistent identifiers  
- Supports delayed or immediate activation  
- Manages lifecycle (automatic termination or explicit removal)  
- Offers guarded access patterns suitable for concurrent usage in most cases

> Manager structure and core operations → [[Simulation-Manager]]

## Material Property & Interaction Model

Object response is governed by an extended material dataset focused on failure mechanics:

- Volumetric density  
- Linear elastic parameters (Young's modulus, Poisson's ratio)  
- Yield & ultimate strengths in tension, compression, shear  
- Mode I fracture toughness  
- Rate-dependent behavior modifier  
- Ricochet probability surface (angle, randomness, material-specific)  
- Phase / granularity flags (fluid, granular media, etc.)

**Taking a material-science-first approach, the system draws on principles similar to finite element method (FEM) analysis to evaluate the properties and surfaces of both the projectile and the target.** This bidirectional consideration determines penetration likelihood, energy dissipation rate, surface fracture probability, and ricochet chance.

Resolution order (highest to lowest priority):

1. Explicit semantic tag on geometry or actor  
2. Assigned surface/physical material reference  
3. Configured global fallback tag

A singleton-style registry handles runtime resolution, caching, dynamic modification, and common-case fast paths.

> Property definitions and resolution mechanics → [[Materials-Reference]]

## Foundational Physics & Numerics

- **Trajectory**  
  3DOF rigid-body point-mass motion  
  Primary integrator: Velocity-Verlet (selected for superior phase accuracy and reduced long-term drift)  
  Secondary: semi-implicit Euler

- **Aerodynamic drag**  
  Newton quadratic regime (high Reynolds number)  
  G1/G7 reference functions  
  Progressive fidelity options: static density → altitude/temperature-corrected → wind vector → full atmospheric model

- **Penetration & failure**  
  Combined energy depletion + fracture/yield threshold model  
  Bidirectional material coupling in detailed mode  
  Cumulative thickness & remaining energy tracking  

  No raycasts, simplistic penetration cones, or cheap workarounds are used; the system relies on proper numerical integration and material-based failure criteria.

- **Ricochet**  
  Probabilistic, angle-driven with material-tuned parameters

- **Spalling**  
  Material-specific back-face and internal spall generation on high-velocity impact, driven by shock wave propagation and tensile failure behind the impact face

> Governing equations, integration comparison, and derived distributions → [[Underlying-Maths]]

## Global Controls & Engineering Parameters

Central configuration surface covers:

- Execution domain constraints (authoritative vs. predictive)  
- Baseline fidelity presets for drag and penetration  
- Ricochet activation granularity  
- Worker thread characteristics (frequency, count ceiling, per-thread resources)  
- Reference environmental state (driving air density computation)  
- Diagnostic verbosity for termination diagnostics

Material registry, fallback semantics, and supplemental mapping sources are also defined centrally.

> Parameter catalog → [[System-Configuration]]

This reference intentionally abstracts implementation-sensitive details while clearly articulating the physical principles, mathematical foundations, failure modeling choices, and software architecture reasoning: the elements that best demonstrate technical maturity and understanding of terminal ballistics phenomena.

## Broader Context & Related Work

The same underlying ballistic and terminal-effects model has been implemented in Unity (complete), Unreal Engine 5 (complete), OD3E (Complete), and powers an in-progress standalone 2.5D penetration/material simulator for fast, accurate real-world validation.










## Important Note
This repository is a personal technical portfolio piece demonstrating my understanding of ballistic simulation and material science systems. 
The contents are provided for evaluation purposes only and are not licensed for redistribution, commercial use, or direct replication.

If you are interested in something like this for your games/projects. I am open to freelance/contract and even fulltime work.

See LICENSE file for details.  
Copyright © Shaun Brown 2022–2026. All rights reserved.