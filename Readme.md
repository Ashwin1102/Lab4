# Iris Classification with Random Forest and tracking with WandB

## Overview
This project demonstrates a machine learning workflow for classifying iris flower species using a Random Forest classifier. The experiments are tracked and visualized using Weights & Biases (W&B).

## Dataset
The project uses the classic **Iris dataset**, which contains:
- **150 samples** of iris flowers
- **4 features**: sepal length, sepal width, petal length, petal width
- **3 classes**: Setosa, Versicolor, and Virginica

## Model
**Random Forest Classifier** with the following configuration:
- Number of estimators: 100 trees
- Maximum depth: 3 levels
- Random state: 42 (for reproducibility)

## Workflow

1. **Data Loading**: Load the Iris dataset using scikit-learn
2. **Data Splitting**: Split data into training (70%) and testing (30%) sets with stratification
3. **Model Training**: Train a Random Forest classifier on the training data
4. **Evaluation**: Evaluate model performance on the test set
5. **Logging**: Track experiments using Weights & Biases

## Results Tracking

The following metrics and visualizations are logged to W&B:

- **Hyperparameters**: n_estimators, max_depth, test_size
- **Metrics**: Test accuracy
- **Visualizations**: Confusion matrix showing classification performance across all three iris species

## Requirements

```
scikit-learn
pandas
numpy
wandb
```

4. View results in your W&B dashboard under the project "Lab1-visualize-models"

## Project Structure
- Model training and evaluation in a single script
- Experiment tracking via W&B for reproducibility
- Confusion matrix visualization for detailed performance analysis

## Expected Output
- Test accuracy metric printed to console
- Confusion matrix visualization in W&B dashboard
- All hyperparameters and metrics logged to W&B for experiment tracking