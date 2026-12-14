# Iris Flower Classifier: Your First ML Model

Train and evaluate k-Nearest Neighbours (k-NN) and Decision Tree classifiers on the scikit-learn Iris dataset and compare both against a majority-class baseline.

## How to Run

### Google Colab (Recommended)
1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook** and upload `iris_starter.ipynb` (or open it directly from this GitHub repository via the **GitHub** tab).
3. Click **Runtime → Run all** to execute every cell from top to bottom. No external dataset download is needed because Iris is included in `scikit-learn`.

### Local Jupyter
```bash
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook iris_starter.ipynb
```
Then select **Kernel → Restart & Run All**.

## Results

Stratified **80/20** train/test split (`120` training samples, `30` held-out test samples, `random_state=42`). The test set is never used for training.

| Model | Test Accuracy | Correct / Total | Notes |
| :--- | :---: | :---: | :--- |
| Baseline (Most Frequent Class) | **33.33%** | 10 / 30 | Always predicts a single class (`setosa`) |
| k-Nearest Neighbours (`k=5`) | **100.00%** | 30 / 30 | Zero errors across all 3 species |
| Decision Tree (default) | **93.33%** | 28 / 30 | 2 misclassifications between `versicolor` and `virginica` |

Confusion matrices for the baseline, k-NN, and Decision Tree models are generated and displayed in `iris_starter.ipynb`.

## Conclusion

I would choose the **k-Nearest Neighbours (k=5)** model over the Decision Tree and the baseline for this task. Both trained models beat the 33.33% majority-class baseline by a wide margin, confirming that sepal and petal measurements strongly distinguish the three iris species, with k-NN achieving 100.00% test accuracy (30/30) versus 93.33% (28/30) for the Decision Tree. The confusion matrices show that the Decision Tree makes two errors along the overlapping boundary between *versicolor* and *virginica*, whereas k-NN classifies that region accurately using local distance across all four centimeter-scaled features. Since the Iris dataset is small and low-dimensional, k-NN stays fast at prediction time while generalizing better on the held-out test set.
