# Smart Building Energy Optimization using Reinforcement Learning (Q-Learning)

This project implements a Reinforcement Learning (RL) framework using the **Q-Learning** algorithm to optimize building energy consumption. By analyzing historical environmental variables and occupancy indicators, the agent learns an optimal policy to reduce electrical energy demand while preserving human thermal comfort within the facility.

## 📌 Project Overview

In smart city infrastructures, HVAC (Heating, Ventilation, and Air Conditioning) systems account for a major share of a building's overall energy consumption. This project simulates an RL environment using a tabular Q-Learning approach where the agent dynamically scales down or adjusts energy load based on weather patterns and calendar inputs.

### Key Features:
- **State Discretization:** Processes continuous meteorological features into adaptive discrete quantiles (Bins).
- **Multi-Objective Reward Function:** Seamlessly balances energy reduction rewards with strict penalties for breaking human thermal comfort limits.
- **Exploration vs. Exploitation:** Employs an Epsilon-Greedy policy to guarantee comprehensive space exploration and effective convergence.

---

## 📊 Dataset Structure

The algorithm processes a continuous time-series dataset (`db_building_A.csv`) containing the following critical feature matrix:

| Feature Name | Description | Preprocessing Applied |
| :--- | :--- | :--- |
| `ENERGY` | Total electrical energy consumption of the building | Target variable (continuous) |
| `T2M` | 2-meter air temperature | MinMax Scaled & Binned (Quantiles) |
| `T2M_MIN` | Minimum 2-meter air temperature | MinMax Scaled & Binned (Quantiles) |
| `RH2M` | Relative humidity at 2 meters | MinMax Scaled & Binned (Quantiles) |
| `HOLIDAY` | Boolean indicator for public holidays/weekends | Encoded to Binary (0 or 1) |

---

## ⚙️ RL Environment Architecture

### 1. State Space (S)
The environment states are represented as a discrete 4-dimensional tuple tracking environmental contexts:
$$\text{State} = (T_{2M\_bin}, T_{2M\_MIN\_bin}, RH_{2M\_bin}, Holiday\_bin)$$

### 2. Action Space (A)
The agent controls energy consumption dynamically through 5 discrete actions:
- `Action 0`: Drastic Consumption Reduction (-10% demand adjustment)
- `Action 1`: Mild Consumption Reduction (-5% demand adjustment)
- `Action 2`: Maintain Baseline Status Quo (0% adjustment)
- `Action 3`: Mild Consumption Increase (+5% demand adjustment)
- `Action 4`: Drastic Consumption Increase (+10% demand adjustment)

### 3. Reward Function (R)
The reward combines economic power savings and thermal limits:
$$\text{Reward} = \beta_1 \cdot (\text{Energy}_{\text{current}} - \text{Energy}_{\text{next}}) + \text{Comfort Penalty/Reward}$$
*The comfort metric enforces a soft bounds rule checking scaled standard temperatures.*

---

## 🚀 Getting Started

### Prerequisites
Ensure your Python environment contains the standard scientific stack packages. You can install them via pip:
```bash
pip install pandas numpy matplotlib scikit-learn
