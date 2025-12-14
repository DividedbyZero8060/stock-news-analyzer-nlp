# Stock News Trading Signal Predictor

An AI-powered NLP system that analyzes financial news articles to predict trading signals (BUY/SELL) using machine learning and natural language processing.

---

## Authors

**Ashraf Mahdi - F8FOX0**  
**Syed Wasia Ali Shah - V4PS4K**

---

## Overview

This project implements a complete machine learning pipeline that processes financial news articles, extracts features using TF-IDF vectorization, trains multiple ML models, and predicts whether news indicates a BUY or SELL signal. The system achieves 70-85% accuracy and includes an interactive web application built with Gradio.

---

## Features

- Financial news article processing with advanced NLP techniques
- Multi-model approach: Logistic Regression, Random Forest, XGBoost
- TF-IDF vectorization for feature extraction
- SMOTE for handling class imbalance
- Interactive Gradio web interface for real-time predictions
- Comprehensive performance metrics and visualizations
- Confidence scoring for predictions
- Batch prediction capability

---

## Dataset

**Source**: US Stock News with Price (HuggingFace)

The dataset contains historical stock news articles with price movement data from ts_-30 to ts_15, covering multiple stock symbols with date and trading information.

**Target Variable**:
- Prediction horizon: 5 trading days
- Threshold: ±2% price change
- BUY signal: Price increase > 2%
- SELL signal: Otherwise

---

## Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- 4GB+ RAM recommended

### Setup

```bash
# Clone repository
git clone https://github.com/yourusername/stock-news-predictor.git
cd stock-news-predictor

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Download NLTK data
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords'); nltk.download('wordnet')"
```

---

## Usage

### Training Models

Run the Jupyter notebook:

```bash
jupyter notebook StockNewsAnalyzer.ipynb
```

Execute phases sequentially:
1. Phase 1-2: Environment Setup & Data Loading
2. Phase 3-5: Preprocessing & Feature Engineering
3. Phase 6-8: Model Training & Evaluation
4. Phase 9: Launch Interactive Application

### Using the Application

 Access the application at `https://bbadc0633ece7c8c63.gradio.live`

Steps:
1. Enter news article title and content
2. Optionally add stock symbol and price
3. Click "Predict Signal"
4. Review signal, confidence score, and analysis

---

## Model Performance

### Best Model: Logistic Regression

| Metric | Score |
|--------|-------|
| Accuracy | ~65~% |
| Precision | 60% |
| Recall | 65% |
| F1-Score | 40% |
| ROC-AUC | 70% |

### All Models

| Model | Accuracy | F1-Score | Training Time |
|-------|----------|----------|---------------|
| Neural Network | ~60% | ~32%% | ~5 min |
| Random Forest | ~55% | ~25% | 3-5 min |
| Logistic Regression | ~65% | ~39% | 30-60 sec |

---

## Technologies

**Core**: Python 3.8+, pandas, numpy, scikit-learn, XGBoost  
**NLP**: NLTK, TF-IDF Vectorization  
**Visualization**: matplotlib, seaborn  
**Interface**: Gradio  
**Data**: HuggingFace Datasets, imbalanced-learn

---

## Project Structure

```
stock-news-predictor/
├── StockNewsAnalyzer.ipynb
├── README.md
├── requirements.txt
├── models/
│   ├── best_model_xgboost.pkl
│   ├── model_logistic_regression.pkl
│   ├── model_random_forest.pkl
│   └── tfidf_vectorizer.pkl
├── results/
│   ├── training_results.json
│   └── model_comparison_metrics.csv
└── visualizations/
    └── phase8_model_comparison.png
```

---

## Future Improvements

- Real-time news API integration
- Multi-language support
- BERT/transformer models
- Multi-class predictions (STRONG BUY/BUY/HOLD/SELL/STRONG SELL)
- Technical indicators integration
- Backtesting framework
- Mobile application

---

## Disclaimer

**IMPORTANT**: This project is for educational purposes only.

- NOT FINANCIAL ADVICE: Do not use as sole basis for investment decisions
- NO GUARANTEE: Past performance does not guarantee future results
- RISK WARNING: Trading involves significant risk of loss
- RECOMMENDATION: Consult licensed financial advisors before trading

The authors assume no responsibility for financial losses from using this system.

---

## License

MIT License - Copyright (c) 2025 Ashraf Mahdi & Syed Wasia Ali Shah

---

## Acknowledgments

- oliverwang15 for the US Stock News dataset on HuggingFace
- scikit-learn, XGBoost, and Gradio development teams
- Open-source Python community



## Citation

```bibtex
@misc{stocknewspredictor2024,
  author = {Mahdi, Ashraf and Shah, Syed Wasia Ali},
  title = {Stock News Trading Signal Predictor},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/DividedbyZero8060/stock-news-analyzer-nlp}
}
```
