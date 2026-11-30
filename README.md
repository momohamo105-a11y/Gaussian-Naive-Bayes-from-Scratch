# Gaussian Naive Bayes from Scratch

An educational notebook that implements Gaussian Naive Bayes from scratch and evaluates it on scikit-learn's breast cancer dataset.

## What it covers

- Stratified train/test splitting and class-prior, mean, and variance estimation
- Numerically stable posterior probability calculations with variance smoothing
- Accuracy, confusion matrix, precision, recall, and F1 metrics
- A small sanity-check dataset with manual calculations
- Feature duplication and confidence, Gaussian feature visualizations, and decision regions
- Standardization behavior and comparisons with scikit-learn's `GaussianNB`
- Short answers to Gaussian Naive Bayes theory questions

## Requirements

- Python 3.9 or newer
- NumPy
- Matplotlib
- scikit-learn
- Jupyter Notebook or JupyterLab

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run

Open `Gaussian_Naive_Bayes.ipynb` in Jupyter and run the cells from top to bottom. The notebook loads the breast cancer dataset through scikit-learn, so no separate dataset download is needed.

## Results

With the notebook's fixed random seed, the from-scratch model reaches about 93.8% test accuracy on the full 30-feature dataset. Results may vary if the split or model settings change.

## Note

This repository is for learning and demonstration. The notebook's original student names and ID numbers were removed from the public copy.
