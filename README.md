# ⚡ Electric Motor Design & Optimization

**Automating Electric Motor Design and Optimisation with Python and FEMM.**

Designed for students and engineers alike, this project removes the barrier of complex scripting. It allows users to focus on the physics and behavior of **Inset Surface Permanent Magnet Synchronous Machines (ISPMSM)**. By providing a streamlined workflow for analyzing and optimizing electric motor topologies, this tool contributes a powerful automation layer to the open-source **py2FEMM** package. 🐍⚙️



---

## 🎯 Why This Matters

This tool bridges the gap between academic theory and industrial simulation. It allows users to visualize how changes in geometry (such as magnet width or air gap) directly affect machine performance without needing to master underlying solver syntax or manual Lua scripting. 💡

Instead of writing scripts by hand, the tool uses a Python backend to generate geometry, define boundary conditions, and execute simulations.

---

## 🚀 Key Features and Capabilities

* **Calculations:** Effortlessly calculate torque angle, average torque, torque ripple, and cogging torque. 📉
* **NSGA-II Optimisation:** Integrated multi-objective evolutionary algorithms to find the optimal trade-off between maximizing torque and minimizing ripple. 🧬
* **Pareto Front Visualisation:** Automatically plots non-dominated solutions to aid in design decision-making. 📊
* **Dynamic Geometry:** Supports distributed and concentrated windings, parameterized rotor geometries, and automated .dxf imports. 🏗️
* **Parallel Execution:** Simulations can be parallelized across 1 to 8 cores for rapid results. 🏎️



---

## 🛠️ Technical Workflow

The system operates through a structured pipeline that moves from user input to high-performance simulation:

1.  **Input:** Users define simulation parameters via a custom **Tkinter** GUI. 🖥️
2.  **Process:** The system generates necessary `.dxf` and `.lua` files, automatically handling geometry creation and material definition. 📂
3.  **Execution:** The Python backend interfaces with **FEMM 4.2** to run the finite element analysis. ⚙️
4.  **Analysis:** Results are processed using **NumPy** to extract performance metrics. 🔍

---

## 💻 Tech Stack

* **Python 3.9+** (Core Logic) 🐍
* **FEMM 4.2** (Finite Element Method Magnetics Solver) 🧲
* **NumPy** (Numerical Processing) 🔢
* **Multiprocessing** (Parallel Simulation Execution) ⚡
* **Tkinter** (GUI Framework) 🖼️

---

## 🏁 Getting Started
This example is a part of, and based on the py2FEMM project. Check out the [py2FEMM repository](https://github.com/tamasorosz/py2femm/) for installation guides, test cases, and the full source code! 🔗

## To continue read the [User Guide](documentation/user_guide.md) and [Examples](documentation/tests_and_examples.md).