# AI Assignment
---

### **Section A: Local Search Algorithms**

#### **Q1. First-Choice & Stochastic Hill Climbing**
* **Implementation**: Developed separate Python functions for First-Choice and Stochastic Hill Climbing to navigate a 12-state integer landscape.
* **Logic**: First-Choice HC moves to the first strictly better neighbor found, while Stochastic HC picks randomly from all strictly uphill neighbors.
* **Plateau Handling**: Modified the algorithms to detect plateaus and implemented a **sideways-move extension** capped at 10 moves to explore flat fitness regions.

#### **Q2. Random Restart Hill Climbing**
* **Goal**: Solve a warehouse robot shelf-placement problem on a 14-position 1D landscape containing multiple local optima.
* **Method**: Implemented a `random_restart_hc` function that initiates search from random positions to avoid being trapped in local optima.
* **Analysis**: Compared empirical success rates against the theoretical probability formula $P=1-(1-p)^{n}$ across different restart counts ($n$).

#### **Q3. Diagnosing & Fixing Hill Climbing Failures**
* **Diagnosis Tool**: Created a function to automatically identify three failure modes: **Local Maxima**, **Plateaus**, and **Ridges** (oscillations).
* **N-Queens Solver**: Applied Stochastic HC with Random Restarts to the 8-Queens problem, using a fitness function that counts attacking pairs.
* **Benchmarking**: Analyzed why local search struggles with N-Queens, specifically referencing the structure of the conflict landscape.

---

### **Section B: Genetic Algorithms**

#### **Q4. Full Genetic Algorithm Implementation**
* **Task**: Maximize the function $f(x) = -x^2 + 14x + 5$ where $x$ is represented by a 4-bit binary string.
* **Components**: Built core operators including **Roulette Wheel selection**, **single-point crossover**, and **bit-flip mutation**.
* **Experiments**: Evaluated the impact of **elitism** and varying mutation rates on the population's ability to reach the global optimum.

#### **Q5. Course Scheduling Problem**
* **Problem**: Assign 6 courses to 3 rooms and 4 time slots without overlaps.
* **Constraint Handling**: Implemented a **repair function** that detects conflicting assignments after crossover and reassigns them to conflict-free slots.
* **Selection**: Used **tournament selection** (size=2) to maintain selection pressure within the population.

---

### **Section C: Real-World Application**

#### **Q6. Building a Driver Positioning System**
* **Scenario**: Position 10 drivers in a $6\times6$ city grid to maximize demand coverage while accounting for a supply penalty.
* **Comparison**: Performed a head-to-head trial between **Random Restart HC** (30 restarts) and a **Genetic Algorithm** (30 population, 100 generations).
* **Research**: Documented a real-world case study where these algorithms were used for industrial vehicle dispatching or resource placement.
