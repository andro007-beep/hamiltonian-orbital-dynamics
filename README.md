# Hamiltonian Orbital Dynamics

### Hamilton–Jacobi Theory, Gravitational Perturbations, and Orbital Predictability

**Author:** Andro J. Romero C.  
**Institution:** Florida State University — Department of Physics  
**Language:** Python  
**Current implementation:** Model VII

## 1. Project Overview

A computational framework for investigating orbital predictability in nearly integrable gravitational Hamiltonian systems under planetary perturbations.

Originally developed using Newtonian gravitational equations and Euler integration, the project evolved through successive numerical implementations toward canonical Hamiltonian mechanics, Hamilton–Jacobi perturbation theory, nonlinear stability analysis, and statistical uncertainty propagation.

The current implementation investigates gravitational perturbations using a Sun–Jupiter-inspired planar circular restricted three-body problem (CR3BP), with a configurable planetary mass parameter.

## 2. Research Question

How do gravitational perturbations disrupt the quasiperiodic structure of nearly integrable Hamiltonian systems, and how does this disruption affect orbital predictability?

The investigation focuses on three interconnected problems:

- The emergence of orbital resonances and the breakdown of perturbative approximations near small denominators.
- The numerical characterization of regular and chaotic trajectories in gravitational phase space.
- The propagation of initial-condition uncertainty through nonlinear orbital dynamics.

## 3. Mathematical Framework

The system is investigated through a perturbed Hamiltonian of the form

$$H(I,\theta)=H_0(I)+\varepsilon H_1(I,\theta)$$

where:

- $H_0$ represents the integrable Keplerian Hamiltonian.
- $H_1$ represents the gravitational perturbation.
- $\varepsilon$ controls the perturbation strength.
- $I$ and $\theta$ represent action-angle variables.

Model VII implements:

- Exact Keplerian Hamilton–Jacobi action-angle dynamics.
- Analytical radial and angular action variables.
- Keplerian frequency Hessian and Hamiltonian degeneracy analysis.
- First-order Hamilton–Jacobi homological equations.
- Fourier construction of perturbative generating functions.
- Canonical restricted three-body Hamiltonian dynamics.
- Hamiltonian variational equations and state-transition matrices.

## 4. Computational Experiments

| Experiment | Computational objective |
|---|---|
| Keplerian validation | Benchmark numerical trajectories against analytical solutions. |
| Hamilton–Jacobi perturbation | Construct first-order generating functions using Fourier decomposition. |
| Small-denominator analysis | Identify resonant contributions and limitations of perturbation theory. |
| Restricted three-body dynamics | Simulate trajectories under planetary gravitational perturbations. |
| Lagrange-point analysis | Evaluate equilibrium stability through linearized dynamics. |
| Poincaré sections | Characterize regular and irregular phase-space structures. |
| Frequency diffusion | Quantify changes in fundamental orbital frequencies. |
| Lyapunov analysis | Estimate finite-time sensitivity to initial conditions. |
| Perturbation sweep | Investigate orbital behavior under varying perturbation strengths. |
| Uncertainty propagation | Compare linear covariance propagation against nonlinear Monte Carlo simulations. |

## 5. Numerical Implementation

| Parameter | Default configuration |
|---|---|
| ODE integrator | DOP853 |
| Relative tolerance | 1e-10 |
| Absolute tolerance | 1e-12 |
| Jupiter-like mass parameter | 0.0009537 |
| Main simulation duration | 250 normalized time units |
| Trajectory output samples | 12,000 |
| Monte Carlo realizations | 128 |
| Monte Carlo propagation duration | 30 normalized time units |
| Random seed | 2026 |
| Unit system | Normalized canonical units |

Individual computational experiments can be enabled or disabled through the global configuration.

## 6. Numerical Reliability

Physical consistency and numerical accuracy are investigated through:

- Analytical Keplerian benchmarks.
- Jacobi constant conservation.
- Hamilton–Jacobi homological equation residuals.
- Small-denominator and resonance diagnostics.
- Variational state-transition matrix propagation.
- Linear versus nonlinear covariance comparison.
- Identification of collision-terminated trajectories.

These diagnostics are used to assess numerical reliability and distinguish physical sensitivity from potential computational artifacts.

## 7. Software and Technical Implementation

- **NumPy:** Numerical arrays, matrix operations, and vectorized calculations.
- **SciPy:** Adaptive differential equation integration, root finding, Fourier analysis, and signal processing.
- **Pandas:** Numerical experiment summaries and CSV data export.
- **Matplotlib:** Orbital trajectories, phase-space structures, frequency diagnostics, and uncertainty distributions.
- **Jupyter Notebook:** Interactive scientific experimentation.
- **Git/GitHub:** Version history and project documentation.

The implementation incorporates configurable experiments, reproducible random sampling, numerical solver error handling, and automated result-directory creation.

## 8. Aerospace and Engineering Relevance

The project addresses computational problems relevant to orbital trajectory analysis:

- Predictability under gravitational perturbations.
- Stability near orbital resonances and equilibrium points.
- Sensitivity of trajectories to initial position and momentum.
- State-transition matrix computation.
- Linearized and nonlinear uncertainty propagation.
- Numerical verification of dynamical simulations.

These techniques are relevant to astrodynamics, spacecraft trajectory analysis, scientific software development, and computational engineering.

## 9. Model Evolution

The repository documents successive stages of development, from direct integration of Newtonian gravitational equations to Hamiltonian perturbation theory and nonlinear orbital stability analysis.

Earlier implementations are preserved to document the evolution of the physical assumptions, mathematical formulations, numerical algorithms, and diagnostic capabilities.

## 10. Execution

Install the required Python dependencies:

```bash
pip install numpy scipy pandas matplotlib jupyter
```

Open the desired model in Jupyter Notebook, configure the experiment parameters, and execute the simulation.

Model VII creates the following results directory:

```text
Model_VII_Results/
```

Numerical summaries are exported as CSV files, while scientific visualizations are displayed within the notebook.

## 11. Scientific Limitations

- The Keplerian Hamiltonian is degenerate; standard nondegenerate KAM theory cannot be applied directly.
- Numerical phase-space diagnostics do not constitute rigorous proofs of invariant-torus persistence.
- Finite-time Lyapunov exponents and frequency diffusion require further convergence and integration-duration studies.
- The default initial-condition covariance is synthetic.
- The first-order perturbation experiment assumes prescribed circular planetary motion.
- Model VII uses adaptive DOP853 integration rather than a symplectic integrator.
- Full finite-mass N-body dynamics, post-Newtonian corrections, and astronomical ephemeris validation are not integrated into the current Model VII implementation.

The framework is an ongoing independent computational physics project rather than a validated operational mission-analysis system.
