# Rock vs Mine: Sonar Signal Classification

Binary classification of sonar returns: is the object a **rock (R)** or a **mine (M)**?

## Data
- Sonar dataset (UCI Machine Learning Repository), 208 samples, 60 numeric features (sonar signal energy in frequency bands) and a label column.
- Classes: 111 mines (M), 97 rocks (R).
- The notebook reads it from `Copy of sonar data.csv` (header-less CSV). Place the CSV next to the notebook to run it.

## Approach
1. Load the data and inspect shape, summary statistics and class balance.
2. Compare the mean of each feature per class.
3. Split features and labels, then a stratified 90/10 train/test split (`random_state=1`).
4. Train a Logistic Regression model (scikit-learn).
5. Evaluate with accuracy and run a prediction on a single sample.

## Results
| Set | Accuracy |
|-----|----------|
| Train | 83.4% |
| Test | 76.2% |

The test set is small (21 samples), so the test accuracy is a rough estimate.

## Tools
Python, pandas, NumPy, scikit-learn, Jupyter / Google Colab.

## Run
```
pip install numpy pandas scikit-learn jupyter
jupyter notebook rock_vs_mine.ipynb
```
