<img width="909" height="554" alt="image" src="https://github.com/user-attachments/assets/f67abba9-e25a-404c-a659-599be34cb934" /># 📡 Real-Time Streaming ML System with Drift Detection

## 🚀 Overview

This project implements a real-time machine learning system that continuously learns from streaming data and adapts to changing patterns (concept drift). Unlike traditional batch models, this system updates incrementally and monitors performance in real time.

---

## 🔥 Key Features

* 📡 Online learning using River (incremental model updates)
* ⚠️ Drift detection using rolling error monitoring
* 📊 Real-time performance tracking (accuracy & error trends)
* 📈 Interactive visualizations (Matplotlib + Plotly)
* 🧪 Synthetic dataset with induced concept drift
* ⚙️ API-like prediction and training functions

---

## 🧠 Tech Stack

* Python
* River (online machine learning)
* Pandas, NumPy
* Matplotlib, Plotly, Seaborn

---
## 📊 Results

| Metric                | Value  |
| --------------------- | ------ |
| Final Accuracy        | 73.25% |
| Drift Detection Point | 1037   |

### 🔍 Observations

* Stable accuracy before drift indicates effective learning on initial distribution
* Sudden performance degradation confirms presence of concept drift
* Drift detection triggered at index 1037 using rolling error monitoring
* Model successfully adapts post-drift, showing robustness of online learning

### 📈 Conclusion

The system demonstrates strong capability in detecting and adapting to changing data distributions in real time, making it suitable for dynamic environments such as fraud detection and streaming analytics.


---

## ⚙️ How It Works

1. A synthetic data stream is generated with **concept drift** introduced mid-way
2. The model learns incrementally using online learning
3. Error is tracked continuously
4. Drift is detected when rolling error exceeds a threshold
5. Model adapts dynamically without retraining

---

## ▶️ How to Run

1. Open the notebook in Google Colab
2. Install dependencies:

   ```
   pip install river pandas numpy matplotlib plotly seaborn
   ```
3. Run all cells sequentially
4. Observe:

   * Accuracy trends
   * Error spikes
   * Drift detection

---

## 💡 Use Cases

* Fraud detection systems
* Financial transaction monitoring
* IoT sensor anomaly detection
* Real-time analytics platforms

---

## 🧠 Key Learnings

* Handling non-stationary data using online learning
* Importance of monitoring model performance over time
* Drift detection using performance-based signals
* Building end-to-end ML systems (not just models)

---

## 👩‍💻 Author

Srishti Singh (muhehehe)
