# Assignment 2: Linear Classifiers (SVM and Softmax)

Linear classifiers on CIFAR-10 raw pixels, with loop-based and vectorized losses and gradients, numerical gradient checks, SGD and hyperparameter search.

## Files
- `svm_exercise.py`, `softmax_exercise.py`: main scripts
- `classifiers/`: linear classifier, SVM loss and Softmax loss
- `utilities/`: data loading and gradient checking
- `results/`: console outputs and figures

## Run
Place `cifar-10-batches-py/` in this folder, then run `python svm_exercise.py` or `python softmax_exercise.py`.

## Results
| Classifier | Best validation | Test |
|---|---|---|
| SVM | 33.0% | 32.1% |
| Softmax | 28.1% | 28.2% |

## Known issue
`softmax_loss_naive` does not average over the training examples or add regularization, so it does not match the vectorized version (see `results/SoftMax-output.txt`).
