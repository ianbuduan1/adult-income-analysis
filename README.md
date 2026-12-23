# Adult Income Analysis

A data science course project in Python that explores US census data, predicts whether a person earns more than $50K a year, and tests how well demographic features explain weekly working hours.

## Skills demonstrated

- **Data cleaning (pandas):** removed duplicates, dropped columns, and stripped and encoded categorical text as numbers
- **Exploratory analysis (seaborn, matplotlib):** histograms, box plots, count plots and scatter plots, many split by income group
- **Classification (scikit-learn):** trained decision trees and compared depths from 2 to 9
- **Regression (scikit-learn):** built linear regression models, adding features step by step
- **Model evaluation:** used a train/test split, confusion matrices, accuracy, precision, recall, F1, MSE, RMSE and R²

## Results

**Predicting income (decision trees, 6,503 test records)**

| Model | Accuracy | Recall for >$50K |
| --- | --- | --- |
| Always guess ≤$50K | 75.4% | 0% |
| No depth limit | 81.2% | 62.6% |
| Depth 7 (highest accuracy) | 85.7% | 53.7% |
| Depth 9 | 85.4% | 63.2% |

Limiting tree depth improved accuracy over the unrestricted tree. Depth 7 was the most accurate, but depth 9 found more of the higher earners for almost the same accuracy.

**Predicting weekly hours (linear regression)**

R² rose from 0.054 with age and sex to 0.129 with 11 features, with an RMSE of about 11.9 hours. These features explain little of the variation in working hours.

## Limitations

- Tree depths were compared on the test set, so the best score may be slightly optimistic. Cross-validation would be a better way to choose.
- Categories such as marital status were encoded as arbitrary integers. One-hot encoding would suit linear regression better.
- In the tree diagrams, the two income class labels are swapped and the feature names are wrong. The reported metrics are not affected.
- The regression cells were saved without output, and one shows an error from being run out of order. They work when the notebook is run from the top. The age-only evaluation uses predictions from the wrong model, so it is left out above.

## Run it

```
pip install pandas "scikit-learn>=1.4" matplotlib seaborn notebook
jupyter notebook final_project.ipynb
```

Choose **Run All** so the cells run in order.

## Data

[Adult dataset](https://archive.ics.uci.edu/dataset/2/adult), UCI Machine Learning Repository, by Barry Becker and Ronny Kohavi, licensed under CC BY 4.0. A header row was added to the file.
