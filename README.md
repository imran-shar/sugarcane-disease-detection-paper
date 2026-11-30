# Sugarcane Leaf Disease Detection — Research Paper

MobileNetV2 + Grad-CAM for sugarcane leaf disease classification, with a leakage-free evaluation and explanation-guided training. Companion code and results for the research paper.

## The headline finding: most reported accuracies on this dataset are inflated

The Kaggle dataset (`akilesh253/sugarcane-plant-diseases-dataset`, 19,926 images, 6 classes) contains augmented copies (resized, rotated, zoomed, flipped, cropped) of each original leaf. A plain random split puts copies of the same leaf in train and test — **99.4% of test images had a same-leaf sibling in the training set**. Removing exact duplicates by hash alone does not fix it (99.5%). Only a group-aware split (all copies of one leaf in one split) removes the leakage (0.0%).

| Split protocol | Test accuracy (95% CI) | Macro F1 |
|---|---|---|
| Naive image-level split | 0.8903 (0.877–0.904) | 0.8790 |
| Naive + hash dedup | 0.9022 (0.892–0.914) | 0.8916 |
| Group-aware (leakage-free) | 0.8694 (0.849–0.887) | 0.8575 |

An earlier notebook on this project reported 95.13% validation accuracy using a random split. With a leakage-free split, the honest test accuracy is **87.54%**.

## Main result (MobileNetV2, leakage-free test set, n = 2,994)

- Accuracy 0.8754, macro F1 0.8629, weighted F1 0.8745 (best epoch 14)
- Per-class F1: BacterialBlights 0.9838, Healthy 0.8451, Mosaic 0.7884, RedRot 0.8529, Rust 0.8882, Yellow 0.8190
- Weakest class: Mosaic (recall 0.6884; 67 confused with Healthy)

## Explanation-guided training (Grad-CAM consistency, λ = 0.5)

Adding an explanation-consistency loss improves both accuracy and explanations:

| Model | Test acc | Macro F1 | CAM consistency (H-flip / V-flip) |
|---|---|---|---|
| Baseline (cross-entropy only) | 0.8570 | 0.8421 | 0.814 / 0.701 |
| Explanation-guided (λ = 0.5) | 0.8928 | 0.8842 | 0.126 / 0.070 |

It fixes exactly the weakest classes: Mosaic 291 → 326 correct, Yellow 315 → 376 correct. Deletion drop is unchanged (CAM 0.254 → 0.256) — reported honestly, not claimed as an improvement.

## Model comparison (same split, same recipe, seed 42)

| Model | Test acc (95% CI) | Macro F1 | Params | CPU latency |
|---|---|---|---:|---:|
| MobileNetV2 | 0.8641 (0.844–0.883) | 0.8507 | 2.42M | 246 ms |
| EfficientNetB0 | 0.8968 (0.881–0.912) | 0.8879 | 4.21M | 397 ms |
| ResNet50 | 0.9081 (0.893–0.922) | 0.9004 | 23.85M | 423 ms |
| DenseNet121 | 0.8844 (0.865–0.900) | 0.8737 | 7.17M | 681 ms |

## Efficiency (MobileNetV2)

2,422,726 parameters; Keras model 23.71 MB; TFLite FP32 9.55 MB; **TFLite quantized 2.7 MB**; GPU latency 158.55 ms; CPU latency 247.46 ms.

## How to run

Run `sugarcane-paper-pipeline.ipynb` on Kaggle with GPU on and the dataset `akilesh253/sugarcane-plant-diseases-dataset` added as input. Run all cells top to bottom. Everything the paper needs is saved to `paper_results.zip` (results.json, results_for_paper.md, figures).

## Contents

- `sugarcane-paper-pipeline.ipynb` — full paper-grade pipeline
- `results/` — `results_for_paper.md`, `results_model_comparison.md`, `results_xai_for_anara.md`, `results_xai.json`
- `figures/` — training curves, confusion matrix, Grad-CAM (correct + misclassified)

## Team

Imran Shar, Muhammad Saeed, Shafique Ahmed — Aror University. Supervisor: Dr. Faheem Akhtar Rajput.
