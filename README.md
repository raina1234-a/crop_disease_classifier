<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:5B21B6,50:7C3AED,100:C4B5FD&height=210&section=header&text=Crop%20Disease%20Classifier&fontSize=38&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Computer%20Vision%20%7C%20CNNs%20%7C%20Transfer%20Learning&descAlignY=60&descSize=16" alt="Purple gradient crop disease classifier banner" width="100%" />

  <p><strong>Classifying bean leaf diseases with deep learning.</strong><br />A hands-on comparison of a CNN trained from scratch and ImageNet-pretrained MobileNetV2.</p>

  <a href="https://colab.research.google.com/drive/1ZePhXk3velIYisxN3EjoxZ8TPrvYZBa7?hl=en_GB"><img src="https://img.shields.io/badge/Open%20in-Colab-7C3AED?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Open in Google Colab" /></a>
  <a href="https://huggingface.co/datasets/AI-Lab-Makerere/beans"><img src="https://img.shields.io/badge/Dataset-Beans%20Leaf-8B5CF6?style=for-the-badge" alt="Beans leaf dataset" /></a>
  <img src="https://img.shields.io/badge/Framework-TensorFlow-6D28D9?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
</div>

## ✦ Project overview

This project predicts whether a bean leaf image shows **angular leaf spot**, **bean rust**, or a **healthy** leaf. It compares learning visual features from scratch with reusing features learned by MobileNetV2 on ImageNet.

> For learning and experimentation only. Predictions are not agricultural diagnoses.

## ✦ Dataset

The [Beans leaf disease dataset](https://huggingface.co/datasets/AI-Lab-Makerere/beans) contains **1,295 field photos** across three classes. The notebook loads the provided splits directly:

| Split | Images |
|:--|--:|
| Train | 1,034 |
| Validation | 133 |
| Test | 128 |

## ✦ Models

| Model | Approach |
|:--|:--|
| **CNN from scratch** | Three convolutional blocks, augmentation, dropout, and early stopping. |
| **Frozen MobileNetV2** | ImageNet-pretrained feature extractor with a task-specific three-class head. |

## ✦ Baseline results

Validation scores from the notebook run:

| Model | Accuracy | Macro-F1 |
|:--|--:|--:|
| CNN from scratch | 0.4436 | 0.3372 |
| Frozen MobileNetV2 | **0.8271** | **0.8243** |

Scores can vary between runs; the validation set is small. The held-out test split is kept separate from this baseline comparison.

## ✦ Run it yourself

1. Open the [Google Colab notebook](https://colab.research.google.com/drive/1ZePhXk3velIYisxN3EjoxZ8TPrvYZBa7?hl=en_GB).
2. Select a GPU runtime if one is available.
3. Run the cells from top to bottom. The dataset downloads automatically.

---

<div align="center"><sub>Built to explore image classification, CNNs, and transfer learning.</sub></div>
