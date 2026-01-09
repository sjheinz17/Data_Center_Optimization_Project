# 🌐 Data Center Network Optimizer

**Tech Stack:** Python, Streamlit, PuLP (Linear Programming), Plotly  
**Domain:** Operations Research, Supply Chain Analytics, Sustainability

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red)
![Optimization](https://img.shields.io/badge/Optimization-PuLP-green)

---

### 📖 Project Overview
This project is an interactive decision-support tool designed to optimize the physical location of Data Centers in the United States. 

Solving for optimal site selection is complex because it involves competing objectives: **minimizing cost**, **minimizing carbon footprint**, and **minimizing latency** (distance to users), all while ensuring the sites have enough power capacity (GW) to support the infrastructure.

This application uses a **Two-Stage Linear Programming (LP)** model to mathematically solve this trade-off in seconds.

### 🚀 Key Features
* **Two-Stage Optimization Engine:**
    * *Stage 1:* Maximizes the total reachable population within strict latency limits (Feasibility Check).
    * *Stage 2:* Minimizes a weighted function of **Cost ($/kWh)** and **CO2 Emissions** while meeting a specific population target.
* **Dynamic Constraint Handling:** Users can adjust "Green Penalties" (CO2 importance), Latency limits (ms), and Power Capacity floors (GW) in real-time.
* **Geospatial Visualization:** Interactive Plotly map rendering the selected Data Center nodes and their assigned service clusters.
* **Scenario Planning:** Compare "Cost-Aggressive" vs. "Eco-Friendly" network configurations instantly.

---

### 📊 How It Works (The Math)
The core logic utilizes the `PuLP` library to solve an optimization problem:

1.  **Latency Calculation:** Calculates the Haversine distance between every demand city and candidate site to determine valid connections.
2.  **Feasibility Stage (Maximize Reach):**
    * *Objective:* Maximize total population served.
    * *Constraint:* Max `N` facilities built.
3.  **Cost/Emission Stage (Minimize Impact):**
    * *Objective:* Minimize $\sum (Cost + \lambda \times CO2)$
    * *Constraint:* Must serve at least $X\%$ of the reachable population found in Stage 1.

---

### 🛠️ Installation & Usage

**1. Clone the repository**
```bash
git clone [https://github.com/YOUR_USERNAME/data-center-optimizer.git](https://github.com/YOUR_USERNAME/data-center-optimizer.git)
cd data-center-optimizer
