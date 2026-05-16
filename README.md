# Hop-paal 🐸: A Formal Frogger Journey

**Formal Methods and Models of Concurrency** **Politecnico di Milano — A.Y. 2025/2026** 

## 📌 Overview
**Hop-paal** is a complete formal model of the classic arcade game *Frogger (Atari 2600, Difficulty B)*, built using **UPPAAL 5.0**. The project bridges the gap between continuous-feeling gameplay and strict formal verification by mapping the arcade mechanics into timed automata. 

This repository contains two distinct UPPAAL models to evaluate different aspects of the game:
1. **Symbolic Model (`frogger_symbolic.xml`):** A highly optimized, row-based Network of Timed Automata (NTA) designed for exhaustive TCTL state-space verification.
2. **Stochastic Model (`frogger_stochastic.xml`):** A per-entity Network of Stochastic Timed Automata (NSTA) designed for Statistical Model Checking (SMC) to analyze probabilistic movement strategies.

## 🏗️ Key Engineering Contributions
* **Row-Based Clock Abstraction:** Reduced the symbolic model from a computationally infeasible 34 clocks down to **14 clocks** by grouping entities with shared timing characteristics into single row automata. 
* **True Modulo Wrapping & Wormhole Safety:** Toroidal grid boundaries are enforced mathematically. Frogs riding off-screen logs preserve their relative offsets and remain safe during off-screen transitions.
* **Inline Collision Detection:** Implemented `checkFrogSafety()` to execute directly during movement transitions, eliminating the need for complex, state-exploding monitor synchronization.
* **Active-Clock Reduction:** Utilized an environment-only toggle (`FROGGER_MODE=0`) to aggressively cut down the DBM size for universal properties (e.g., deadlock freedom).

---

## 📂 Repository Structure
* `frogger_symbolic.xml` - UPPAAL model for TCTL queries (Reachability, Liveness, Safety).
* `frogger_stochastic.xml` - UPPAAL model for SMC queries (Probability, Expected values).
---

## 🚀 How to Run the Models

### Prerequisites
You must have **UPPAAL 5.0** (or higher) installed. Open the `.xml` files directly in the UPPAAL GUI.

### 1. Verifying the Symbolic Model
Open `frogger_symbolic.xml`. To manage the state space, the model is split into two variants using a global constant.

**To run Queries I & II (Environment only / Safety):**
1. Go to Global Declarations.
2. Set `const int FROGGER_MODE = 0;`
3. Go to the Verifier tab and run Q-I and Q-II. (Completes in ~10 seconds).

**To run Queries III to VII (Player Reachability):**
1. Go to Global Declarations.
2. Set `const int FROGGER_MODE = 1;`
3. Go to the Verifier tab and run Q-III through Q-VII.

### 2. Running the Stochastic Model
Open `frogger_stochastic.xml`. This model evaluates two different probabilistic movement strategies. You can toggle between them by modifying the system declaration.

**To run the Baseline Strategy (Aggressive forward bias):**
1. Go to System Declarations.
2. Ensure the system line includes the default frogger:
   `system FroggerSMC, TruckVehicle, ...`
3. Run the SMC queries in the Verifier.

**To run the Cautious Strategy (Lateral movement bias, no retreat):**
1. Go to System Declarations.
2. Swap out the template name to the alternative model:
   `system FroggerAltSMC, TruckVehicle, ...`
3. Run the SMC queries in the Verifier.

### 3. 💻 Running via Command Line (`verifyta`)
UPPAAL includes a highly efficient, headless command-line verifier called `verifyta`. This is ideal for running verification without the GUI overhead.

**Prerequisite:** Ensure your UPPAAL binary folder (e.g., `uppaal/bin-macOS` or `uppaal/bin-Linux`) is added to your system's `PATH` environment variable.

**1. Executing the Symbolic Model**
To evaluate all queries embedded within the XML file, run:
```bash
verifyta frogger_symbolic.xml
```

**2. Executing the Stochastic Model (SMC)**
To run the statistical simulations and probability estimations, run:
```bash
verifyta frogger_stochastic.xml
```

