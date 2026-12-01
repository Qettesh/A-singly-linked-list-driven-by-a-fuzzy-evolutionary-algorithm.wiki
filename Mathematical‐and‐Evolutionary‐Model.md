# Mathematical & Evolutionary Model

## 1. Fuzzy Membership Domain
Each node encapsulates a `FuzzyOutput` consisting of:
* A linguistic label $L \in \{\text{"Low"}, \text{"Medium"}, \text{"High"}, \dots\}$
* A continuous membership value $\mu \in [0.0, 1.0]$

## 2. Stochastic Mutation Operator
During an evolutionary generation pass, `FuzzyEvolutionaryAlgorithm` visits each node $i$ and applies a uniform random perturbation $\Delta_i$:

$$\Delta_i \sim \mathcal{U}(-0.05, +0.05)$$

The candidate membership value $\mu'_{i}$ is computed as:

$$\mu'_{i} = \mu_i + \Delta_i$$

## 3. Boundary Clamping Invariant
Because unconstrained stochastic drift can push $\mu'_{i}$ outside valid fuzzy set bounds ($< 0.0$ or $> 1.0$), every mutation is strictly clamped:

$$\mu_{\text{next}} = \min\Big(1.0, \max\big(0.0, \mu_i + \Delta_i\big)\Big)$$

This guarantees that all nodes across the linked list remain mathematically valid fuzzy truth values across arbitrary numbers of evolutionary passes.
