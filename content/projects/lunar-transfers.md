---
title: Cislunar Trajectory Design
demo: ''
tools: ESA MASTER debris model
skills: Collision risk assessment, Mission design, Test trajectory generation, Software verification
---

During my master’s thesis at MAITY Space, I contributed to PlanetSSA, an ESA toolbox for assessing risks from interplanetary return trajectories, by developing the collision-risk assessment module and designing lunar transfer trajectories to demonstrate it.

### Project overview

Lunar and interplanetary exploration is growing. More and more actors are joining, and lunar activity is now expanding globally and commercially, with an industry forecast of more than 250 missions planned over the coming decade ([NSR, 2022](https://www.analysysmason.com/press/it-news-online-nsr-developing-moon-market-propelled-by-250-missions-and-$105-billion-in-revenue-through-decade/)). These missions leave Earth, and some come back, crossing the protected regions of low Earth orbit and the geostationary belt, where the debris population keeps growing.

Most existing collision-risk tools are built for spacecraft that stay in orbit and cannot take an interplanetary trajectory as input, and ESA's own guidelines state that no fully dedicated tool exists for assessing collision risk outside Earth orbits.

![PlanetSSA collision-risk assessment module, its three risk questions and the low-thrust, free-return and phasing-loop demonstration trajectories.](/portfolio/uploads/planetssa-project-overview.png)

_The overall structure of PlanetSSA, with the scope of my work outlined in red._

The objective was to develop a collision-risk assessment module that can accept complex spacecraft trajectories, including cislunar and interplanetary trajectories, and calculate risk metrics for assessing their passage through debris populations.

This page focuses on the selection and design of the trajectory test cases used to demonstrate the module. The module’s development and the results of the collision-risk analysis are not covered here.

### Case Selection and Mission Design

**1. Mission case selection**

Lunar transfers fall into four classes: direct transfers, phasing loops, low-energy transfers and low-thrust transfers. Three were selected as demonstration cases, so that the tool is tested across the range of cislunar missions:

| Class | Selected case | Why |
|---|---|---|
| Direct transfer | Free-return | Apollo heritage, with a built-in abort-to-Earth option |
| Phasing loop | 3.5-revolution phasing loop | Widely used, with flexible launch windows |
| Low-thrust transfer | Tangential-thrust spiral to an L1 halo orbit | Fuel-efficient option for small satellites with electric propulsion |

Low-energy transfers were not selected separately, because their manifolds do not reach Earth's protected regions directly. The bridge needed to reach them is covered by the low-thrust case.

![The three lunar transfer cases in an Earth-centred inertial frame: free-return, low-thrust spiral with its bridge, manifold coast and halo orbit, and phasing loop.](/portfolio/uploads/crl-cases.webp)

_The three transfer trajectories._

**2. Mission design**

All three missions were designed with the same process:

- **Select the mission class** and the representative case (see above).
- **Choose the dynamical model:** the two-body problem where the Moon's gravity can be neglected (phasing loop), and the circular restricted three-body problem (CR3BP) where it shapes the trajectory (free-return, low-thrust spiral).
- **Generate an initial guess** from simpler dynamics.
- **Correct or optimise** the trajectory until it meets the mission constraints.
- **Validate** the trajectory with physical checks.
- **Export** it as a CCSDS Orbit Ephemeris Message (OEM), the input format of the collision-risk tool.

#### 2.1 Low-Thrust Transfer Trajectory

To place a spacecraft in an Earth–Moon L1 halo orbit, the transfer from a GTO-like parking orbit is divided into three arcs. The trajectory is modeled in the Earth–Moon system under the circular restricted three-body problem (CR3BP):

- **Tangential-thrust spiral.** I constructed the initial state at the parking orbit’s perigee and transformed it into the rotating Earth–Moon frame. I then numerically integrated the CR3BP equations with a thrust acceleration directed along the Earth-relative inertial velocity. Spacecraft mass was propagated alongside the state, so the acceleration changed as propellant was consumed. The departure angle and spiral duration were selected beforehand.
- **Stable-manifold coast.** I computed the L1 halo orbit using differential correction and obtained its stable direction from the monodromy matrix. At a selected point on the orbit, I perturbed the state along that direction and propagated it backward to generate a stable-manifold arc. In forward time, the arc provides an unpowered approach toward the halo orbit.
- **Optimized bridge.** To connect the end of the spiral to the manifold, I formulated a two-point boundary-value optimal-control problem. The bridge’s terminal position and velocity must match the selected manifold state, while the control acceleration remains within a prescribed limit. I discretized the control over the bridge, minimized the integral of its magnitude, and used direct shooting and SLSQP to solve the resulting nonlinear program. The control profile, the point on the halo orbit and the backward propagation time along the manifold were optimized; the bridge duration was specified beforehand. The departure angle and spiral duration were selected in advance to reduce the number of free variables and keep the optimization computationally manageable.

![Low-thrust transfer to an Earth–Moon L1 halo orbit, showing the tangential-thrust spiral, optimal-control bridge and stable-manifold coast.](/portfolio/uploads/low-thrust-transfer-figures.png)

#### 2.2 Free-Return Trajectory

*To be written.*

#### 2.3 Phasing-Loop Transfer Trajectory

*To be written.*

**3. Verification**

Each trajectory was checked against properties of its dynamical model and mission constraints. The checks below show how the low-thrust transfer was assessed; verification of the other cases will be added alongside their descriptions.

##### 3.1 Low-thrust transfer

The low-thrust transfer was checked component by component. During the tangential-thrust spiral, the spacecraft mass decreases linearly under constant thrust, while the angle between thrust and velocity remains zero. For the optimized bridge, I examined the control and mass histories to check that the propellant consumption was consistent with the applied acceleration. The manifold and halo orbit follow unpowered CR3BP dynamics, so their Jacobi constant should remain constant; I examined its numerical drift along each arc.

![Low-thrust trajectory verification plots showing the spiral, optimized bridge, manifold and halo, together with mass, control and Jacobi-constant checks.](/portfolio/uploads/low-thrust-verification.png)
