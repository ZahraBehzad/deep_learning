# Deep Learning Course: Assignments and Final Project

Coursework by **Zahra Behzad** for a Deep Learning course (Dr. Shoaran). It goes from classic image classifiers written in NumPy to a U-Net for medical image segmentation.

| Folder | Topic | Tools | Reported result |
|---|---|---|---|
| [assignment-1-knn](assignment-1-knn) | k-Nearest Neighbors, cross-validation | NumPy | 26% (50 test images, 500 training images) |
| [assignment-2-linear-classifiers](assignment-2-linear-classifiers) | Linear SVM and Softmax | NumPy | Test: SVM 32.1%, Softmax 28.2% |
| [assignment-3-two-layer-network](assignment-3-two-layer-network) | Two-layer neural network | NumPy | Test: 52.3% |
| [assignment-4-fully-connected-networks](assignment-4-fully-connected-networks) | Modular deep networks and optimizers | NumPy | Test: 57.6% |
| [assignment-5-tensorflow](assignment-5-tensorflow) | Low-level TensorFlow and Keras | TensorFlow | See the output log |
| [final-project-unet-segmentation](final-project-unet-segmentation) | Fetal head segmentation in ultrasound | PyTorch | Validation Dice: 0.77 |

Assignments 1–5 use CIFAR-10.

## Setup

```bash
pip install -r requirements.txt
```

For assignments 1–4, download the *CIFAR-10 python version* from <https://www.cs.toronto.edu/~kriz/cifar.html> and place the `cifar-10-batches-py` folder inside the assignment folder. Then run the script from inside that folder:

```bash
cd assignment-1-knn
python knn_exercise.py
```

Datasets are not included in this repository.

## Acknowledgements

The assignment structure and starter code appear to be based on the Stanford [CS231n](https://cs231n.stanford.edu/) course materials.
