# 🚦 Intelligent Traffic Signal Management using Mamdani Fuzzy Logic

## 📌 Overview
This project presents an intelligent traffic signal control system based on **Mamdani Fuzzy Logic**, designed to dynamically adjust traffic light timings in real-time.

Traditional fixed-time traffic systems are inefficient in handling dynamic traffic conditions. This system introduces an adaptive approach that considers multiple real-world factors such as traffic density, vehicle speed, pedestrian demand, and weather conditions.

---

## 🎯 Objectives
- Develop an adaptive traffic signal control system
- Reduce traffic congestion and waiting time
- Improve intersection throughput
- Prioritize emergency vehicles
- Enhance road safety and environmental sustainability

---

## 🧠 Key Features
- Real-time adaptive signal control
- Multi-input fuzzy inference system
- Mamdani fuzzy logic implementation
- Human-like decision-making
- Supports complex urban traffic scenarios

---

## ⚙️ System Inputs & Output

### 🔹 Input Parameters
- Vehicle Queue Length
- Average Vehicle Speed
- Emergency Vehicle Presence
- Pedestrian Crossing Demand
- Weather Conditions
- Time of Day

### 🔹 Output
- Traffic Light Green Time Duration:
  - Short (10–30 seconds)
  - Medium (25–60 seconds)
  - Long (55–90+ seconds)

---

## 🧩 Methodology

The system follows the Mamdani Fuzzy Inference System:

1. Fuzzification  
2. Rule Evaluation (7 fuzzy rules)  
3. Aggregation (Max method)  
4. Defuzzification (Centroid method)  

---

## 📊 Example Result
For the following input:
- Queue Length: 50m  
- Speed: 10 km/h  
- Pedestrians: 4  
- Weather: Moderate  
- Time: Peak  

👉 Output:
- **Green Time ≈ 70 seconds**

This demonstrates balanced decision-making under complex conditions.

---

## 🧠 Fuzzy Rules (Sample)
- IF Queue is Long AND Speed is Slow AND Time is Peak → Green Time is Long  
- IF Emergency Vehicle is Present → Green Time is Long  
- IF Queue is Short AND Speed is Fast → Green Time is Short  

---

## 📈 Key Contributions
- Multi-factor traffic decision model
- Real-time adaptive traffic control
- Improved traffic flow and reduced congestion
- Supports smart city infrastructure

---

## ⚙️ Project Structure
```
├── Assignment.ipynb          # Main implementation
├── Group 2 Assignment.py    # Python implementation
├── report.docx              # Research document
└── README.md
```

---

## 🚀 How to Run

### 1. Install Dependencies
```
pip install numpy matplotlib
```

### 2. Run Python Script
```
python "Group 2 Assignment.py"
```

### 3. Or Run Notebook
```
jupyter notebook Assignment.ipynb
```

---

## 📦 Dependencies
- Python 3.x
- NumPy
- Matplotlib

---

## 📈 Evaluation Metrics
- Average Waiting Time
- Queue Length
- Traffic Flow Rate
- Signal Efficiency

---

## ⚠️ Limitations
- Requires calibration of fuzzy rules
- Limited to single intersection (current version)
- Needs real-world validation

---

## 🔮 Future Work
- Multi-intersection coordination
- Integration with IoT sensors
- Smart city deployment
- AI + Fuzzy hybrid models

---

## 👨‍💻 Authors
- Mohamed Mohamed Said Aly Amin  
- Loh Wei Chun  

Asia Pacific University (APU)

---

## 📚 Reference
📄 Intelligent Traffic Signal Management Implementing Mamdani Fuzzy Logic to Dynamic Signal Control

---

## ⭐ If you found this useful
Give it a ⭐ on GitHub!
