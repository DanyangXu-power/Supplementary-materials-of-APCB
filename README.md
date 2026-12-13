# Adaptive Partition-and-Combination Box for Power Flexibility Aggregation in Distribution Systems

**Authors:** Danyang Xu, Kai Hou, Zeyu Liu, Sicheng Gong, Ning Qi, Hongjie Jia, and Mo-Yuen Chow

## Overview

This repository provides the supplementary material and test system data for the paper entitled **"Adaptive Partition-and-Combination Box for Power Flexibility Aggregation in Distribution Systems."**

The proposed adaptive partition-and-combination box (APCB) method characterizes the multi-period power flexibility of distribution systems with distributed energy resources (DERs). By adaptively partitioning the boundary power space and combining multiple locally tightened boxes, APCB improves approximation accuracy while retaining the computational simplicity of box-based representations. A convex-hull formulation is further developed to eliminate binary variables in downstream optimization.

## 1. Supplementary Material

The complete supplementary document is available here:

[Supplementary Material for APCB (PDF)](./Supplementary%20Material%20for%20APCB.pdf)

The supplementary material consists of the following five sections.

### I. Complete Distribution System Model

This section presents the complete mathematical formulation of the distribution system (DS) and the exact aggregation model (EAM), including:

- Nomenclature
- Linearized DistFlow equations
- Nodal active and reactive power balance constraints
- Voltage-drop equations and voltage magnitude limits
- Active and reactive branch power flow limits
- Dispatchable generator capacity and ramping constraints
- Renewable energy generation constraints
- Energy storage charging, discharging, and intertemporal energy constraints
- Substation power exchange constraints
- Projection of the DS feasible region onto the multi-period substation active-power space

The corresponding mathematical formulations are provided in (S1)–(S4).

### II. MILP Reformulation of the Single-Box Inner Approximation

This section provides the detailed mathematical derivation of the single-box inner approximation procedure used in Algorithm 1 of the main manuscript, including:

- Dual reformulation of the max–min optimization problem
- Analytical derivation of dual variable bounds
- Binary representation of box vertices
- Exact big-M linearization of binary-continuous bilinear terms
- Complete mixed-integer linear programming (MILP) formulation
- Finite-termination analysis of Algorithm 1

The derived dual variable bounds satisfy

$$
-1 \leq \mu_t \leq 1, \quad \forall t \in \mathcal{T},
$$

which allows the use of $M=1$ for the corresponding big-M linearization. The resulting MILP introduces only $T$ binary variables, regardless of the number of buses and DERs.

The finite-termination analysis establishes termination under a positive stopping tolerance. Exact inclusion in the EAM holds when the maximum violation is zero.

The corresponding mathematical derivations are provided in (S5)–(S22).

### III. Hit-and-Run Sampling

This section describes the Hit-and-Run sampling procedure used to evaluate aggregation accuracy.

The sampling algorithm targets a uniform distribution over the projected EAM. At each iteration, two linear programming (LP) problems are solved to determine the feasible step-size interval along a randomly generated direction. This enables sampling directly within the projected EAM without explicitly constructing its H-representation.

The sampling parameters are summarized below.

| Parameter | Value |
|---|---:|
| Burn-in iterations | 1,000 |
| Thinning interval | 10 |
| Number of retained samples | 200,000 |

The coverage rate of an aggregation model is estimated as

```math
\widehat{\mathrm{CR}} =
\frac{1}{N_s}\sum_{i=1}^{N_s}
\mathbb{I}\left\lbrace
\boldsymbol{p}^{(i)} \in \widehat{\Omega}
\right\rbrace
```

where $N_s$ denotes the number of retained samples, $\widehat{\Omega}$ denotes the approximated feasible region, and $\mathbb{I}\{\cdot\}$ is the indicator function.

For APCB, the coverage rate is evaluated over the convex hull of the accepted sub-boxes.

The corresponding mathematical formulations are provided in (S23)–(S28).

### IV. Results of Repeated Experiments

This section reports two groups of repeated experiments on the modified IEEE 33-bus distribution system to distinguish the variability associated with coverage sampling from that associated with random partitioning.

#### A. Coverage Sampling Variability

Ten sampling runs with different random seeds are conducted to evaluate the variability of the coverage estimator while keeping the APCB approximation fixed.

The reported results include:

- Number of covered trajectories
- Coverage rate for each sampling seed
- Mean coverage rate
- Standard deviation
- Relative standard deviation

