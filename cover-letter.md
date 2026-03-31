# Cover Letter -- Google Summer of Code 2026, Gambit Project

**From:** Abdulkabir Kolawole Agboola  
**Email:** work.kaiserlautern@gmail.com  
**GitHub:** [Abdk4Moura](https://github.com/Abdk4Moura)  
**Location:** Lagos, Nigeria  

---

Dear Gambit Team,

I am writing to express my interest in contributing to the Gambit project as a Google Summer of Code 2026 contributor. I have attached my CV for your review and address the requested questions below.

## 1. What interests you most about the Gambit project?

Gambit sits at the intersection of mathematical rigour and software engineering craft -- two domains I care deeply about. My academic background is in Systems Engineering with a specialisation in Artificial Intelligence and Mechatronics at the University of Lagos, where core coursework included Operations Research, Numerical Computing, Real Analysis, and Signal Processing. Operations Research in particular gave me sustained exposure to the mathematical structures (optimisation, equilibrium analysis, decision under uncertainty) that underpin game-theoretic computation.

What draws me specifically to Gambit is its commitment to being the *reference implementation* for computational game theory while remaining fully open source. The combination of a mature C++ core, a growing Python ecosystem (pygambit, draw_tree), and concrete problems in algorithm design and visualisation makes it an ideal project for someone who thinks in terms of both mathematical correctness and engineering trade-offs.

I also find it compelling that Gambit's tooling directly supports research and teaching. Having worked on sensor data acquisition for seismological research and built numerical simulation pipelines, I understand the value of software that researchers can trust to produce correct, reproducible results.

## 2. Which specific project idea(s) are you most interested in and why?

I am most interested in **Idea 3: "A layout algorithm for visualising game trees"** (350 hours, Hard).

**Why this project:**

Extensive-form game trees with information sets present a unique visualisation challenge that is not addressed by general-purpose graph drawing libraries. Information sets create grouping constraints that cut across the hierarchical tree structure, making naive tree layout algorithms inadequate. This is precisely the kind of constrained optimisation problem I find most engaging -- it requires balancing competing aesthetic criteria (minimising edge crossings, respecting information set proximity, maintaining readability at scale) under hard structural constraints.

**Alignment with Gambit's goals:**

The draw_tree package is already used in Gambit's official documentation and is intended for publication-ready output. The current layout algorithm, ported from Gambit's legacy GUI code, does not render all games in the catalog well -- especially large games with many information sets. A new algorithm that handles these cases would directly improve Gambit's value to researchers producing papers and to instructors preparing teaching materials.

**Feasibility given my skills and the time available:**

- **Python proficiency:** The draw_tree package is pure Python with TikZ output. I have advanced Python experience across scientific computing, backend systems, and numerical work (MATLAB -> Python migration experience from my freelance and research work).
- **Visualisation and spatial reasoning:** My work on a Rust geometry processing engine (spatial data structures, scene graphs, rendering pipelines) gives me direct experience with the kind of coordinate geometry and layout computation this project requires. I have also contributed to Egregoria, a Rust city simulation with a geometry engine.
- **Algorithm design:** Operations Research coursework covered linear programming, network optimisation, and constraint satisfaction -- the mathematical toolkit needed to formalise layout quality metrics and develop optimisation-based layout algorithms.
- **C++ reading ability:** While the implementation will be in Python, understanding the legacy C++ layout code in Gambit's GUI is necessary to identify what the current algorithm does well and where it falls short. I have C++ experience from LLVM/libclang work on the Dart FFI binding generator (ffigen).
- **Familiarity with the existing codebase:** The draw_tree package has a clean architecture (`gambit_layout.py` for the current algorithm, `layout.py` for layout data structures, `core.py` for TikZ generation). The 350-hour scope provides adequate time for literature review, algorithm design, implementation, testing against the full Gambit game catalog, and documentation.

## 3. Details of the times of day and days of the week you intend to work

I am based in Lagos, Nigeria (WAT, UTC+1). I intend to work on the project:

- **Monday to Friday:** 09:00 -- 17:00 WAT (08:00 -- 16:00 UTC), with flexibility to extend into evenings as needed
- **Saturdays:** Available for catch-up sessions or focused deep work as needed
- **Total weekly commitment:** 30--40 hours, consistent with the 350-hour / 12+ week scope

I am flexible with scheduling regular catch-ups and can accommodate meeting times convenient for mentors in UK/European time zones (WAT is UTC+1, which overlaps well with UK working hours).

## 4. Is there anything that you'll be studying or working on whilst working alongside us?

I am currently working as a Backend Engineer at Sowota (a B2B cross-border logistics platform). I intend to coordinate my schedule to ensure that GSoC receives my primary focus during the contribution period. I have experience managing concurrent engineering commitments -- I maintained open-source contributions to Dart FFI/LLVM while working full-time -- and I am prepared to adjust my professional commitments as needed to deliver high-quality work on the Gambit project.

I have no concurrent academic obligations during the GSoC period.

---

I have reviewed Gambit's contributor guidance, including the New Contributors guide and the Policy on AI-Assisted Contributions. I look forward to the possibility of contributing to Gambit and am happy to discuss my background or the project in further detail.

Best regards,  
Abdulkabir Kolawole Agboola
