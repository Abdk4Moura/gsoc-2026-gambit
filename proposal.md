# GSoC 2026 Proposal: A Layout Algorithm for Visualising Game Trees

**Project:** Gambit -- The package for computation in game theory  
**Idea:** #3 -- A layout algorithm for visualising game trees  
**Contributor:** Abdulkabir Kolawole Agboola  
**Email:** work.kaiserlautern@gmail.com  
**GitHub:** [Abdk4Moura](https://github.com/Abdk4Moura)  
**Size:** 350 hours  
**Difficulty:** Hard  
**Mentors:** Ed Chalstrey (primary); Ted Turocy (secondary); Bernhard von Stengel (supporting)  

---

## 1. Synopsis

The `draw_tree` package produces publication-ready visualisations of extensive-form game trees. Its current layout algorithm, inherited from Gambit's legacy C++ GUI, fails to produce satisfactory renderings for many games in Gambit's catalog -- particularly large games with numerous information sets. This project will design, implement, and test a new layout algorithm that produces clear, aesthetically pleasing renderings across the full range of games Gambit supports.

## 2. Problem Statement

Extensive-form game trees differ fundamentally from standard trees in graph theory because of **information sets** -- groups of decision nodes where a player cannot distinguish between the states. Visualising information sets requires that grouped nodes be positioned close together or on the same horizontal level, creating constraints that conflict with typical tree layout objectives (minimising width, avoiding edge crossings, maintaining symmetry).

The current layout algorithm in `draw_tree` (in `gambit_layout.py`) was ported from Gambit's GUI codebase, which traces back to the 1990s. While adequate for small, well-structured games, it exhibits several limitations:

1. **Poor scaling:** Large games with many levels produce cramped or overlapping labels.
2. **Information set rendering:** Games with complex information set structures (many sets, sets spanning wide subtrees) produce confusing visual output where set boundaries overlap or nodes in the same set are placed far apart.
3. **Limited aesthetic optimisation:** The algorithm uses a relatively simple recursive placement strategy without post-processing passes to improve global aesthetics.
4. **Fixed layout assumptions:** The algorithm assumes a top-down orientation and does not adapt well to games with highly asymmetric subtrees.

These issues are documented by the Gambit team's own assessment that the algorithm "doesn't nicely render all the examples in Gambit's catalog of games, especially large ones with many information sets."

## 3. Proposed Approach

### 3.1 Literature Review and Benchmarking (Weeks 1--2)

**Deliverables:** Written survey document; benchmark test suite; baseline quality metrics.

- Survey the tree drawing literature, focusing on:
  - Classical algorithms: Reingold-Tilford (1981), Walker (1990), Buchheim-Junger-Leipert (2002) for layered tree drawing
  - Constraint-based approaches: Dwyer et al. for stress-minimisation with constraints
  - Information-set-specific considerations from game theory visualisation literature
- Catalogue all games in Gambit's game catalog and `draw_tree/games/` directory
- Develop quantitative quality metrics:
  - **Node overlap count** (hard constraint violation)
  - **Information set compactness:** average horizontal span of nodes within each information set
  - **Edge crossing count**
  - **Aspect ratio** of the bounding box
  - **Label readability:** minimum distance between label bounding boxes
  - **Symmetry preservation:** deviation from symmetric placement of symmetric subtrees
- Run the existing algorithm on the full catalog and record baseline metrics
- Produce a visual gallery of "problem cases" to guide algorithm development

### 3.2 Algorithm Design (Weeks 3--5)

**Deliverables:** Algorithm specification document; pseudocode; complexity analysis.

The proposed algorithm will use a **multi-pass, constraint-aware approach**:

#### Pass 1: Initial Tree Layout (Buchheim-Junger-Leipert variant)
- Assign each node to a layer based on depth (decision level)
- Compute initial horizontal positions using a linear-time tree layout algorithm (BJL)
- This produces an aesthetically good tree layout *ignoring* information sets

#### Pass 2: Information Set Constraint Injection
- For each information set, compute the constraint that member nodes should share the same vertical level (sublevel alignment)
- Identify conflicting constraints (information sets whose members span multiple levels)
- Resolve conflicts using a priority scheme:
  - Information sets with more members get higher priority
  - Information sets at earlier decision levels get higher priority
  - Allow controlled sublevel splitting when constraints are irreconcilable

#### Pass 3: Horizontal Compaction with Separation Constraints
- Formulate horizontal positioning as a constraint satisfaction problem:
  - **Minimum separation** between sibling subtrees
  - **Information set proximity:** nodes in the same information set should be as close horizontally as possible
  - **Label clearance:** node labels and action labels must not overlap
- Solve using a sweep-based approach (linear in the number of nodes) or, for complex cases, a simple quadratic programming formulation
- Introduce **adaptive width scaling** based on subtree complexity

#### Pass 4: Aesthetic Refinement
- Centre parent nodes over their children (where information set constraints permit)
- Balance whitespace distribution
- Adjust terminal node alignment (supporting the existing `shared_terminal_depth` option)
- Apply `level_scaling`, `width_scaling`, `sublevel_scaling` user parameters as post-processing transformations

#### Handling Large Games
- For games exceeding a configurable node count threshold, switch to a **collapsed subtree mode** where repeated structures are visually compressed
- Implement **viewport-aware rendering** hints in the output (useful for future interactive viewers)

### 3.3 Implementation (Weeks 5--9)

**Deliverables:** Working implementation in `draw_tree`; passes existing test suite; API-compatible.

Implementation plan, mapped to the `draw_tree` codebase:

1. **`new_layout.py`** (new module): Core layout algorithm implementation
   - `class GameTreeLayout`: Main layout engine
   - `def compute_layout(game, **params) -> LayoutResult`: Entry point
   - Internal methods for each pass described above
   - All coordinate computation in abstract units; scaling applied at render time

2. **`layout.py`** (modify): Extend `LayoutResult` data structures if needed to carry additional layout metadata (information set regions, collapsed subtree markers)

3. **`core.py`** (modify): Wire the new layout algorithm as the default when rendering from `pygambit` game objects, with a fallback option to the old algorithm via a `layout_algorithm` parameter

4. **`gambit_layout.py`** (preserve): Keep the existing algorithm available for comparison and as a fallback

5. **API compatibility:** All existing `draw_tree` parameters (`scale_factor`, `level_scaling`, `width_scaling`, `sublevel_scaling`, `shared_terminal_depth`, `color_scheme`, `edge_thickness`, `action_label_position`) will continue to work with the new algorithm

### 3.4 Testing and Validation (Weeks 9--11)

**Deliverables:** Comprehensive test suite; visual regression gallery; benchmark comparison report.

- **Unit tests:** Test each pass independently with synthetic game trees of known structure
- **Integration tests:** Run the full pipeline on every game in the Gambit catalog
- **Visual regression tests:** Generate before/after images for all catalog games; produce a comparison gallery (HTML or PDF)
- **Metric comparison:** Show quantitative improvement on the metrics defined in Phase 1
- **Edge case testing:**
  - Single-player games (decision trees)
  - Games with chance nodes
  - Games with many players (>2)
  - Games with deeply nested information sets
  - Very large games (100+ nodes)
  - Games with non-terminal payoffs
- **Performance testing:** Layout computation time should remain sub-second for games up to 500 nodes; sub-5s for games up to 5000 nodes
- Contribute to open issues: [#23 (Improve draw_tree test suite)](https://github.com/gambitproject/draw_tree/issues/23)

### 3.5 Documentation and Polish (Weeks 11--12)

**Deliverables:** Updated documentation; tutorial notebook; algorithm description document.

- Update `draw_tree` README with description of the new algorithm and any new parameters
- Write a Jupyter notebook tutorial demonstrating the algorithm on complex games, comparable to the existing Tutorial 4 in the Gambit docs
- Write an algorithm description document (suitable for `specs.pdf` or a separate technical note) explaining the design decisions and trade-offs
- Contribute to open issue: [#27 (Full draw_tree documentation)](https://github.com/gambitproject/draw_tree/issues/27)
- Write a blog-style summary of the project for the GSoC final report

## 4. Timeline

| Week | Dates (approx.) | Phase | Key Deliverables |
|------|-----------------|-------|------------------|
| 1-2 | Community bonding + Week 1-2 | Literature review & benchmarking | Survey document; benchmark suite; baseline metrics |
| 3-4 | Week 3-4 | Algorithm design | Algorithm spec; pseudocode; complexity analysis |
| 5 | Week 5 | Design finalisation + prototyping | Prototype of Pass 1 + Pass 2 on small games |
| 6-7 | Week 6-7 | Core implementation | Passes 1-3 implemented; basic rendering working |
| 8-9 | Week 8-9 | Full implementation | Pass 4; large game handling; API integration |
| -- | Midterm | **Midterm evaluation** | Working algorithm on small-medium games |
| 10 | Week 10 | Testing & validation | Full test suite; catalog comparison gallery |
| 11 | Week 11 | Bug fixes & edge cases | All catalog games render correctly |
| 12 | Week 12 | Documentation & final report | Docs, tutorial notebook, blog post |

## 5. Relevant Experience

### Visualisation and Spatial Algorithms
- **Rust geometry engine** (ongoing): Building a spatial data structures and rendering pipeline engine in Rust, including scene graphs, coordinate transformations, and GPU compute patterns. Directly applicable to layout computation and coordinate geometry.
- **Egregoria (Rust city simulation):** Contributor to the geometry engine of a city simulation project, working with spatial indexing, road network layout, and rendering.

### Scientific Computing and Numerical Methods
- **Seismological research (University of Lagos):** Built sensor data pipelines with signal processing (FFT, filtering, waveform analysis) in MATLAB. Experience with numerical precision, data validation, and scientific reproducibility.
- **Freelance scientific computing:** Developed computational models and numerical algorithms; validated outputs against analytical solutions.

### Open Source and Systems Engineering
- **Dart FFI / ffigen (LLVM/libclang):** Contributing to the official Dart FFI binding generator. Work involves LLVM AST traversal, code generation, and build system integration. Demonstrates ability to work in complex, well-established open source codebases with thorough review processes.
- **n8n-nodes-neuphonic:** Published open-source integration nodes; adopted by external engineers.

### Relevant Academic Background
- **Operations Research:** Linear programming, network optimisation, constraint satisfaction, decision analysis -- the mathematical toolkit for formalising layout quality as an optimisation problem.
- **Numerical Computing / Real Analysis:** Foundation for reasoning about algorithm convergence, numerical stability, and approximation guarantees.
- **Signal Processing:** Experience with multi-dimensional data analysis and transformation.

### Python Proficiency
- Advanced Python across backend systems (FastAPI, Django), scientific computing (NumPy, MATLAB-to-Python migration), and tooling. Comfortable with Python packaging, testing (pytest), and documentation.

## 6. Motivation

I am drawn to this project because it combines three areas I find deeply engaging: **mathematical optimisation** (formalising "good layout" as a constrained objective), **algorithm design** (developing an efficient solution to a well-defined but hard problem), and **visual communication** (producing output that makes complex game structures immediately legible to researchers and students).

The fact that the draw_tree package directly supports Gambit's mission of being the reference tool for computational game theory -- and that the output ends up in published papers and classroom materials -- gives the work a tangible impact that motivates me beyond the technical challenge.

## 7. Communication Plan

- **Weekly written updates** posted to the agreed channel (GitHub issue, mailing list, or Slack)
- **Regular video/voice catch-ups** with mentors at a mutually agreed schedule (weekly or bi-weekly)
- **All code submitted via pull requests** to the draw_tree repository, with incremental, reviewable changes
- **Early and frequent feedback cycles:** I will share work-in-progress screenshots and metric comparisons from Week 3 onwards to ensure the algorithm direction aligns with mentor expectations

---

**Abdulkabir Kolawole Agboola**  
Lagos, Nigeria  
work.kaiserlautern@gmail.com  
GitHub: [Abdk4Moura](https://github.com/Abdk4Moura)
