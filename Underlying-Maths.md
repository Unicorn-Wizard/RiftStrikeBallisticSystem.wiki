# Underlying Mathematics

This page outlines the core physical and numerical principles used in the 3DOF point-mass flight model of RiftStrike Ballistic System.

## Aerodynamic Resistance

High-speed projectiles experience quadratic drag in the high-Reynolds-number regime. The drag force magnitude is given by

$$
F_D = \frac{1}{2} \rho C_D A v^2
$$

with density ρ (baseline 1.225 kg/m³), drag coefficient C_D (typically from G1 or G7 reference functions), reference area A, and speed v.

The vector form opposes motion:

$$
\mathbf{F}_D = -\frac{1}{2} \rho C_D A \|\mathbf{v}\| \mathbf{v}
$$

resulting in acceleration

$$
\mathbf{a}_D = \frac{\mathbf{F}_D}{m} = -\frac{\rho C_D A}{2m} \|\mathbf{v}\| \mathbf{v}
$$

Drag fidelity increases progressively (see [[Core-Data-Types#DragFidelity]]): constant coefficient and density → altitude/temperature/humidity-corrected density → directional wind → spatially varying 3D wind → Mach-number-dependent C_D.

## Trajectory Dynamics

Motion follows the standard 3DOF point-mass equations under constant gravity and variable drag (plus optional wind/environment corrections):

$$
\frac{d\mathbf{x}}{dt} = \mathbf{v}(t)
$$

$$
\frac{d\mathbf{v}}{dt} = \mathbf{g} + \mathbf{a}_D(\mathbf{v}, \text{position}, \text{environment})
$$

with gravitational acceleration \mathbf{g} ≈ (0, 0, -9.81) m/s².

Equivalently:

$$
\dot{\mathbf{x}} = \mathbf{v}, \quad \ddot{\mathbf{x}} = \dot{\mathbf{v}} = \mathbf{g} + \mathbf{a}_D
$$

## Numerical Integration Choices

Two explicit single-step methods are available for advancing position and velocity.

**Velocity-Verlet** (preferred) updates position first using current velocity and acceleration, then computes the new acceleration at the advanced position, and finally updates velocity using the average acceleration:

Position advances via current velocity plus half the current acceleration over the time step, followed by velocity using the mean of old and new accelerations.

This scheme is chosen for its superior long-term stability, reduced phase error, and lower energy drift compared to simpler methods at comparable cost.

**Semi-implicit Euler** (fallback) first updates velocity using the current acceleration, then advances position using the new velocity. It is straightforward but accumulates more numerical error over extended flights.

## Fragment Ejection Distribution

For isotropic or near-isotropic fragment sprays (e.g. grenade casing breakup), directions are generated using an offset Fibonacci lattice to achieve improved uniformity over finite point counts.

The standard lattice uses

$$
\theta_n = \cos^{-1}\left(1 - 2 \frac{n + 0.5}{N}\right), \quad \phi_n = 2\pi \frac{n}{\varphi}
$$

with golden ratio \varphi = (1 + \sqrt{5})/2.

The offset variant adjusts the polar angle term to

$$
\theta_n = \cos^{-1}\left(1 - 2 \frac{n + \varepsilon}{N - 1 + 2\varepsilon}\right)
$$

where \varepsilon scales with N (e.g. 214 for N ≥ 600,000; lower values for smaller sets).

Cartesian direction vectors are then

$$
\mathbf{d}_n = (\sin\theta_n \cos\phi_n, \sin\theta_n \sin\phi_n, \cos\theta_n)
$$

The offset approach yields more consistent mean nearest-neighbor distances (≈3.13–3.35) across typical fragment counts compared to the standard lattice (≈3.09).

## Footer Disclaimer
This page provides conceptual overviews only. See the [LICENSE](https://github.com/Unicorn-Wizard/RiftStrikeBallisticSystem/wiki/LICENSE) and home page disclaimer for usage restrictions.