#### B. Random Partitioning Variability

Ten aggregation experiments with different random partition seeds are conducted under the 24-period setting.

Each run produces 512 accepted boxes. The same set of 200,000 boundary power trajectories is used to evaluate all aggregation models, thereby isolating the variability of random partitioning from coverage sampling uncertainty.

The reported results include:

- Coverage rate for each random partition seed
- Offline construction time for each run
- Mean coverage rate
- Standard deviation
- Relative standard deviation
- Mean offline construction time

The experimental settings are summarized below.

| Experiment | Number of runs | Random seeds | Fixed component |
|---|---:|---|---|
| Coverage sampling | 10 | 2–11 | APCB approximation |
| Random partitioning | 10 | 1–10 | Evaluation trajectories |

### V. Scalability Analysis

This section investigates the computational scalability of APCB using five distribution systems of different sizes.

The tested systems include:

- 15-bus distribution system
- 33-bus distribution system
- 69-bus distribution system
- 118-bus distribution system
- 141-bus distribution system

The offline construction time of APCB is presented on a log–log scale under the same APCB parameter settings.

Since the tested systems differ in DER configurations and binding operating constraints, the results characterize the empirical computational scaling trend of APCB across the considered test systems.

## 2. Test System Data

The following files provide the test system data used in the main manuscript.

| File | Description | Application |
|---|---|---|
| [IEEE33BW.xlsx](./IEEE33BW.xlsx) | Modified IEEE 33-bus distribution system | Aggregation accuracy, computational efficiency, partitioning comparisons, and sensitivity analysis |
| [IEEE141.xlsx](./IEEE141.xlsx) | Modified IEEE 141-bus distribution system | Large-scale flexibility aggregation and scalability analysis |
| [IEEE39.xls](./IEEE39.xls) | Modified IEEE 39-bus transmission system | Transmission–distribution coordinated economic dispatch |

### 2.1 Modified IEEE 33-Bus Distribution System

The modified IEEE 33-bus distribution system is used to evaluate the effectiveness of the proposed APCB method.

The dataset includes:

- Network topology and branch parameters
- Nodal load data
- Dispatchable generator parameters
- Renewable energy generation profiles and parameters
- Energy storage system parameters
- Distribution system operating limits

This test system is used for two-dimensional illustrations, multi-period aggregation, partition strategy comparisons, and parameter sensitivity analysis.

### 2.2 Modified IEEE 141-Bus Distribution System

The modified IEEE 141-bus distribution system contains 26 DERs and is used to evaluate the performance of APCB in large-scale multi-period flexibility aggregation.

This test system is also employed in the transmission–distribution coordinated economic dispatch experiment.

### 2.3 Modified IEEE 39-Bus Transmission System

The modified IEEE 39-bus transmission system is interconnected with 15 identical modified IEEE 141-bus distribution systems for a 24-period coordinated economic dispatch study.

The following three dispatch models are compared:

- Centralized dispatch model
- APCB-based dispatch model
- Single-box-based dispatch model

Each aggregation model is constructed offline once and reused across all 15 identical distribution systems. Offline aggregation time and online dispatch time are reported separately.

## 3. Default Experimental Settings

Unless otherwise specified, the default experimental settings in the main manuscript are summarized below.

| Parameter | Value |
|---|---:|
| Maximum partition depth $N_{\max}$ | 10 |
| Flexibility loss threshold $\epsilon$ | 0.05 |
| Single-box stopping tolerance $\tau$ | $10^{-6}$ MW |
| Number of parallel workers | 4 |
| Number of retained evaluation trajectories | 200,000 |
| Optimization solver | Gurobi 12.0.3 |
| Programming language | Python |
| Processor | Intel Core i5-14600KF |
| Memory | 16 GB |

The initial box is assigned to partition level 1. In the absence of early acceptance or pruning, the maximum number of leaf boxes is given by

$$
2^{N_{\max}-1}.
$$

Accordingly, the default maximum partition depth of $N_{\max}=10$ yields 512 leaf boxes when all branches reach the maximum partition depth.

## 4. Purpose

This repository provides the mathematical formulations, theoretical derivations, test system data, and supplementary numerical results supporting the main manuscript.

These materials are intended to facilitate the reproduction and verification of the reported results on power flexibility aggregation, approximation accuracy, computational efficiency, scalability, and transmission–distribution coordinated operation.