**⚠️ Note on Configurations for CLI:**
Because UPPAAL compiles the state space based on the global declarations, you cannot pass variables directly via the command line. To test different configurations (e.g., switching `FROGGER_MODE` from `0` to `1`, or swapping `FroggerSMC` to `FroggerAltSMC`), simply open the `.xml` file in any standard text editor, modify the declaration/system block, save the file, and re-run the `verifyta` command.

---

## 📊 Detailed Summary of Results

### 1. Symbolic Model Verification (TCTL)
The symbolic model was verified using UPPAAL's exact state-space exploration. By utilizing the row-based clock reduction (14 clocks) and active-clock environment toggles, all queries were proven tractable and evaluated to **Satisfied**.

| # | Property (Meaning) | Formula | Result | States Explored | Time |
|:---:|---|---|:---:|---:|---:|
| **I** | **Deadlock Freedom**<br>The environment never deadlocks. | `A[] not deadlock` | **Sat.** | 526,801 | ~10s |
| **II** | **Boundary Safety**<br>Entities remain strictly within map bounds. | `A[] (bounds invariant)` | **Sat.** | 526,801 | ~8s |
| **III** | **Bay Reachability**<br>Frogger can successfully reach the first bay. | `E<> bayOcc[0]` | **Sat.** | 260,934 | ~4s |
| **IV** | **Exact Score State**<br>Frogger can reach bay 2 with exactly 17 points. | `E<> score==17 && bayOcc[2]` | **Sat.** | 57,342 | ~1s |
| **V** | **Midpoint Survival**<br>Frogger can reach the median after exactly 2 deaths. | `E<> frogAlive && frogY==6 && lives==3` | **Sat.** | 9,558,413 | ~3m |
| **VI** | **Exact Timing constraint**<br>Frogger is alive on a log at exactly t=10s. | `E<> frogAlive && frogRide>=0 && gt==100` | **Sat.** | 26,174,681 | ~9m |
| **VII** | **Hazard Reachability**<br>Frogger can be killed by a submerging turtle. | `E<> frogOnSubmergedDiver()` | **Sat.** | 227,995 | ~4s |

**Key Takeaway:** The model perfectly preserves the game's strict mechanical rules without state-space explosion. Universal properties (Q-I, Q-II) verified rapidly using the environment-only abstraction, while exact-time existential properties (Q-VI) successfully completed by leveraging the reduced 14-clock configuration.

### 2. Stochastic Model Analysis (SMC)
Statistical Model Checking was used to simulate continuous gameplay and compare two distinct probabilistic movement strategies:
* **Baseline Strategy:** Aggressive forward movement (Up: 50%, Down: 10%, Left: 20%, Right: 20%).
* **Cautious Strategy:** High lateral bias, no retreat (Up: 20%, Down: 0%, Left: 40%, Right: 40%).

| Verification Metric | Baseline Strategy | Cautious Strategy |
|---|:---:|:---:|
| **Pr(Level 1 Complete with score ≥ 200)** | [0, 0.05] | [0, 0.05] |
| **Pr(Vehicle Death within 30s)** | **[0.95, 1.0]** | **[0.95, 1.0]** |
| **Pr(Drowning within 30s)** | 0.170 ± 0.046 | 0.197 ± 0.047 |
| **Expected Max Score (in 5 min)** | **21.51 ± 1.24** | **21.72 ± 1.39** |
| **Expected Bays Filled (in 5 min)** | ≈ 0 | ≈ 0 |

### Key Takeaway
The data reveals that in a dense, high-death-rate environment like Frogger, altering fixed-probability movement weights has almost no impact on overall success. Both strategies converged on nearly identical expected maximum scores (≈ 21.5) because vehicle collisions overwhelmingly terminate lives (Pr ≥ 0.95) before positional preferences can compound into long-term survival. The slightly higher drowning rate in the Cautious strategy (~19.7%) reflects the danger of increased lateral loitering in the river rows. Meaningful improvement would require environment-aware behaviour, such as selectively crossing rows only when safe gaps are available.


---
