# ⚽ FIFA World Cup 2026 — Player Position Prediction

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-1.3+-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.21+-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.5+-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)](https://matplotlib.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

## 📋 Overview

This project applies three machine learning algorithms — **Decision Tree**, **Random Forest**, and **K-Nearest Neighbours** — to predict a football player's position on the pitch (Goalkeeper, Defender, Midfielder, or Forward) from their match performance statistics.

> **Goal:** Predict a player's position from a single match's performance data using supervised multi-class classification.

---

## 📊 Dataset

| Attribute | Value |
|-----------|-------|
| **Source** | FIFA World Cup 2026 Player Performance (Kaggle) |
| **Total Rows** | 54,600 player-match records |
| **Unique Players** | 1,248 |
| **Unique Matches** | 1,050 |
| **Original Columns** | 75 |
| **Final Features** | 27 (after feature selection) |
| **Target Classes** | 4 (Goalkeeper, Defender, Midfielder, Forward) |

---

## 🔬 Methodology

### 1. Feature Selection — Preventing Data Leakage

| Category | Removed | Reason |
|----------|---------|--------|
| **Goalkeeper-only stats** | saves, save_percentage, clean_sheet, goals_conceded, penalty_saves, punches | Only non-zero for Goalkeepers — would let model cheat |
| **Jersey Number** | jersey_number | Perfect positional separator (1-3 = GK, 4-12 = DEF, etc.) |
| **Redundant columns** | defensive_actions, successful_passes, total_passes, accelerations, etc. | High correlation (>0.95) with other features |
| **Identity columns** | player_id, player_name, match_id, team, stadium | Describe the match, not the performance |

### 2. Data Splitting — Player-Disjoint

To prevent models from recognising individual players, we split by **player**, not by row:

| Set | Players | Rows | Percentage |
|-----|---------|------|------------|
| **Training** | 748 | 32,756 | 60% |
| **Validation** | 250 | 10,919 | 20% |
| **Testing** | 250 | 10,925 | 20% |

⚠️ **No player appears in more than one set.** This ensures honest evaluation.

### 3. Algorithms Compared

| Algorithm | Key Parameter | Test Accuracy | 5-Fold CV |
|-----------|---------------|---------------|-----------|
| Decision Tree | max_depth = 12 | **69.69%** | 74.75% ± 0.45 |
| **Random Forest** | n_estimators = 150, max_depth = 12 | **75.09%** | **78.50% ± 0.55** |
| KNN | k = 51 | **70.11%** | 73.51% ± 0.38 |

---

## 📈 Key Findings

### Top Features by Importance

| Feature | Importance |
|---------|------------|
| **height_cm** | 0.182 |
| **pass_accuracy** | 0.143 |
| **clearances** | 0.109 |
| **tackles** | 0.068 |
| **expected_goals_xg** | 0.053 |

### Confusion Matrix Insights

| Observation | Explanation |
|-------------|-------------|
| **Goalkeeper** most reliable | Distinct physical and statistical profile |
| **Defender ↔ Midfielder** largest confusion | Modern football roles overlap (full-backs push forward) |
| **Forward ↔ Midfielder** second largest | Attacking midfielders and forwards share goal/dribbling stats |

### Why Random Forest Won

- Ensemble method averages 150 trees → reduces variance
- Handles overlapping class boundaries better than single tree
- Robust to noisy, per-match data

### Why No Model Reached 100%

1. **Each row = one match** — single match performance is noisy
2. **Football positions overlap** — full-backs play like midfielders, attacking midfielders like forwards
3. **Player-disjoint split** — no shortcut to recognise individual players

---

## 🛠️ Technologies Used
┌─────────────────────────────────────────────────────────────┐
│ Python 3.8+ │
│ ├── scikit-learn (Decision Tree, Random Forest, KNN) │
│ ├── pandas (Data manipulation) │
│ ├── numpy (Numerical operations) │
│ └── matplotlib (Visualization) │
│ │
│ Google Colab (Development environment) │
│ Jupyter Notebook (Code + documentation) │
└─────────────────────────────────────────────────────────────┘

---

## 📁 Repository Structure
fifa-player-position-prediction/
├── CSCI441_FIFA_Position_Project.ipynb # Full Jupyter Notebook with all code
├── CSCI441_FIFA_Project_Report.docx # Detailed project report
└── README.md # This file

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
Running the Notebook
1-Open in Google Colab or Jupyter
2-Mount Google Drive (if using Colab)
3-Place dataset in MyDrive/fifa_world_cup_2026_player_performance.csv
4-Run all cells

📚 Key Learnings
1-Feature selection is as important as model selection — most preprocessing time went into deciding what to exclude
2-Player-disjoint splitting prevents models from recognising individuals instead of learning patterns
3-Cross-validation isn't automatically trustworthy — with repeated data, folds must be group-aware
4-Overfitting is visible — when validation accuracy declines, extra complexity is hurting generalisation
5-Ensemble methods handle overlapping classes better than single models
