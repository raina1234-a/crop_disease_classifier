# Crop Disease Classification

A compact image-classification project comparing a CNN trained from scratch with transfer learning using MobileNetV2.

## Dataset

The notebook loads the [Beans leaf disease dataset](https://huggingface.co/datasets/AI-Lab-Makerere/beans), which contains 1,034 training, 133 validation, and 128 test images across three classes: angular leaf spot, bean rust, and healthy.

## Baseline models

- **CNN from scratch:** three convolutional blocks with image augmentation, dropout, and early stopping.
- **Frozen MobileNetV2:** ImageNet-pretrained feature extractor with a task-specific three-class classification head.

## Validation results

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| CNN from scratch | 0.4436 | 0.3372 |
| Frozen MobileNetV2 | 0.8271 | 0.8243 |

Scores are from one run and may vary slightly. The validation split is small.

## Run

Open the [Colab notebook](https://colab.research.google.com/drive/1ZePhXk3velIYisxN3EjoxZ8TPrvYZBa7?hl=en_GB), choose a GPU runtime if available, and run the cells from top to bottom. The dataset is downloaded automatically.

This project is for education and experimentation; it is not a crop-disease diagnosis tool.
