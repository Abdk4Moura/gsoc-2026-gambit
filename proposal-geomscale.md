# GSoC 2026 Proposal: Non-Convex Sampling in dingo

**Organisation:** GeomScale  
**Project:** Non-convex sampling in dingo  
**Type:** Research & Development  
**Languages:** C++ / Python  
**Size:** Large (350 hours)  
**Contributor:** Abdulkabir Kolawole Agboola  
**Email:** work.kaiserlautern@gmail.com  
**GitHub:** [Abdk4Moura](https://github.com/Abdk4Moura)  
**Location:** Lagos, Nigeria (WAT, UTC+1)  
**Affiliation:** University of Lagos (B.Sc. Systems Engineering, AI & Mechatronics)

---

## 1. Project Description

### Background

`dingo` is a Python package for metabolic network analysis that relies on high-dimensional sampling via Markov Chain Monte Carlo (MCMC) methods from the `volesti` C++ library. Currently, `dingo` samples from the **convex** flux space of metabolic networks -- the feasible region defined by stoichiometric constraints and flux bounds, which forms a convex polytope.

However, many biologically relevant problems require sampling from **non-convex** regions. Examples include:

- **Multi-modal flux distributions** arising from regulatory constraints (e.g., gene knockouts, enzyme capacity constraints) that partition the flux space into disconnected or non-convex feasible regions.
- **Unions of polytopes** representing alternative metabolic states (e.g., aerobic vs. anaerobic metabolism).
- **Flux spaces with nonlinear constraints** such as thermodynamic feasibility constraints (second law of thermodynamics applied to reaction directionalities), which create non-convex feasible regions.

Extending `dingo` to support non-convex sampling would significantly broaden its applicability in computational biology, enabling analysis of metabolic networks under more realistic biological constraints.

### Proposed Work

This project will implement non-convex sampling capabilities in `dingo` by:

1. **Implementing non-convex body representations** in `volesti`'s C++ core that `dingo` can call via Cython.
2. **Adapting existing MCMC random walk algorithms** (Billiard Walk, Hit-and-Run variants) to handle non-convex domains, or implementing specialised non-convex samplers.
3. **Exposing the new functionality** through `dingo`'s Python API, maintaining consistency with the existing `PolytopeSampler` interface.
4. **Validating correctness** against known distributions on non-convex domains and benchmarking against naive rejection sampling.

## 2. Technical Approach

### 2.1 Non-Convex Body Representations

The first step is to define what "non-convex" means concretely in the `volesti`/`dingo` context. I propose supporting the following non-convex body types:

#### a) Union of Convex Polytopes
The most natural extension: represent a non-convex region as a union of H-polytopes `P = P_1 ∪ P_2 ∪ ... ∪ P_k`. This covers metabolic networks with discrete alternative states. Implementation involves:
- A new C++ class `UnionOfHPolytopes` in `volesti` that stores a collection of `HPolytope` objects
- Membership oracle: point `x ∈ P` iff `x ∈ P_i` for some `i`
- Boundary oracle: compute intersections with each polytope boundary along a ray, return the nearest

#### b) Polytope with Excluded Regions (Difference of Polytopes)
Represent `P = Q \ (R_1 ∪ R_2 ∪ ... ∪ R_m)` where `Q` is the base polytope and `R_i` are excluded convex regions. This models metabolic networks where certain flux combinations are infeasible due to regulatory constraints.

#### c) Polytope with Nonlinear Constraints
For thermodynamic feasibility: `P = {x ∈ Q : g_i(x) ≤ 0}` where `g_i` are (possibly non-convex) constraint functions. This is the most general but also the most challenging case.

### 2.2 Sampling Algorithms for Non-Convex Domains

Standard MCMC random walks (Billiard Walk, CDHR, RDHR) assume convexity for efficient boundary computation and guaranteed mixing. For non-convex domains, I propose:

#### Algorithm 1: Component-wise Sampling with Mixing (for unions of polytopes)
1. Sample a component `P_i` with probability proportional to `vol(P_i)` (or approximate volume)
2. Run standard convex MCMC within the selected component
3. At regular intervals, attempt cross-component jumps:
   - Propose a point in an adjacent/overlapping component
   - Accept/reject using Metropolis-Hastings to maintain detailed balance
4. Volume ratios can be estimated using `volesti`'s existing volume computation algorithms

#### Algorithm 2: Billiard Walk with Boundary Reflection for Non-Convex Bodies
Adapt `volesti`'s existing Billiard Walk:
1. Shoot a ray from current point in random direction
2. Compute intersections with all boundary segments (both outer and inner boundaries for difference-of-polytopes)
3. Reflect at the nearest valid boundary (skipping excluded region boundaries)
4. This requires modifying the boundary oracle to handle composite boundaries

#### Algorithm 3: Parallel Tempering for Disconnected Regions
For highly disconnected non-convex regions where direct transitions are rare:
1. Run multiple chains at different "temperatures" (scaling the feasible region)
2. At higher temperatures, regions may become connected, enabling transitions
3. Swap states between chains using replica exchange moves
4. The cold chain (temperature=1) gives samples from the target distribution

### 2.3 Integration with dingo's Python API

The new functionality will be exposed through `dingo` following the existing design patterns:

```python
from dingo import MetabolicNetwork, PolytopeSampler

model = MetabolicNetwork.from_json('model.json')

# Define regulatory constraints that create non-convex feasible regions
model.add_knockout_constraints(['gene_A', 'gene_B'])  # creates union of polytopes
# or
model.add_thermodynamic_constraints()  # creates nonlinear constraints

sampler = PolytopeSampler(model)
# Automatically detects non-convex region and selects appropriate algorithm
steady_states = sampler.generate_steady_states(ess=2000)
```

### 2.4 Implementation in the Codebase

**In `volesti` (C++ core):**
- New header files in `include/convex_bodies/` for non-convex body types
- Extend random walk implementations in `include/random_walks/` to handle non-convex oracles
- Unit tests in `test/`

**In `dingo` (Python/Cython layer):**
- Extend the Cython bindings in `dingo/` to expose new body types
- Add constraint specification methods to `MetabolicNetwork`
- Add algorithm selection logic to `PolytopeSampler`
- New tests in `tests/`
- Tutorial notebook demonstrating biological use cases

## 3. Timeline

| Week | Phase | Deliverables |
|------|-------|-------------|
| 1-2 | Literature review & design | Survey of non-convex sampling methods; design document for body representations and algorithm choices |
| 3-4 | `UnionOfHPolytopes` in volesti | C++ class with membership and boundary oracles; unit tests |
| 5-6 | Billiard Walk adaptation | Modified Billiard Walk for unions; component-wise sampler; mixing diagnostics |
| 7 | **Midterm** | Working non-convex sampling for union-of-polytopes in C++; basic Cython bindings |
| 8-9 | Difference-of-polytopes | `DifferenceOfPolytopes` class; adapted random walks; tests |
| 10 | dingo Python integration | Full `PolytopeSampler` integration; `MetabolicNetwork` constraint API |
| 11 | Validation & benchmarking | Correctness validation; performance benchmarks; comparison with rejection sampling |
| 12 | Documentation & polish | Tutorial notebook; API documentation; code cleanup; final report |

## 4. Relevant Experience

### Scientific Computing & Numerical Methods
- **Seismological research (University of Lagos):** Built sensor data acquisition pipelines with signal processing (FFT, filtering, waveform analysis) in MATLAB. Experience with numerical precision, validated outputs against analytical solutions, and worked with high-dimensional sensor data.
- **Freelance scientific computing (2019-2021):** Developed computational models and numerical algorithms in MATLAB and Python; built systems requiring precise data state management.

### C++ & Systems Programming
- **Dart FFI / ffigen (LLVM/libclang):** Contributing to the official Dart FFI binding generator, which uses LLVM's libclang to parse C/C++ headers and produce type-safe bindings. Work involves LLVM AST traversal, C++ code generation, and build system integration.
- **Rust geometry engine (ongoing):** Building spatial data structures, rendering pipeline architecture, and GPU compute patterns. While in Rust rather than C++, the systems programming patterns (memory management, performance-critical numerical code, template-like generics) transfer directly.
- **Egregoria (Rust city simulation):** Contributed to a city simulation's geometry engine -- spatial indexing, coordinate geometry, and rendering.

### Python Proficiency
- **Advanced Python** across backend systems (FastAPI, Django), scientific computing (NumPy, signal processing), and tooling.
- **Cython familiarity:** Through working with FFI binding generators (Dart ffigen) and understanding the C/Python boundary. The `dingo` project uses Cython to bridge volesti's C++ with Python -- the same pattern I work with in ffigen (C/C++ -> generated bindings -> high-level language).

### Relevant Academic Background
- **Operations Research:** Linear programming, network optimisation, constraint satisfaction -- the mathematical foundations for understanding polytope representations and sampling feasibility regions.
- **Numerical Computing & Real Analysis:** Convergence analysis, numerical stability, approximation theory -- essential for reasoning about MCMC mixing times and sampler correctness.
- **Signal Processing:** Experience with Monte Carlo methods, statistical estimation, and high-dimensional data analysis.

### Open Source Track Record
- **Dart FFI / ffigen:** Sustained contribution to a complex, well-established open-source project with rigorous review processes.
- **n8n-nodes-neuphonic:** Published open-source integration nodes; adopted by engineers outside the company.

## 5. Personal Data

- **Name:** Abdulkabir Kolawole Agboola
- **Affiliation:** University of Lagos (B.Sc. Systems Engineering, AI & Mechatronics)
- **Location:** Lagos, Nigeria (WAT, UTC+1)
- **Main studies:** Operations Research, Numerical Computing, Real Analysis, Signal Processing, Embedded Systems, Programming Language Theory. Deep Learning Specialization (DeepLearning.AI), IT Automation with Python (Google).
- **Best programming skills:** Python (advanced), C++ (intermediate-advanced, via LLVM work), Rust (intermediate-advanced), TypeScript. Scientific computing in MATLAB and Python. Systems programming and FFI/binding generation.
- **Programming taste:** I prefer correctness-first engineering with strong type systems and rigorous testing. I gravitate toward systems-level work where mathematical properties matter (numerical stability, convergence guarantees). Comfortable working independently but value code review and structured collaboration. Template/generic metaprogramming (C++/Rust) is a natural fit.
- **Availability:** I am currently working as a Backend Engineer at Sowota. I will coordinate my schedule to ensure GSoC receives primary focus during the contribution period. I have successfully managed concurrent open-source contributions alongside full-time work (Dart FFI/LLVM). No concurrent academic obligations.
- **Post-program involvement:** I intend to remain a contributor to GeomScale. Non-convex sampling is an active research area, and the initial implementation will naturally lead to follow-up work: more sophisticated mixing strategies, additional body types, performance optimisation. I would also be interested in contributing to `volesti`'s core sampling algorithms more broadly.
- **Theory vs. hacking:** Both. My academic background gives me the mathematical foundation to understand the theory behind sampling algorithms, but my professional experience is as an engineer who ships production systems. I can read a paper on MCMC mixing bounds and then implement and benchmark the algorithm.

## 6. Project Test

_[Link to completed project test will be added here]_

Per GeomScale's contributor guidance, I will complete a project test from the dingo or volesti repositories before submitting this proposal. The test solution will be posted on the proposal's wiki page.

---

**Abdulkabir Kolawole Agboola**  
Lagos, Nigeria  
work.kaiserlautern@gmail.com  
GitHub: [Abdk4Moura](https://github.com/Abdk4Moura)
