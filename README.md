# ⚽ FIFA Player Position Prediction

A machine-learning project that predicts a football player's position — **Goalkeeper, Defender, Midfielder, or Forward** — from match-performance statistics.

The project compares **Decision Tree, Random Forest, and K-Nearest Neighbours (KNN)** models and uses a player-disjoint train/validation/test split to reduce leakage from repeated player records.

## 📊 Results

| Model | Test Accuracy | 5-Fold CV |
|---|---:|---:|
| Decision Tree | 69.69% | 74.75% ± 0.45 |
| **Random Forest** | **75.09%** | **78.50% ± 0.55** |
| KNN | 70.11% | 73.51% ± 0.38 |

Random Forest performed best on the reported evaluation.

## 🔬 Methodology

### Feature selection

The project removes features that could make the prediction artificially easy, including goalkeeper-only statistics, jersey number, identity/match columns, and highly redundant variables.

### Player-disjoint splitting

The data is split by **player rather than by individual row**, so the same player does not appear in multiple dataset splits. This is important because the dataset contains multiple match records for individual players.

| Set | Players | Rows | Share |
|---|---:|---:|---:|
| Training | 748 | 32,756 | 60% |
| Validation | 250 | 10,919 | 20% |
| Testing | 250 | 10,925 | 20% |

### Algorithms

- Decision Tree — `max_depth=12`
- Random Forest — `n_estimators=150`, `max_depth=12`
- KNN — `k=51`

## 📈 Key Findings

The reported Random Forest feature importances include:

| Feature | Importance |
|---|---:|
| `height_cm` | 0.182 |
| `pass_accuracy` | 0.143 |
| `clearances` | 0.109 |
| `tackles` | 0.068 |
| `expected_goals_xg` | 0.053 |

The largest class confusion occurs between **Defenders and Midfielders**, reflecting the overlap between modern football roles. Midfielder/Forward confusion is another significant source of error.

## 📁 Repository Structure

```text
fifa-player-position-prediction/
├── Csci441_Faours_Project/
│   ├── CSCI441_FIFA_Position_Project.ipynb
│   ├── CSCI441_FIFA_Project_Presentation.pptx
│   ├── CSCI441_FIFA_Project_Report.docx
│   └── fifa_world_cup_2026_player_performance.csv
└── README.md
```

The notebook, report, presentation, and dataset are currently stored inside `Csci441_Faours_Project/`.

## 🛠️ Technology

- Python 3.8+
- pandas
- NumPy
- scikit-learn
- Matplotlib
- Jupyter Notebook / Google Colab

## 🚀 Running the Notebook

### Prerequisites

Install the required Python packages:

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

### Jupyter

1. Clone the repository.
2. Open `Csci441_Faours_Project/CSCI441_FIFA_Position_Project.ipynb` in Jupyter.
3. Make sure the dataset path in the notebook points to `fifa_world_cup_2026_player_performance.csv`.
4. Run the notebook cells in order.

### Google Colab

Upload/open the notebook in Google Colab and make sure the dataset is available at the path expected by the notebook before running the cells.

## 📚 Project Learning Outcomes

- Feature selection and leakage prevention
- Group/player-aware dataset splitting
- Multi-class classification
- Model comparison and cross-validation
- Feature-importance analysis
- Confusion-matrix interpretation
- Reproducible notebook-based experimentation

## 📌 Project Status

Completed academic machine-learning project.

## 👤 Author

**Afif Faour** — https://github.com/AfifFaour
