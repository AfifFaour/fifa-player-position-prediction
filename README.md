# FIFA Player Position Prediction

A supervised machine-learning project that classifies football players into four positions using match-performance statistics.

**Models:** Decision Tree · Random Forest · K-Nearest Neighbours

## Project overview

The notebook explores whether player-performance features can help predict a player's position. The workflow covers data preparation, feature selection, leakage prevention, model training, and evaluation on players excluded from the training data.

Target classes:
- Goalkeeper
- Defender
- Midfielder
- Forward

## Dataset

The project uses the FIFA World Cup 2026 player-performance dataset included in the repository.

| Property | Value |
|---|---:|
| Player-match records | 54,600 |
| Unique players | 1,248 |
| Unique matches | 1,050 |
| Original features | 75 |
| Selected features | 27 |
| Target classes | 4 |

## Methodology

1. Inspect and clean the dataset.
2. Select relevant performance features.
3. Exclude features that could reveal the target position or introduce leakage.
4. Split the data by player rather than by individual match row.
5. Train and tune three classification models.
6. Compare test performance and cross-validation results.
7. Review feature importance and classification errors.

A player-disjoint split prevents records from the same player appearing in both training and evaluation sets.

| Split | Players | Records | Share |
|---|---:|---:|---:|
| Training | 748 | 32,756 | 60% |
| Validation | 250 | 10,919 | 20% |
| Testing | 250 | 10,925 | 20% |

## Models and results

| Model | Test accuracy | 5-fold cross-validation |
|---|---:|---:|
| Decision Tree | 69.69% | 74.75% ± 0.45 |
| **Random Forest** | **75.09%** | **78.50% ± 0.55** |
| K-Nearest Neighbours | 70.11% | 73.51% ± 0.38 |

Random Forest achieved the highest test accuracy among the evaluated models.

## Feature analysis

The strongest reported Random Forest features were:

| Feature | Importance |
|---|---:|
| `height_cm` | 0.182 |
| `pass_accuracy` | 0.143 |
| `clearances` | 0.109 |
| `tackles` | 0.068 |
| `expected_goals_xg` | 0.053 |

## Technologies

- Python
- pandas and NumPy
- scikit-learn
- Matplotlib
- Jupyter Notebook / Google Colab

## Run the notebook

Install the dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

Open `Csci441_Faours_Project/CSCI441_FIFA_Position_Project.ipynb` in Jupyter Notebook or Google Colab. Ensure the CSV file is available at the path expected by the notebook, then run the cells in order.

## Repository contents

```text
Csci441_Faours_Project/
├── CSCI441_FIFA_Position_Project.ipynb
├── CSCI441_FIFA_Project_Presentation.pptx
├── CSCI441_FIFA_Project_Report.docx
└── fifa_world_cup_2026_player_performance.csv
```

## Project status

Completed academic machine-learning project. Reported metrics reflect the evaluation documented in the project notebook.

## Author

**Afif Faour** · [GitHub](https://github.com/AfifFaour)
