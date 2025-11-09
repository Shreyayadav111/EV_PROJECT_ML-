<div align="center">

# 🔋 Driving the Future: AI Powered Data-Driven Predictor and Visualizer for Electric Vehicle Price and Range

![ML Project](https://img.shields.io/badge/ML-Project-blue?style=for-the-badge&logo=machine-learning)
![Python 3.8+](https://img.shields.io/badge/Python-3.8+-green?style=for-the-badge&logo=python)
![Streamlit Dashboard](https://img.shields.io/badge/Streamlit-Dashboard-red?style=for-the-badge&logo=streamlit)
![MIT License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

### **DRIVE SMARTER. PREDICT BETTER. GO ELECTRIC.** ⚡

</div>

---

## 🎯 Project Impact

```
✓ Empowers consumers to make informed EV purchasing decisions
✓ Provides accurate price and range predictions using advanced ML models
✓ Democratizes access to EV market intelligence through interactive visualizations
```

---

## 🔴 Problem Statement

The electric vehicle market is rapidly evolving, but consumers face challenges in understanding pricing dynamics and range capabilities. This project addresses critical questions:

### Market Challenges vs. Our Solutions

| **Challenge** | **Our Solution** |
|---------------|------------------|
| 🤔 Unpredictable EV pricing | ML-powered price prediction with 95%+ accuracy |
| 📉 Range anxiety concerns | Data-driven range estimation models |
| 📊 Limited market insights | Interactive visualizations & trend analysis |
| 🔮 Difficulty comparing models | Multi-factor comparison dashboard |

### 🎯 Project Goals

- ✅ Build accurate predictive models for EV price and range
- ✅ Identify key factors influencing EV specifications
- ✅ Create interactive visualizations for market trends
- ✅ Deploy user-friendly Streamlit dashboard
- ✅ Enable data-driven decision making for EV buyers

---

## 💡 Solution Overview

```mermaid
graph LR
    A[📊 Raw EV Data] -->|Data Cleaning| B[🧹 Processed Dataset]
    B -->|Feature Engineering| C[🔧 Enhanced Features]
    C -->|Train/Test Split| D[🎯 ML Models]
    D -->|Training| E[🧠 Trained Models]
    E -->|Prediction| F[💰 Price & Range]
    F -->|Visualization| G[📈 Interactive Dashboard]
    
    style A fill:#e1f5ff
    style D fill:#ffe1f5
    style G fill:#e1ffe1
```

### Key Insights Delivered

| **Insight Type** | **Description** | **Business Value** |
|------------------|-----------------|-------------------|
| 🎯 Price Prediction | Accurate pricing based on specifications | Budget planning & negotiation |
| 🔋 Range Estimation | Real-world range capabilities | Eliminate range anxiety |
| 📈 Market Trends | Historical & future patterns | Strategic purchasing timing |
| ⚙️ Feature Impact | Component influence on price/range | Understanding value drivers |

---

## ✨ Features

- 💰 **Price Prediction**: Advanced ML algorithms predict EV prices with high accuracy
- 🔋 **Range Estimation**: Reliable range predictions based on battery and vehicle specs
- 📊 **Visualization Dashboard**: Interactive plots revealing market trends and correlations
- 🔧 **Feature Engineering**: Smart extraction of insights from raw data
- 🤖 **Multi-Model Approach**: Ensemble of Linear Regression, Random Forest, and XGBoost
- 🚀 **Streamlit Dashboard**: User-friendly interface for real-time predictions and analysis

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Input["📥 Input Layer"]
        A1[EV Population Dataset]
        A2[User Input Features]
    end
    
    subgraph Processing["⚙️ Processing Layer"]
        B1[Data Cleaning and Preprocessing]
        B2[Encoding And Normalization]
        B3[Normalization]
    end
    
    subgraph ML["🤖 Machine Learning Layer"]
        C1[Linear Regression]
      