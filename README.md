
# 🔮 Crypto Price Movement Prediction with LSTM

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Keras](https://img.shields.io/badge/Keras-LSTM-red)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Experimental-yellow)

## 📊 Project Overview

A deep learning approach to cryptocurrency price movement prediction using LSTM networks. This model analyzes 14-day historical price patterns across multiple assets to predict 3-day directional movements (binary classification: up/down).

---

## 🎯 Key Features

- **Multi-Asset Analysis**: Leverages correlations between cryptocurrencies/stocks
- **Binary Classification**: Predicts price direction (up/down) rather than exact prices
- **Sequence-to-Vector Architecture**: Many-to-one LSTM configuration
- **Balanced Training**: Equal representation of buy/sell signals to prevent class bias
- **Real-time Normalization**: Percentage change and standard scaling preprocessing

---

## 🏗️ Model Architecture

```
Input (14 days × N features)
    ↓
LSTM(256, return_sequences=True)
    ↓ Dropout(0.1) + BatchNorm
LSTM(128, return_sequences=True)
    ↓ Dropout(0.1) + BatchNorm
LSTM(128)
    ↓ Dropout(0.2) + BatchNorm
Dense(64, ReLU)
    ↓ Dropout(0.2)
Dense(2, Softmax)
    ↓
Output: [P(down), P(up)]
```

---

## 📈 Performance Metrics

### Training Results (Final Epoch)

| Metric | Training | Validation |
|--------|----------|------------|
| **Accuracy** | 86.18% | 79.72% |
| **Loss** | 0.3179 | 0.5332 |

### Convergence Analysis

![Training History](output.png)

**Key Observations:**
- Steady accuracy improvement 
- Validation accuracy plateau around epoch 15 (79-80%)
- ~6.5% gap between training and validation accuracy indicates moderate generalization
- Loss divergence suggests potential for further regularization

---

## 📁 Project Structure

```
RNN_crypto/
├── Data/
│   ├── GOOGL_2006-01-01_to_2018-01-01.csv
│   ├── AMZN_2006-01-01_to_2018-01-01.csv
│   ├── AAPL_2006-01-01_to_2018-01-01.csv
│   └── ... (additional assets)
├── models/                    # Saved model checkpoints
├── main.ipynb                 # Training notebook
├── output.png                 # Loss/accuracy visualization
└── README.md
```

---

## 🔧 Technical Specifications

### Data Preprocessing

| Parameter | Value |
|-----------|-------|
| **Sequence Length** | 14 days |
| **Prediction Horizon** | 3 days |
| **Features** | Close price, Volume |
| **Normalization** | Percentage change + Standard scaling |
| **Target Balancing** | Equal buy/sell distribution |

### Training Configuration

| Hyperparameter | Value |
|----------------|-------|
| **Optimizer** | Adam |
| **Learning Rate** | 0.0001 |
| **Loss Function** | Sparse Categorical Crossentropy |
| **Epochs** | 20 |
| **Batch Size** | Default |


---

## 📊 Results Interpretation

### What the Model Learns

- **Cross-asset correlations**: How AMZN/AAPL movements influence GOOGL
- **Temporal patterns**: 14-day sequences that precede directional moves
- **Volume-price relationships**: Trading activity as momentum indicator

### Current Limitations

- ⚠️ **Modest validation accuracy** (~80%) suggests room for improvement
- ⚠️ **Class balance enforced artificially** - real markets have unequal distributions
- ⚠️ **3-day horizon** may miss longer-term trends
- ⚠️ **Limited feature set** (price + volume only)

---

## 🔬 Experimental Variations

<details>
<summary><b>Click to expand tested configurations</b></summary>

| Assets | Sequence Length | Val Accuracy |
|--------|-----------------|--------------|
| GOOGL only | 14 days | ~75% |
| GOOGL, AMZN, AAPL | 14 days | ~80% |
| GOOGL, AMZN, AAPL, CSCO, AXP, BA, CAT, CVX | 14 days | ~69% |


</details>

---



## ⚠️ Disclaimer

**This is an experimental project for educational purposes only.** Cryptocurrency trading involves substantial risk. Past performance does not guarantee future results. The model's ~80% accuracy on historical data does not guarantee profitable trading outcomes.

---

## 📝 License

MIT License - See LICENSE file for details

---

## 📧 Contact

For questions or collaboration opportunities, please open an issue in this repository.

---

<p align="center">
  <b>Built with TensorFlow & Keras</b><br>
  <sub>Last updated: May 2026</sub>
</p>
