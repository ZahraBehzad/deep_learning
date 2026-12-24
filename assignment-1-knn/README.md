# Assignment 1: k-Nearest Neighbors

A kNN image classifier on a subset of CIFAR-10 (500 training and 50 test images).

- Distance matrix computed with two loops, one loop and no loops
- Cross-validation to choose `k`

## Files
- `knn_exercise.py`: main script
- `classifiers/knn_classifier.py`: classifier implementation
- `utilities/load_cifar10.py`: data loading
- `results/`: console output (`output.txt`) and figures

## Run
Place `cifar-10-batches-py/` in this folder, then run `python knn_exercise.py`.

## Results
Accuracy is 26% with `k=1` and 14% with `k=5`.
