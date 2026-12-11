# Deep Learning Lab Experiments

Five practical experiments applying neural networks to image, text and tabular data, covering both classification and regression.

**Author:** Harshit, B.Tech CSE, VIT Bhopal University

## Experiments

| No. | Experiment | Dataset | Task |
|-----|------------|---------|------|
| 1 | Handwritten digit recognition using ANN | MNIST | Multi-class classification (10 digits) |
| 2 | Spam classification | Spam message data | Binary text classification |
| 3 | House price prediction | California Housing | Regression |
| 4 | Iris flower classification | Iris | Multi-class classification (3 species) |
| 5 | Effect of hidden layers and hyperparameters | Breast Cancer | Binary classification and model comparison |

## Workflow

1. Load and explore the data.
2. Preprocess it (scaling, encoding or text vectorisation, as needed).
3. Split into training and test sets.
4. Build and train the neural network.
5. Evaluate on the test set and check sample predictions.

## Getting Started

Requires Python 3. Install the common libraries:

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow jupyter
```

Then open the code for an experiment in Jupyter Notebook or Google Colab and run it from top to bottom.

## Learning Outcomes

- Preparing image, text and numerical data for neural networks
- Choosing output layers and loss functions for each type of task
- Evaluating classification and regression models
- Seeing how network depth and hyperparameters affect performance
