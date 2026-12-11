### Hi, I'm Baltasar 👋

Computer Engineering graduate (University of Jaén, 2026), software engineering track,
with hands-on **R&D experience**. I work on **combinatorial optimization and
quantum computing from the software side** — modelling hard problems as QUBO /
Ising and building the tooling to solve and simulate them.

My bachelor's thesis (graded 10/10) benchmarked quantum simulation frameworks and
solved optimization problems with QAOA in Qiskit. The first three projects below
are the reusable, tested core of that work — one problem domain across three
languages; the fourth puts the same optimization ideas inside a real product.

| Project | What it does | Stack |
|---|---|---|
| **[qubo-forge](https://github.com/dr-andromeda/qubo-forge)** | Model combinatorial problems (Max-Cut, knapsack, graph colouring, TSP…) as QUBO and solve them with classical or quantum (QAOA) backends, from one model object | Python · Qiskit · pytest · mypy · CI |
| **[statevector-sim](https://github.com/dr-andromeda/statevector-sim)** | Header-only quantum circuit simulator: `O(2ⁿ)` strided-pair gate application, OpenMP-parallel, checked against analytic Bell / GHZ / QFT results | C++17 · CMake · Catch2 |
| **[metaheuristics-jvm](https://github.com/dr-andromeda/metaheuristics-jvm)** | Simulated annealing / tabu search / genetic solvers for QUBO, behind a Spring Boot REST service with database persistence | Java 21 · Spring Boot · JPA · JUnit · JMH |
| **[fantasy-laliga-assistant](https://github.com/dr-andromeda/fantasy-laliga-assistant)** | Decision-support tool for LaLiga Fantasy: a points predictor, exact and QUBO-based (via qubo-forge) transfer optimizers, a walk-forward backtest, and two live data providers behind one adapter interface | Python · Pydantic · Typer · pytest · mypy --strict · CI |
| **[thesis code](https://github.com/dr-andromeda/Theoretical-Practical-Study-Fundamentals-and-Implementation-of-Quantum-Algorithms)** | Framework benchmarking (Qiskit / Cirq / PennyLane), Grover's search over MongoDB, QAOA portfolio optimization | Python · Qiskit |

**Currently:** open to work — software engineering and R&D roles. Based in Spain, open to relocation; remote and hybrid welcome. I spent
2024–25 on exchange at Ritsumeikan University in Osaka.

- **Spoken:** Spanish (native) · English (C1, certified) · some Japanese
- **Code:** Java · Python · C++ · C · SQL · MATLAB

[Website](https://dr-andromeda.github.io) &nbsp;·&nbsp; [CV](https://dr-andromeda.github.io/Baltasar-Hurtado-CV.pdf) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/baltahurjim) &nbsp;·&nbsp; baltahurtado16@gmail.com
