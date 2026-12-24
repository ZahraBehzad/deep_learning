# Final Project: U-Net Fetal Head Segmentation

Segmentation of the fetal head in 2D ultrasound images with a U-Net written in PyTorch.

## Dataset
*Fetal Head Ultrasound Dataset for Image Segmentation* (Kaggle). It is not included here.

## Pipeline
1. Separate images from annotation masks
2. Fill the annotated contours to make binary masks
3. Pad to 812×812 and resize (images 252×252, masks 68×68)
4. Split into 799 training and 200 validation images
5. Train for 200 epochs (Adam, learning rate 0.001, batch size 16)
6. Evaluate with the Dice score and predict on test images

**Validation Dice score: 0.77**

## Files
- `CODEs_U_Net_segmentation.ipynb`: code and outputs
- `report.pdf`, `report.docx`: project report
- `outputs/`: sample figures

![Training and validation loss](outputs/loss_curve.png)

## Run
The notebook was written for Google Colab with a GPU. Put `training_set.zip` and `test_set.zip` in `MyDrive/deepLearning_project/` on Google Drive, then run the cells in order.

## Known issues
- The model ends with a Sigmoid layer but is trained with `BCEWithLogitsLoss`, which applies a sigmoid again.
- The report gives 10 epochs in one section; the notebook trains for 200.
