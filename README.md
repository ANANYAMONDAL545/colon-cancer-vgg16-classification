# Colon Cancer Classification using VGG16 (Transfer Learning)

Binary classification of colon histopathology images into two classes: adenocarcinoma (`colon_aca`) and benign colonic tissue (`colon_bnt`). This project uses transfer learning with an ImageNet-pretrained VGG16 model.

## Project Overview

A frozen VGG16 base model is used as a feature extractor, followed by a softmax classification head. The model was trained on CPU.

## Dataset

- **Classes:** `colon_aca` (colon adenocarcinoma) and `colon_bnt` (benign colonic tissue)
- **Total images:** 10,000 (5,000 images per class)
- **Image size:** 144 × 144
- **Dataset split:** 80% training, 10% validation, and 10% testing
- The dataset was provided for the course. Image files are not included in this repository because of their size.

**Dataset citation:** The exact original dataset name and source URL were not included in the project information shared with me. Add the official source/citation supplied by your instructor if required. Do not cite LC25000 unless you have confirmed that this is the dataset used.

## Model Architecture

The model pipeline described in the project is:

```mermaid
flowchart LR
    A[Input image<br/>144 × 144] --> B[VGG16<br/>ImageNet pretrained<br/>Frozen weights]
    B --> C[Flatten]
    C --> D[Dense layer<br/>Softmax]
    D --> E[Predicted class<br/>colon_aca / colon_bnt]
```

## Methodology

1. Images were loaded from the two class folders.
2. The dataset was split into 80% training, 10% validation, and 10% test sets using stratification and a fixed random seed: 7,999 / 1,000 / 1,000 images.
3. Images were resized to `144 × 144`.
4. Flip and rotation augmentation was applied to the training set only.
5. VGG16 with ImageNet weights was used as a frozen feature extractor, followed by Flatten and a Dense softmax classification layer. VGG16 input preprocessing is included in the model.
6. The model was trained using the Adam optimizer and sparse categorical cross-entropy. Early stopping monitored validation loss. Ten epochs were run.
7. The held-out test set was evaluated using accuracy, a classification report, a confusion matrix, and an ROC curve based on predicted probabilities.

## How to Run

Create and activate a virtual environment:

```bash
python -m venv venv
```

On Windows:

```bash
venv\\Scripts\\activate
```

Install dependencies and launch Jupyter Notebook:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `colon_cancer_vgg16.ipynb`, set `ROOT` in the configuration cell to the folder containing the dataset, and run all cells. The notebook finds the class folders inside the selected root folder automatically.

For a quick test on a slow laptop, set `MAX_IMAGES_PER_CLASS = 300`.

## Results

The following results are from the held-out test set of **1,000 images**.

| Metric | Result |
|---|---:|
| Test accuracy | **99.90%** |
| Test loss | **0.0007** |
| AUC | **1.000** |

### Training and Validation Accuracy / Loss

![Training and validation accuracy and loss](https://raw.githubusercontent.com/ANANYAMONDAL545/colon-cancer-vgg16-classification/main/results/training_curves.png)

### Confusion Matrix

![Confusion matrix](https://raw.githubusercontent.com/ANANYAMONDAL545/colon-cancer-vgg16-classification/main/results/confusion_matrix.png)

The confusion matrix shows 500 correctly classified `colon_aca` images, 499 correctly classified `colon_bnt` images, and one `colon_bnt` image misclassified as `colon_aca`.

### ROC Curve

![Receiver operating characteristic curve](https://raw.githubusercontent.com/ANANYAMONDAL545/colon-cancer-vgg16-classification/main/results/roc_curve.png)

The supplied ROC plot reports an AUC of **1.000** for `colon_bnt`.

### Sample Predictions

![Sample prediction results](https://raw.githubusercontent.com/ANANYAMONDAL545/colon-cancer-vgg16-classification/main/results/sample_predictions.png)

The examples show the actual class, predicted class, and confidence displayed by the model for selected images.

### Classification Report

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| `colon_aca` | 0.9980 | 1.0000 | 0.9990 | 500 |
| `colon_bnt` | 1.0000 | 0.9980 | 0.9990 | 500 |
| **Accuracy** | — | — | **0.9990** | **1,000** |
| **Macro average** | 0.9990 | 0.9990 | 0.9990 | 1,000 |
| **Weighted average** | 0.9990 | 0.9990 | 0.9990 | 1,000 |

The detailed report is also available here: [classification_report.txt](results/classification_report.txt).

## Limitations

- The very high accuracy should be interpreted carefully. Histopathology datasets of this type may contain augmented versions of a smaller number of original images. A random train/test split can place near-duplicate images in both sets and produce optimistic results.
- Performance on images from a different source or hospital has not been tested.
- A patient-level split was not possible because patient IDs were not available.
- Training was performed on CPU, and ten epochs were run.
- This academic project is not a clinically validated diagnostic system.

## References

1. **Dataset:** LC25000 (Lung and Colon Cancer Histopathological Image Dataset).

**Source:** Kaggle – https://www.kaggle.com/datasets/andrewmvd/lung-and-colon-cancer-histopathological-images

**Reference:**
Borkowski AA, Bui MM, Thomas LB, Wilson CP, DeLand LA, Mastorides SM. Lung and Colon Cancer Histopathological Image Dataset (LC25000). arXiv:1912.12142, 2019.

https://arxiv.org/abs/1912.12142

This project uses the two colon tissue classes: colon adenocarcinoma (colon_aca) and benign colonic tissue (colon_bnt).

2. **VGG16:** Simonyan, K. and Zisserman, A. *Very Deep Convolutional Networks for Large-Scale Image Recognition*. arXiv:1409.1556, 2014. https://arxiv.org/abs/1409.1556
3. **TensorFlow/Keras VGG16 documentation:** https://www.tensorflow.org/api_docs/python/tf/keras/applications/VGG16
