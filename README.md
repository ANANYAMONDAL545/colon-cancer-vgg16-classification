# Colon Cancer Classification using VGG16 (Transfer Learning)

Binary classification of colon histopathology images (adenocarcinoma vs benign tissue) with a frozen ImageNet-pretrained VGG16 base and a small softmax classification head. Trained on CPU.

## Dataset

Colon histopathology images in two classes: `colon_aca` (colon adenocarcinoma) and `colon_bnt` (benign colonic tissue), 10,000 images in total (5,000 per class), provided for the course.

TODO: add the dataset source and citation here. If it is the LC25000 dataset, cite: Borkowski AA, Bui MM, Thomas LB, Wilson CP, DeLand LA, Mastorides SM. Lung and Colon Cancer Histopathological Image Dataset (LC25000). arXiv:1912.12142, 2019. https://arxiv.org/abs/1912.12142

The images are not included in this repository because of their size.

## Method

1. Images are listed from the class folders and split 80% train / 10% validation / 10% test (stratified, fixed seed): 7,999 / 1,000 / 1,000 images.
2. Images are resized to 144x144. Flip and rotation augmentation is applied to the training set only.
3. VGG16 (ImageNet weights, frozen) followed by Flatten and a Dense softmax layer. VGG16 input preprocessing is part of the model.
4. Adam optimiser, sparse categorical cross-entropy, early stopping on validation loss (10 epochs were run).
5. Evaluation on the held-out test set: accuracy, classification report, confusion matrix, ROC curve (from predicted probabilities).

## How to run

```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Open `colon_cancer_vgg16.ipynb`, set `ROOT` in the configuration cell to the folder that contains the dataset (the notebook finds the class folders inside it automatically) and run all cells. For a quick test on a slow laptop set `MAX_IMAGES_PER_CLASS = 300`.

All outputs are written to `results/`: training curves, confusion matrix, ROC curve, sample predictions, `classification_report.txt`, `metrics.json`. The trained model files (`*.keras`) are not uploaded because of their size.

## Results (test set, 1,000 images)

| Metric | Value |
|---|---|
| Test accuracy | 99.90% |
| Test loss | 0.0007 |
| AUC | 1.000 |

| Class | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| colon_aca | 0.9980 | 1.0000 | 0.9990 | 500 |
| colon_bnt | 1.0000 | 0.9980 | 0.9990 | 500 |

One benign image out of 1,000 test images was misclassified as adenocarcinoma. Plots are in the `results/` folder.

## Notes and limitations

* The very high accuracy should be read with care. Colon datasets of this type are commonly built by augmenting a small number of original images (rotations, flips). A random train/test split can then put near-duplicate images on both sides, which gives optimistic results. Performance on images from a different source or hospital is not tested here.
* No patient-level split is possible without patient IDs.
* Only CPU training was used, so the number of epochs is small.
