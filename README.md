# Satellite_Power_Optimization
# 🛰️ Satellite Power Optimization using Reinforcement Learning

Reinforcement learning-based energy management for a satellite's power subsystem a **PPO agent** learns to switch between operating modes (Deep Safe, Power Saving, Normal, High Performance, Emergency) to keep the battery healthy while maximizing science/operational output across repeated sunlight/eclipse orbit cycles.This project was made for Reinforcement Learning Course and for the project to understand the nevironment and the factors  affected by the environment was analysed through NASAEARTHDATA dataset availabel 

---

## 📌 Overview

Satellites operate on a strict energy budget: solar panels only generate power while in sunlight, and the battery must be managed carefully to survive eclipse periods without depleting below a critical threshold. This project frames satellite power management as a **Markov Decision Process** and trains a **Proximal Policy Optimization (PPO)** agent (via Stable-Baselines3) to learn an energy-aware control policy.

The project has two parts:
1. **Battery characterization** : real battery telemetry (voltage, current, capacity, temperature) is loaded from a `.mat` dataset and visualized to understand charge/discharge behavior.
2. **RL environment & training** : a custom `gymnasium` environment (`SatellitePowerEnv`) simulates orbital sunlight cycles, battery state-of-charge dynamics, and mode-dependent power draw. A PPO agent is trained to balance survival (battery health) against performance (science mode usage).

## References:
* Dataset from [NASAEARTHDATA](https://data.nasa.gov/dataset/small-satellite-power-simulation):
- This dataset was used to understand how different battery factors :voltage, current, capacity, temperature, and energy  behave and relate to each other over time (e.g., how voltage decays with time, how capacity/state-of-charge drains during discharge cycles). These real-world relationships informed how the RL environment's physics (battery charge/discharge dynamics) were modeled and normalized before training the PPO agent.
* [Project Report](https://drive.google.com/file/d/17pT7KwxpxvwXKA9Ina7tnMi423NP2rd_/view?usp=sharing)
---

## ⚙️ How It Works

### Environment (`SatellitePowerEnv`)
- **Observation space:** `[battery_capacity, sunlight_flag, net_power_positive_flag, current_load]`
- **Action space:** 5 discrete operating modes
  | Action | Mode | Load |
  |---|---|---|
  | 0 | DEEP_SAFE | 0.01 |
  | 1 | POWER_SAVING | 0.03 |
  | 2 | NORMAL | 0.06 |
  | 3 | HIGH_PERF | 0.12 |
  | 4 | EMERGENCY | 0.00 |
- **Orbit physics:** 100-step orbit period with 60 steps of sunlight (solar generation) and 40 steps of eclipse.
- **Reward function:** rewards survival and keeping charge near an optimal set-point (~0.7), rewards higher-performance modes (science multiplier), penalizes low battery (<0.3), penalizes frequent mode switching, and issues a large penalty on battery depletion (episode termination).

### Agent
- **Algorithm:** PPO (`stable-baselines3`)
- **Policy:** `MlpPolicy`
- **Training:** 150,000 timesteps, `n_steps=1024`, `batch_size=64`, `ent_coef=0.005`

---

## 🗂️ Tech Stack

- `gymnasium` – custom RL environment
- `stable-baselines3` – PPO implementation
- `numpy`, `scipy` – data processing (`.mat` file parsing)
- `matplotlib` – visualizations & orbit animation

---

## 📊 Results & Visualizations

<!--
Add your generated plots, charts, and GIFs below.
Save images/gifs in an `assets/` folder in the repo and update the paths accordingly.
-->

### 🔋 Battery Telemetry Analysis

 <img width="579" height="356" alt="image" src="https://github.com/user-attachments/assets/1a866efa-15c8-4f67-8c2e-ae7f8882bea3" />
 

 <img width="521" height="373" alt="image" src="https://github.com/user-attachments/assets/fcf67578-743c-434e-b254-432390020d34" />
 


<img width="702" height="369" alt="image" src="https://github.com/user-attachments/assets/c8701ba7-85d6-44ce-aee4-187b29c598b2" />

### 🤖 Trained Agent Performance

**Learned Energy Strategy — Battery SoC, Sunlight, and Mode Selection over Time**

<img width="244" height="282" alt="image" src="https://github.com/user-attachments/assets/d705f4a0-897b-4f0a-82b0-65bacae409a7" />

<img width="751" height="334" alt="image" src="https://github.com/user-attachments/assets/d34b523f-2e06-4908-b68f-574cdc7af704" />





### 🎥 Orbit Simulation Demo :
https://drive.google.com/file/d/17iJeuWL8jLCM26jP6sl7yM-DzoTzMpiA/view?usp=drive_link

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install gymnasium stable-baselines3 numpy matplotlib scipy
```

### Run
1. Place your battery dataset (`PK31.mat`) in the project root.
2. Open and run `SatellitePowerOptimization_usingRL.ipynb` in Jupyter or Google Colab.
3. The notebook will:
   - Load and visualize battery telemetry
   - Normalize the data
   - Train the PPO agent on `SatellitePowerEnv`
   - Plot the agent's learned policy performance
   - Render an orbit animation (`satellite_space_demo.gif`)

---

## 📁 Project Structure

```
satellite-power-optimization-rl/
├── SatellitePowerOptimization_usingRL.ipynb   # Main notebook
├── PK31.mat                                   # Battery telemetry dataset
├── assets/                                    # Plots, charts, and GIFs for README
│   ├── voltage_curve.png
│   ├── current_curve.png
│   ├── battery_soc.png
│   ├── agent_strategy.png
│   └── satellite_space_demo.gif
└── README.md
```
## 📁Project Report: 



---

## 🔭 Future Improvements

- Compare PPO against other RL algorithms (DQN, A2C, SAC)
- Add stochastic/noisy solar generation and variable orbit periods
- Incorporate real mission constraints (thermal limits, hardware faults)
- Hyperparameter tuning and reward shaping experiments

---

## 📄 License

Specify your license here (e.g., MIT).
