# ⚽ FIFA Player Position Prediction

## Machine Learning Classification Project

This project uses supervised machine learning to classify football players into four playing positions based on their match-performance statistics:

- Goalkeeper
- Defender
- Midfielder
- Forward

Three classification approaches are evaluated: **Decision Tree**, **Random Forest**, and **K-Nearest Neighbours (KNN)**.

The main objective is not simply to maximize accuracy, but to evaluate whether player-performance features can provide useful positional predictions while avoiding common sources of data leakage.

---

## 📌 Project Overview

Each record represents a player's performance in a match. The project follows a complete machine-learning workflow:

1. Load and inspect the dataset.
2. Clean and prepare the data.
3. Select meaningful performance features.
4. Remove features that could leak the target position.
5. Split the data by player.
6. Train multiple classification models.
7. Evaluate the models on unseen players.
8. Compare accuracy and cross-validation results.
9. Analyse feature importance and classification errors.

---

## 📊 Dataset

The project uses the FIFA World Cup 2026 player-performance dataset included in the repository.

| Property | Value |
|---|---:|
| Player-match records | 54,600 |
| Unique players | 1,248 |
| Unique matches | 1,050 |
| Original features | 75 |
| Selected features | 27 |
| Target classes | 4 |

The prediction target is the player's position.

### Target classes

```text
Goalkeeper
Defender
Midfielder
Forward
```

---

## 🔎 Data Preparation

A major part of the project is preventing the models from learning information that directly reveals the target class.

The preprocessing removes or excludes categories such as:

- Goalkeeper-specific statistics that are effectively identifiers for the goalkeeper class.
- Jersey number, which can act as an artificial positional shortcut.
- Player and match identifiers.
- Team, stadium, and other contextual identity fields.
- Highly redundant variables.

This makes the classification task more representative of learning from actual performance characteristics.

---

## 🧪 Train / Validation / Test Strategy

The dataset contains multiple match records for the same player. A normal random row split could therefore place the same player in both training and testing data.

Instead, the project uses a **player-disjoint split**:

| Dataset | Players | Records | Percentage |
|---|---:|---:|---:|
| Training | 748 | 32,756 | 60% |
| Validation | 250 | 10,919 | 20% |
| Testing | 250 | 10,925 | 20% |

No player is shared between the three sets.

This provides a more meaningful test of whether the models generalize to players they have not seen during training.

---

## 🤖 Models

### Decision Tree

A decision tree is used as a baseline model. The final configuration uses:

```text
max_depth = 12
```

### Random Forest

Random Forest combines multiple decision trees and was used as the main ensemble model.

```text
n_estimators = 150
max_depth = 12
```

### K-Nearest Neighbours

KNN predicts a player's position based on the closest examples in the feature space.

```text
k = 51
```

---

## 📈 Results

The reported evaluation produced the following results:

| Model | Test Accuracy | 5-Fold Cross-Validation |
|---|---:|---:|
| Decision Tree | 69.69% | 74.75% ± 0.45 |
| **Random Forest** | **75.09%** | **78.50% ± 0.55** |
| KNN | 70.11% | 73.51% ± 0.38 |

**Random Forest achieved the strongest overall performance** among the three evaluated models.

---

## 📊 Feature Analysis

The strongest reported Random Forest features include:

| Feature | Importance |
|---|---:|
| `height_cm` | 0.182 |
| `pass_accuracy` | 0.143 |
| `clearances` | 0.109 |
| `tackles` | 0.068 |
| `expected_goals_xg` | 0.053 |

These results indicate that both physical characteristics and match-performance statistics contribute to positional classification.

---

## 🧩 Classification Challenges

Perfect classification is difficult because football positions are not completely independent categories.

The main areas of confusion are:

- **Defender vs Midfielder** — modern full-backs and defensive midfielders can produce similar statistical profiles.
- **Midfielder vs Forward** — attacking midfielders and forwards can have overlapping attacking statistics.
- **Single-match variation** — a player's statistics can change substantially depending on the match, opponent, tactics, and role.

The player-disjoint evaluation also prevents the models from relying on memorized player-specific patterns.

---

## 🛠️ Technologies

- **Python 3.8+**
- **pandas** — data manipulation
- **NumPy** — numerical processing
- **scikit-learn** — machine-learning models and evaluation
- **Matplotlib** — visualization
- **Jupyter Notebook / Google Colab** — development and experimentation

---

## 📁 Repository Structure

```text
fifa-player-position-prediction/
│
├── Csci441_Faours_Project/
│   ├── CSCI441_FIFA_Position_Project.ipynb
│   ├── CSCI441_FIFA_Project_Presentation.pptx
│   ├── CSCI441_FIFA_Project_Report.docx
│   └── fifa_world_cup_2026_player_performance.csv
│
└── README.md
```

### Main files

**`CSCI441_FIFA_Position_Project.ipynb`**

The main notebook containing the data-processing, modelling, evaluation, and analysis workflow.

**`fifa_world_cup_2026_player_performance.csv`**

The dataset used by the notebook.

**`CSCI441_FIFA_Project_Report.docx`**

The detailed written project report.

**`CSCI441_FIFA_Project_Presentation.pptx`**

The project presentation.

---

## 🚀 Running the Project

### 1. Install Python dependencies

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

### 2. Open the notebook

Open:

```text
Csci441_Faours_Project/CSCI441_FIFA_Position_Project.ipynb
```

You can run it using either Jupyter Notebook or Google Colab.

### 3. Check the dataset path

Make sure the notebook can access:

```text
Csci441_Faours_Project/fifa_world_cup_2026_player_performance.csv
```

If the notebook contains an environment-specific path, update it to the location of the CSV file on your machine.

### 4. Run the notebook

Execute the notebook cells in order to reproduce the preprocessing, model training, evaluation, and visualizations.

---

## 🎓 Learning Outcomes

This project demonstrates practical experience with:

- Supervised multi-class classification
- Feature selection
- Data-leakage prevention
- Player/group-aware dataset splitting
- Decision Trees
- Random Forests
- K-Nearest Neighbours
- Cross-validation
- Model comparison
- Feature-importance analysis
- Confusion-matrix interpretation
- Jupyter-based machine-learning workflows

---

## 📌 Project Status

**Completed academic machine-learning project.**

The repository contains the source notebook, dataset, report, and presentation used for the project.

---

## 👤 Author

**Afif Faour**

GitHub: https://github.com/AfifFaour