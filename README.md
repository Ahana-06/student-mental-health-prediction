# Student Mental Health Prediction

## Problem

1. Predict a student's stress level from lifestyle and social media habits
2. Type of problem: classification

## Dataset

- File: `Student Social Media And Mental Health Impact.csv`
- 5,000 rows, 13 columns
- Limitation: students only

## Target

`Stress_Level`: Low / Medium / High / Very High

I chose it because it is already in categories so it will work for classification.

`Mental_Health_Score` was dropped because I wanted the model to predict stress from habits like sleep and usage and not from another score.

## Steps

1. Loaded data from GitHub raw link.
2. Checked nulls which is 0 and duplicates 2.
3. EDA: the Low group has far fewer students than the other groups.
4. Prepared the data:
   - Turned text columns into numbers (one-hot encoding with `get_dummies`)
   - Split the data: 80% to train, 20% to test (`random_state=42`, `stratify=y`)
   - Used `StandardScaler` for logistic regression because it works badly when some numbers are big (like unlocks, in the hundreds) and some are small (like hours).
5. Trained 3 models: Logistic Regression, Decision Tree, Random Forest.

## Results

| Model | Accuracy | Macro F1 |
|---|---|---|
| Logistic Regression | 0.74 | 0.72 |
| Decision Tree | 0.82 | 0.82 |
| Random Forest | 0.915 | 0.91 |

- **Best model:** Random Forest, probably because it uses many trees together so it makes fewer mistakes than one tree. It can also find more complex patterns than logistic regression.
- **Hardest classes:** High and Medium. The model often mixed them up.

## Key Findings

- Top features: `Daily_Unlocks`, `Avg_Daily_Usage_Hours`, `Sleep_Hours_Per_Night`, `Study_Hours`
- Gender, country, academic level had little effect
- These features are linked to stress but this does not prove they cause it.

## Limitations

- Dataset may be clean or fake, so results may not carry over to real students
- Not a medical diagnosis
- I tested on only one split and then used default settings and did not tune the models. The Low group is small and I did not remove the 2 duplicate rows.
