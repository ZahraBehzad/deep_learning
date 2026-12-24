# Assignment 4: Fully Connected Networks

A modular implementation of deep fully connected networks in NumPy: layer-wise forward and backward functions, a solver, and the SGD, SGD with momentum, RMSProp and Adam update rules.

## Files
- `FullyConnectedNets_exercise.py`: main script
- `classifiers/fc_net.py`: network definitions
- `layers.py`, `layer_utils.py`: layers
- `optim.py`, `solver.py`: optimizers and training loop
- `utilities/`: data loading, gradient checking and visualization
- `results/`: console output and figures
- `Assign_4_Readme.pdf`: original assignment instructions

## Run
Place `cifar-10-batches-py/` in this folder, then run `python FullyConnectedNets_exercise.py`.

## Results
The final model reaches 58.1% validation and 57.6% test accuracy.
