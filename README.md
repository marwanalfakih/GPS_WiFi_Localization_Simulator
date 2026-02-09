# GPS + WiFi Localization Simulator

## Project Overview
This project presents a **simulation-based localization system** that combines **GPS and WiFi positioning** to improve location accuracy.  
The system applies **Kalman Filter–based data fusion** and visualizes the results using both plots and an **interactive map**.

The goal is to demonstrate practical skills in:
- Localization systems
- Sensor fusion
- Signal processing
- Data visualization

---

## Objectives
- Simulate GPS positioning with realistic noise
- Estimate position using WiFi Access Points
- Fuse GPS and WiFi measurements using Kalman Filter
- Compare positioning accuracy using RMSE
- Visualize results on an interactive map

---

## Technologies & Tools
- **Python 3**
- NumPy, Pandas
- Matplotlib
- pykalman (Kalman Filter)
- Folium (Interactive Maps)
- Jupyter Notebook

---

## System Description

### 1️⃣ True Positions
- 50 simulated ground-truth positions
- Generated around a real geographic location (urban area)

### 2️⃣ GPS Simulation
- Gaussian noise added to simulate real GPS errors
- Typical error range: 5–10 meters

### 3️⃣ WiFi Positioning
- Multiple WiFi Access Points (APs)
- Position estimated using distance-based weighted averaging

### 4️⃣ Sensor Fusion
- GPS and WiFi measurements fused using **Kalman Filter**
- Produces smoother and more accurate location estimates

---

## Accuracy Analysis
- Positioning error calculated for each point
- **RMSE (Root Mean Square Error)** used for evaluation
- Comparison between:
  - GPS-only positioning
  - GPS + WiFi fused positioning

---

## 🌍 Visualization
- Scatter plots comparing True, GPS, and Fused positions
- Error comparison plots
- **Interactive Folium map** showing:
  - 🟢 True positions  
  - 🔴 GPS noisy positions  
  - 🔵 GPS + WiFi fused positions  

---

## ▶️ How to Run the Project

1. Clone the repository:
```bash
git clone https://github.com/your-username/GPS_WiFi_Localization_Simulator.git
